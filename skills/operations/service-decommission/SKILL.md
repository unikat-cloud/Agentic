---
name: service-decommission
description: "Use when a self-hosted service must be removed completely."
author: Hermes Agent
license: MIT
version: 1.0.0
metadata:
  hermes:
    tags: [devops, decommission, coolify, docker, zabbix, cleanup, gitops]
    related_skills: [compose-service-upgrade, litellm-coolify, ${OWNER}-zabbix-mcp, ${OWNER}-gitlab-mcp]
---

# service-decommission — Dienst vollständig aus dem Stack entfernen

## When to Use
„X rausfliegen", „X komplett entfernen", „was muss ich alles ändern, damit X weg ist",
stilllegen, abkündigen, Decommission. Jede Aufgabe, bei der ein Dienst nicht nur gestoppt,
sondern restlos aus Infrastruktur, Monitoring, Doku und öffentlicher Website verschwinden soll.

Nicht dafür: starten/stoppen/neu starten, Rollback, Major-Upgrade (→ `compose-service-upgrade`).

## Analyse ist nicht Ausführung
Ein Auftrag der Form „prüf, was du alles ändern musst" endet mit einer Landkarte, nicht mit dem
ersten Löschbefehl. Der Nutzer will vor jedem Eingriff die vollständige, priorisierte
Änderungsliste sehen und gibt sie paketweise frei — auch wenn der Ton nach „mach einfach" klingt.

Entfernen ist **one-way**, genau wie ein Major-Upgrade: eigene Datenbank und Volumes sind beim
App-Delete mit weg. Backup vor dem ersten Löschbefehl, immer.

## Landkarte: sieben Schichten, jede einzeln prüfen

| # | Schicht | Wo | Prüfen mit | Zu entfernen |
|---|---|---|---|---|
| 1 | Runtime | Coolify App | `list_applications(name=…)` + `get_application` + `list_storages` | App (nimmt Volumes mit) |
| 2 | Coolify-Projekt | Coolify | `list_projects` | leeres Projekt bleibt sonst als Leiche |
| 3 | Compose im Repo | GitLab `coolify`-Repo | `list_repository_tree` auf das Verzeichnis | Verzeichnis = 1 Commit |
| 4 | Proxy + DNS | OPNsense/Caddy | Caddy-Site-Liste, `getent hosts <fqdn>` | Nutzer macht das selbst |
| 5 | Monitoring | Zabbix, Uptime Kuma | `item_get(search=…)`, `trigger_get(search=…)` | Items, Trigger, LLD-Waisen |
| 6 | Doku + Website | Website-Repo, `docs/` | `git ls-files` + `grep -c` je Datei | Seiten, Querverweise |
| 7 | Eigene Skills | `references/` | `grep -rli` über die Skills | Empfehlungen, die auf das Tool verweisen |

Jede Schicht einzeln abfragen, nicht eine exemplarisch. Die Zählung pro Schicht ist der Bericht.

## Namenskollisionen aussortieren — sonst löschst du fremde Dienste

Die teuerste Falle: Vendor-Namen stecken in Images und Projektnamen **anderer** Produkte.
Ein Treffer auf `<name>/` in einem Image-Tag oder auf ein Projekt `<name>_<suffix>` ist ein
Prüfhinweis, keine Bestätigung.

Beispiel: Ein Coolify-Projekt `grafana_alloy` mit sechs Instanzen ist **nicht** Grafana, sondern
Grafana Labs' Log-Shipper Alloy, der Logs an Loki schickt. Löschen tötet die Datenzufuhr von
Loki. Ebenso sind `grafana/loki` und `grafana/alloy` Images, keine Grafana-Installationen.

Regel: Vor jeder Zuordnung `list_service_applications` bzw. die Compose lesen und das Image
ansehen. Erst wenn das Image das Produkt selbst ist, gehört der Treffer zur Löschliste — sonst
in den Bericht als „bleibt, weil anderes Produkt" mit einem Satz Begründung.

## Consumer-Kette prüfen, bevor du „nur X" sagst

Ein Dienst ist oft der einzige Abnehmer eines anderen. Geht der Abnehmer, wird die ganze Kette
davor sinnlos.

**Richtung zuerst bestimmen, dann Schlüsse ziehen.** Ein Dashboard-Tool wie Grafana ist fast
immer reiner *Leser*: es liest Prometheus, Loki und Zabbix, speist aber nichts. Fällt es weg,
stirbt nichts dahinter. Die Gegenrichtung prüfen, bevor du „kein Abnehmer mehr" behauptest:
Zabbix zieht Metriken per HTTP-Agent-Item (`type: 19`) direkt aus der Prometheus-API. Diese
Items sind ein vom Dashboard **unabhängiger** Consumer und bleiben nach dessen Wegfall gültig.

Gegenprobe im Zweifel: existiert ein zweiter Leser? `item_get(search=<system>)` auf das
Zielsystem zeigen lassen. Ein einzelnes Dashboard ist kein Beweis für Einzelabnahme.

Deshalb vor dem Bericht die Kette in beide Richtungen abfragen:
- Wer liest aus dem Zielsystem? (Datasource-Listen, Dashboard-Referenzen, `item_get(search=…)`)
- Wen liest das Zielsystem? (Exporter, Scrape-Targets)

Das Ergebnis ist keine Fußnote, sondern eine **Entscheidung für den Nutzer**: mit raus oder
reparieren. Nicht selbst entscheiden und nicht stillschweigend mitlöschen.

Geht es um Prometheus/Scrape-Targets, ist `references/prometheus-config-in-coolify.md` die
Fundstelle: wo die Config liegen muss, damit sie den nächsten Delete überlebt, wie man sie aus
den Zabbix-Items rekonstruiert, und warum ein GitLab-Metrics-Endpunkt trotz offenem Port mit 404
antwortet.

## Datenverlust beziffern, nicht nur „Backup gemacht" schreiben

Eigener DB-Container im Stack ⇒ eigene Volumes (`list_storages` zeigt beide). Beim App-Delete
gehen sie mit. Also:

```bash
# Dump aus dem laufenden Container, plus Volume-Tar als zweiter Rollback-Punkt
docker exec <db> sh -lc 'pg_dumpall -U <user> -c > /tmp/dump.sql'
docker cp <db>:/tmp/dump.sql ~/decommission/dump.sql
docker run --rm -v <vol>:/data:ro -v ~/decommission:/backup alpine \
  sh -c 'tar czf /backup/vol-pre.tgz -C /data .'
```

Im Bericht die **Zahl** der verlorenen Objekte nennen (Dashboards, User, Annotationen), nicht das
Wort „Backup". Das Backup außerhalb des Hosts ablegen, der umgebaut wird.

**Backup-Ziel unter `$HOME` anlegen, nicht in einem geschützten Systemverzeichnis.** Der
SSH-Benutzer, über den du auf die Hosts kommst, hat typisch keine passwortlose `sudo`-Rechte —
`mkdir ${PROTECTED_DIR}` scheitert mit `Permission denied`. Für das Volume reicht die
`docker`-Gruppe: `docker run --rm -v <vol>:/data:ro` liest es ohne Root. Lege im Backup-Ordner
**den Beleg über den Inhalt** ab, nicht nur das Tar:
`find /data -type f | wc -l` und `du -sb /data` in eigene Dateien plus `sha256sum` über alle
Artefakte. Ein 170-Byte-Tar mit „0 Dateien“ ist der Beweis, dass nichts zu verlieren war — und
damit die Begründung, warum kein Dump nötig ist.

## Reihenfolge der Ausführung

Falsche Reihenfolge erzeugt eine Alarm-Lawine und 502er im Proxy:

1. **Monitoring stilllegen** — Items/Trigger des Containers auf `status: 1`, Uptime-Kuma-Monitor
   pausieren. Sonst meldet Zabbix während des Abrisses „Container has been stopped with error code".
2. **Proxy-Eintrag entfernen** (Nutzer) — danach ist der Dienst unerreichbar, läuft aber noch.
3. **Backup verifizieren**, nicht nur erzeugen.
4. **App löschen**, dann das leere Projekt.
5. **Aufräumen**: Repo-Verzeichnis, Waisen-Items, Content-Seiten, eigene Skill-Referenzen.

### CI-Deploy-Job VOR der App löschen, nicht danach

Die dokumentierte Reihenfolge (App löschen, dann Repo aufräumen) ist für den Deploy-Job falsch:
Der `changes:`-Pfad des Dienstes matcht auch die **Löschung** des Verzeichnisses. Entfernst du
App und Verzeichnis zuerst, feuert der nächste Push genau diesen Job und der `curl -f` gegen die
gelöschte App-UUID endet mit Exit 22 — die Pipeline wird rot, obwohl der Abriss korrekt war.

Richtige Reihenfolge, wenn der Dienst einen eigenen Deploy-Job hat:

1. Deploy-Job aus der CI entfernen und committen (dieser Commit löst keinen Job aus, sein
   `changes:`-Muster trifft nur `<Dienst>/**`).
2. Erst danach App und Verzeichnis löschen.

Gegenprobe danach: `.gitlab-ci.yml` nach der alten UUID durchsuchen — sie darf nirgends mehr
stehen. `gitlab_list_pipelines` ist auf dieser Instanz oft `insufficient_granular_scope`; den
CI-Status stattdessen über `gitlab_get_pipeline(id, pipeline_id)` lesen, und die Job-Namen am
Runner-Log (`docker logs runner-build-… | grep job_name=`) verifizieren.

### Jede UUID in der CI gegen den echten Coolify-Bestand prüfen

Nicht nur die UUID des Dienstes, den du gerade abreißt: sammle **alle** `APP_UUID`-Werte aus der
CI und vergleiche sie gegen `coolify_list_resources`. Ein Job eines **früher** decommissionierten
Dienstes bleibt leicht als Leiche stehen und feuert dann auf einen Pfad, den niemand mehr mit ihm
verbindet — bei einem bereits gelöschten Projekt ist dessen `changes:`-Muster oft genauso
unverdächtig wie das der lebenden Dienste. Der Abgleich ist ein Set-Vergleich, keine Suche:
Alles, was in der CI steht und nicht in der App-Liste auftaucht, ist eine Löschkandidaten-Zeile
für denselben Commit.

### App-Delete ist asynchron — Status „queued“ ist kein Erfolg

`coolify_manage_application(action=delete, confirm=true)` antwortet mit „deletion request queued“.
Das ist ein Auftrag, kein Ergebnis. Erst wenn Container **und** Volume **und** Image-Verzeichnis
verschwunden sind, ist der Schritt fertig:

```bash
docker ps -a --filter name=<dienst> --format '{{.Names}}'   # muss leer sein
docker volume ls | grep <volume-name>                        # muss leer sein
```

Dasselbe für das leere Projekt: vor dem `delete` mit `coolify_list_resources(project_uuid=…)`
belegen, dass es wirklich leer ist — der Server lehnt ein Projekt mit Inhalt nicht ab, sondern
löscht mehr, als du wolltest.

### Job-Zahlen in der Doku nach dem Abriss nachzählen

`AGENTS.md` und `README.md` nennen oft eine feste Zahl („23 Deploy-Jobs“, „alle 23 Deploys
gleichzeitig“). Nach jeder Decommission stimmen **zwei** Stellen nicht mehr, und die zweite steht
meist mitten in einer Warnung, wo niemand sie sucht. Job-Namen zählen, nicht raten:

```bash
# alle Deploy-Jobs sind Top-Level-Keys mit deploy_-Präfix
grep -cE '^deploy_[a-z_0-9]+:' .gitlab-ci.yml
```

Die Zahl aus diesem Muster ist die Wahrheit — nicht die Zahl aus dem letzten Bericht.

## Content-Seiten entfernen

Immer über `git ls-files`, nicht über `grep -r .` — `public/` und `resources/` sind Build-Artefakte
und vervielfachen jede Trefferzahl. Vor dem Löschen klären, welcher Branch deployt:
`git cat-file -e origin/main:<pfad>` gegen `origin/<deploy-branch>`; Inhalte können ausschließlich
auf dem Testbranch existieren.

Vorgehen, Kategorien und die Alias-Falle: `references/website-inhalte-entfernen.md`.

**Doku im Repo liegt als md+html-Paar.** Zu jedem `docs/<thema>.md` gehört oft ein
`docs/<thema>.html` mit demselben Inhalt in Markup. Wer nur die Markdown-Datei korrigiert,
lässt beide Versionen auseinanderlaufen — und die HTML-Fassung ist die, die gelesen wird. Nach dem
Patch gegenprüfen (`grep -ci <begriff> <datei>.html` muss 0 sein), sonst folgt ein zweiter
Korrektur-Commit. Dasselbe Muster gilt für Code-Beispiele darin: Die Zeile steht im HTML in
`<span>`-Markup, ein `old_str` aus der Markdown-Fassung matcht dort nicht.

## Berichtsform

Priorisierte Pakete, die der Nutzer einzeln freigeben kann:
**A Infrastruktur** (nicht umkehrbar, Datenverlust) · **B Monitoring** · **C Content** ·
**D Entscheidungen**, die nur er treffen kann.

Pro Schritt: was genau, wo, Aufwand in Minuten. Dazu zwei Pflichtabschnitte:
- **Was ich nicht prüfen konnte** — fehlende Credentials (SSO-Clients, Uptime-Kuma-Monitore)
  explizit benennen statt stillschweigend weglassen.
- **Erleichterungen** — was durch den Wegfall entfällt (z. B. eine Kompatibilitäts-Vorarbeit für
  ein anstehendes Upgrade wird gegenstandslos).

HTML-Bericht nur auf ausdrückliche Anforderung.

## Pitfalls

**LLD-Waisen verschwinden nicht von selbst.** Gelöschte Container hinterlassen `docker.*`-Items und
Trigger, solange die Discovery auf `lifetime_type: 1` steht. Nach dem App-Delete aktiv nachzählen
(`state: 1` + `No such container`), nicht annehmen, das räume sich.

**Docker-Image-Items bleiben `state: 0` und werden von einer Key-Suche nicht gefunden.** Die
`docker.image.created`/`.size`-Items tragen den **Image-Digest** im Key, nicht den Produktnamen —
eine Suche nach `search={"key_":"<name>"}` findet sie nicht, und sie bleiben gesund, weil das
Image noch auf dem Host liegt. Zwei Suchläufe nötig (`key_` **und** `name`), die Differenz ist die
Löschliste. Vorher `docker rmi <image>`: sonst zeigt die Image-Discovery das Image weiter an und
erzeugt die Items beim nächsten Lauf neu.

**Gelöschte Items hinterlassen Dashboard-Referenzen.** Nach dem Löschen `dashboard.get` mit
`selectPages` gegen die gelöschten Item-IDs prüfen; ein Widget, das auf eine tote Item-ID zeigt,
rendert leer statt zu warnen.

**Ein zustandsloses Setup kann wie ein laufender Dienst aussehen.** Bevor du von „Monitor X prüfen"
ausgehst: im Container nachsehen, ob überhaupt Daten existieren (`find /app/data -type f | wc -l`).
Eine Kuma-Instanz im Setup-Assistenten antwortet mit 302 auf `/` und wird von Coolify als
`running:healthy` gemeldet — es gibt aber keine Monitore, keine Benutzer und nichts zu migrieren.
Das ändert den Auftrag von „Migration" zu „Abriss ohne Datenverlust" und ist die erste Frage,
nicht die letzte.

**Ein leeres Dashboard-Tool macht den Abriss billig — aber erst nachsehen, nicht annehmen.**
Ein Grafana-Stack kann nach einem frischen Deploy **0 Dashboards, 0 Datasources und 1 User**
haben; die 299 MB im `grafana-data`-Volume sind dann ausschließlich Bundled-Plugins. Umgekehrt
kann ein „klein aussehender" Dienst die eigentliche Arbeit enthalten. Also vor dem Bericht die
Objekte **zählen** statt aus der Volume-Größe oder dem Alter zu schließen:

```sql
-- Grafana: die Legacy-Tabelle `dashboard` ist in v13+ LEER, auch wenn Dashboards existieren!
select count(*) from resource where "group" like 'dashboard.grafana.app';
```

Eine Zahl aus der falschen Tabelle ist schlimmer als keine: sie belegt „nichts zu verlieren",
wo etwas liegt. Wenn eine Zählung 0 ergibt, obwohl du das Gegenteil erwartest, prüfe erst das
Schema (bei Grafana ≥ 11 liegt alles in `resource`/`resource_blob`), dann die Aussage.

**`running:healthy` ist kein Beweis für Funktion.** Ein Dienst kann gesund laufen und trotzdem
seit Tagen keinen Abnehmer haben. Vor dem Bericht den Health-Endpoint über den echten Hostnamen
prüfen und die abhängigen Items auf Fehlertext prüfen — nicht den Coolify-Status zitieren.

**Ein toter Dienst im Zielsystem verfälscht die Bestandsaufnahme.** Sind Items bereits dauerhaft
rot, sieht „wird überwacht" wie ein aktiver Bezug aus. Vor dem Zählen prüfen, ob der beobachtete
Dienst selbst noch lebt.

**Verifikation pro Schicht, nicht global.** Nach dem Abriss jede Schicht mit einer leeren Abfrage
bestätigen: keine App, kein Projekt, kein Verzeichnis im Repo, keine Items, keine Seite im Build.
Ein „ist weg" aus einer Schicht sagt nichts über die anderen sechs.

**Gegen den Soll-Bestand prüfen, nicht gegen die eigene Löschliste.** Wer nach dem Delete nur
zählt, ob die IDs der eigenen Löschliste verschwunden sind, bekommt immer 0 — und merkt nie,
was die Suche *zusätzlich* getroffen hat. Vor einem Bulk-Delete deshalb:

1. Trefferliste **einlesen und ausgeben** (`item.get` mit derselben Suche, die du zum Löschen
   nutzt), nicht nur zählen. Jeder Treffer, den du nicht erkennst, ist ein Fund.
2. Suchmuster so eng wie möglich: `search` matcht **Teilstrings**. Ein Muster auf ein Präfix
   wie `prom.` zieht fremde Items mit, die zufällig denselben Namensraum teilen; ein Muster
   auf den Container-/App-Namen trifft nur, was wirklich dazugehört.
3. Nach dem Delete den **erwarteten Rest** abfragen, nicht die Löschliste — also die Items, die
   es noch geben muss, und ihre Anzahl gegen die Zahl von vorher prüfen. Fehlt eines, das
   nicht auf der Löschliste stand, hast du zu viel gelöscht.

Ein gelöschtes Item ist weg, samt Historie — es gibt keinen Undo-Pfad. Die zwei Minuten für
Schritt 1 sind billiger als der Wiederaufbau.

**Bei fehlendem API-Token: Token anlegen statt Session zwacken.** Eine Session-Zeile in der DB
(`references` in `zabbix-operations`, Regel 3) ist der schnelle Weg für *einen* Aufruf. Für eine
mehrschrittige Verifikation ist ein echtes Token besser, weil es überlebt und keine
Nebenwirkungen auf fremde Sessions hat. Die Spalte `token.token` nimmt **nur den SHA-512-Hash**,
und `tokenid` hat keinen Autoinkrement — `(select coalesce(max(tokenid),0)+1 from token)` setzen,
sonst scheitert der Insert mit einer NOT-NULL-Meldung, die nicht auf die ID zeigt.

**`grep -c` zählt Zeilen, nicht Treffer — und JSON-Antworten sind eine Zeile.** Eine API-Antwort
mit 40 gelöschten Items liefert `grep -c itemid` = **1**. Für jede Zählung in einer Verifikation
`grep -o '<muster>' | wc -l` verwenden, sonst meldest du „eine Waise übrig“, während es 40 sind,
und jagst beim nächsten Lauf ein Phantom. Gilt für Zabbix-JSON-RPC, MCP-Antworten und
`jq`-lose Shell-Zählungen gleichermaßen.

**Monitoring-Schreibzugriff braucht einen anderen Weg als die Lese-Tools.** Der Zabbix-MCP-Satz
ist read-only; `trigger.update` (`status: 1`) und `item.delete` laufen über eine API-Session
(Rezept in `zabbix-operations`, Regel 3). Zwei Konsequenzen für die Verifikation: die Session am
Ende mit `delete from sessions where sessionid='…'` entfernen (ohne WHERE löschst du die Sessions
echter Nutzer), und die Item-IDs für `item.delete` als JSON-Array senden — ein blanker
Komma-String wird abgelehnt.

**Historische Inhalte sind eine Nutzerentscheidung.** Ein News-Artikel über das entstehende
Projekt ist ein Zeitdokument, keine Produktseite. Nicht mitlöschen und nicht behalten, sondern
als Entscheidung vorlegen.