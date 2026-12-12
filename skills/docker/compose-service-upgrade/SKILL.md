---
name: compose-service-upgrade
description: "Use to plan a major Compose service version upgrade."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [devops, docker, compose, upgrade, postgres, coolify, gitops]
    related_skills: [litellm-coolify, litellm-n8n, ${OWNER}-gitlab-mcp, mcp-shortcuts]
---

# compose-service-upgrade — Major-Upgrade eines Compose-Service

## When to Use
Jedes Upgrade, das die Major-Version überschreitet oder die Datenbank mitzieht: n8n 2→3,
Zabbix 7→8, Postgres 13→17, Nextcloud-Major, Affine-Beta-Sprünge. Auch wenn der Nutzer nur
sagt „upgrade mal auf Version X".

Nicht dafür: Patch-Updates innerhalb einer Minor (das erledigt der Auto-Updater).

Dieselbe Reihenfolge gilt für den **Erstaufbau** eines Dienstes (Greenfield): messen was der Host
schon hat, Zielversion und ihre echten Image-Pfade prüfen, Plan mit Phasen und Rollback, dann
anfassen. Der Unterschied ist nur, dass kein Bestand migriert werden muss — und dass ein
Upstream-Compose meist Bind-Mounts mitbringt, die in Coolify nicht funktionieren
(Skill `litellm-coolify`, `references/compose-stack-ohne-bind-mounts.md`).

## Grundregel: erst prüfen, dann planen, dann anfassen
Ein Major-Upgrade ist **one-way** — DB-Migrationen sind nicht rückwärts. Die Reihenfolge ist
nicht verhandelbar: Ist-Zustand messen → Breaking Changes lesen → Plan mit Rollback → ausführen.
Wer mit dem Image-Tag anfängt, hat schon verloren.

### 1. Ist-Zustand messen, nicht schätzen
Zahlen aus Steuerungs-APIs sind unvollständig. Sie zeigen, was die API freigibt, nicht was da ist.
Bei jeder Zahl, die in einen Plan oder Bericht wandert, die Quelle selbst befragen:
Container-Version, Datenbank-Version, Workflow-/Zeilen-Zahlen, Volume-Größen, freier Platz, RAM.
Ein Plan, der auf API-Metadaten statt Messwerten steht, enthält falsche Zahlen — und der
Nutzer merkt es beim ersten `diff`.

**Messwerte altern.** Jede Zahl ist eine Momentaufnahme: ein Rollover, eine Löschläufe oder
ein anderer Deploy kann die Belegung zwischen zwei Turns halbieren. Vor dem Bericht **und**
unmittelbar vor der Ausführung erneut messen; einen Wert aus einem früheren Turn nie als
aktuellen Blocker in den Plan übernehmen. Kommt eine Messung nicht zustande, vor dem Bericht
erneut versuchen — ein einzelner Timeout ist kein Messwert und keine Daueraussage über den
Host.

Minimalgebot pro Service, vor dem Plan:
```bash
docker ps --format '{{.Names}}|{{.Image}}|{{.Status}}' | grep <APP_UUID>
docker volume ls --format '{{.Name}}'                       # Namen für alle Volume-Ops
docker inspect <c> --format '{{range .Mounts}}{{.Name}} -> {{.Destination}}{{"\n"}}{{end}}'
docker stats --no-stream --format '{{.Name}} {{.MemUsage}}'
df -h / | tail -1; free -m | awk 'NR==2{print $2"M total, "$7"M avail"}'
```

### 2. Breaking Changes gegen den echten Bestand prüfen
Die Doku listet entfernte Features. Prüfe, ob sie bei **uns** vorkommen — nicht ob sie existieren.
Bei n8n: Node-Typen-Inventar gegen die Removal-Liste. Bei Postgres: Extension-Namen, `PG_VERSION`.
Bei allem mit Plugins/Community-Paketen: installierte Pakete auflisten, nicht annehmen.

Ein leeres Prüfergebnis ist kein Beweis. Wenn eine Abfrage nichts findet, prüfe, ob die Quelle
überhaupt alles sieht — bevor du „kommt nicht vor" schreibst.

### 2b. Können die Clients mit? Der Blocker sitzt selten beim Server

Ein Major-Upgrade betrifft oft nicht nur den Dienst, sondern seine **Clients**: Agenten, Runner,
SDKs, Satelliten. Ein Server auf der neuen Major mit Clients auf der alten ist kein Upgrade, sondern
ein Funktionsverlust — und der fällt erst im Betrieb auf, wenn Daten fehlen. Deshalb **vor** der
Empfehlung beweisen, dass die Client-Artefakte für **jede** Plattform im Bestand beschaffbar sind.

Zwei Fragen, die man leicht verwechselt:
- **Gibt es das Artefakt?** 403 heißt „gated", 404 heißt „existiert nicht". Immer den Vormajor als
  Kontrolle mitmessen — nur der Vergleich zeigt, dass es eine Sperre ist und keine fehlende Datei.
- **In welcher Form?** Ein Docker-*Image* des Clients beweist keine installierbaren *Pakete* für
  apt/yum/MSI. Beides einzeln prüfen.

```bash
# Vormajor als Kontrolle mitmessen
for u in <repo>/<neu>/apt/ <repo>/<neu>/yum/ <repo>/<neu>/windows/ <repo>/<alt>/apt/; do
  printf '%-46s ' "$u"; curl -s -o /dev/null -w '%{http_code}\n' "https://$u"
done
```

**Plattformliste des Herstellers lesen, nicht annehmen.** Exotische Hosts (NAS-Distributionen,
BSD-Firewalls, Appliances) sind oft gar keine offizielle Client-Plattform; der Port ist dann
Drittanbieter und hinkt dem Upstream hinterher. Solche Hosts bleiben dauerhaft auf dem Vormajor —
das ist eine Daueraussage im Plan, kein „wird nachkommen".

**Migrationsdoku ≠ Deployment-Repo.** „Die Migrationsanleitung erwähnt meinen Betriebsweg nicht"
heißt nicht, dass es keinen gibt. Compose-/Helm-Manifeste liegen häufig in einem eigenen
Deployment-Repo; dessen **Tags für die Ziel-Major** prüfen, bevor du einen Weg für nicht existent
erklärst. Genau dieser Kurzschluss („Doku schließt Docker aus" → „es gibt keinen Docker-Pfad") hat
schon einmal zu einer falschen Aussage in einem Freigabedokument geführt.

### 2c. Reifegrad des Ziels: drei unabhaengige Proben

Vor jeder Planung die Frage, die alles andere bestimmt: **existiert die Zielversion als Freigabe?**
Eine Doku-Seite ist kein Beweis. Drei Proben, die unabhaengig voneinander antworten:

```bash
# a) Release-Metadaten — prerelease/draft sind die entscheidenden Felder
curl -s "https://api.github.com/repos/<org>/<repo>/releases?per_page=10" \
  | python3 -c "import sys,json;[print(r['tag_name'],r['prerelease'],r['published_at']) for r in json.load(sys.stdin)]"
# b) Registry-Tag exakt probieren — 404 heisst nicht veroeffentlicht
curl -s -o /dev/null -w '%{http_code}\n' "https://hub.docker.com/v2/repositories/<org>/<img>/tags/<version>"
# c) Artefakt-Repo des Zielzweigs — 403 gated, 200 offen
curl -s -o /dev/null -w '%{http_code}\n' "https://<repo>/<major>.x/"
```

Fallstricke, die genau diese drei Proben brauchen:
- **Doku unter einem Ref ist kein Release.** Ein Ref wie `5.0.0` kann ein Release-*Branch* sein,
  waehrend Tag und Image fehlen. `raw.githubusercontent.com/<repo>/<ref>/<pfad>` mit 200 beweist nur,
  dass der Ref existiert.
- **Suchtreffer zitieren Versionen, die es nicht gibt** — Doku auf `main` verlinkt schon den
  naechsten Tag. Jeden Ref gegen `/releases/tags/<tag>` pruefen, bevor er in einem Plan landet.
- **Doku-Pfade aendern sich pro Version**: auf der Doku-Seite heisst ein Kapitel anders als im Repo,
  und manche Pfade 404en. Fuer einen RC im Repo unter `docs/` suchen, nicht auf der Doku-Seite.

Ein RC ist kein Upgrade-Ziel fuer ein System, das produktive Dienste ueberwacht — das gehoert als
Befund in den Plan, nicht als Fussnote.

### 3. Datenbank-Major: erst in ein WEGWERF-Volume restoren
Niemals das produktive Volume leeren und dann hoffen, dass der Restore klappt. Ablauf:

```bash
# a) Dump aus dem ALTEN Container
docker exec $PG sh -lc 'pg_dumpall -U <user> -c > /tmp/dump.sql; wc -c /tmp/dump.sql'
docker cp $PG:/tmp/dump.sql ~/upgrade/dump.sql
docker exec $PG rm -f /tmp/dump.sql

# b) Volume-Tar als zweiter, unabhängiger Rollback-Punkt
docker run --rm -v <PGVOL>:/data:ro -v ~/upgrade:/backup alpine \
  sh -c 'tar czf /backup/pgdata-pre.tgz -C /data .'

# c) Restore in ein TEMPORÄRES Volume, produktives bleibt unangetastet
docker volume create <neu>_test
docker run -d --name pgtest -v <neu>_test:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=tmp_restore_only -e POSTGRES_DB=postgres postgres:<major>

# d) einspielen, Zählprobe gegen Baseline aus Schritt 1
# e) erst nach bestandener Probe: produktives Volume leeren, gleicher Restore
```

**Container-Namen sind deploy-getimestampt** (`<name>-<uuid>-<YYYYMMDDTHHMMSS>`) und wechseln bei
jedem Deploy. Nie hart kodieren — immer `docker ps | grep <APP_UUID>` auflösen.

### 3b. Wenn das neue Major die alten Daten nicht liest

Nicht jede Migration ist Dump/Restore. Manche Majors brechen das Datenformat so, dass die neuen
Indizes/Tabellen die alten Datensaetze gar nicht auswerten. Dann ist die Historie **nicht verloren**,
sondern nur nicht im neuen Schema — und genau diese Unterscheidung gehoert in den Plan:

- Snapshot im **laufenden** Altstand ziehen (Repository registrieren, Snapshot mit `wait_for_completion`,
  `"state":"SUCCESS"` pruefen), Ordner als eigenes Volume mit explizitem Namen halten.
- Im neuen Stand denselben Ordner read-only einhaengen und unter **umbenanntem** Ziel zurueckspielen
  (`rename_pattern`/`rename_replacement`), damit nichts mit dem neuen Schema kollidiert.
- Ergebnis ehrlich beschreiben: per API abfragbar, **nicht** in den neuen Ansichten. „Daten sind weg"
  ohne diesen Weg ist eine Fehlaussage, „Daten sind migriert" aber auch.
- Fallback, wenn die Volume-Referenz zwischen zwei Deployments nicht sauber funktioniert: Export der
  Datensaetze als Datei auf den Host — weniger elegant, dafuer unabhaengig vom Stack.

### 4. Env-Konfiguration, die NICHT in der Compose steht
Manche Werte liegen im Volume, nicht in der Umgebung: Encryption-Keys, App-Secrets, `config`-Dateien.
Frage aktiv danach, bevor du sie als Env-Var erwartest:
```bash
docker exec $C sh -lc 'ls -la /home/node/.n8n; printenv | grep -c <PREFIX>'
```
Für einen Staging-Test mit DB-Kopie müssen diese Werte mitwandern, sonst sind die Daten darin
unlesbar (verschlüsselte Credentials, Tokens).

## Pitfalls, die jedes Mal Zeit kosten

**Volume-Ownership.** `root:root` im Datenvolume ist in der alten Version folgenlos und tötet die
neue beim ersten Start (`EACCES: permission denied, rename …`). Wenn der Dienst beim Start Dateien
umbenennt oder anlegt, gehört das Volume dem Dienst-User. Fix bei **gestopptem** Stack:
```bash
docker run --rm -v <VOL>:/data alpine chown -R 1000:1000 /data
```
Den richtigen UID/GID aus `docker exec <c> id` nehmen, nicht raten.

**Postgres-Major: MD5-Hashes.** `pg_dumpall` aus einer alten Instanz enthält
`PASSWORD 'md5…'`; die neue Major verifiziert nur noch `scram-sha-256` → nach dem Restore
`password authentication failed`. Fix nach dem Einspielen, ohne das Passwort je in Argumente oder
Logs zu schreiben:
```bash
# SQL-Datei + Variable, Passwort bleibt in der Container-Umgebung
echo "ALTER ROLE <user> WITH PASSWORD :'pw';" > /tmp/alter.sql
docker cp /tmp/alter.sql $PG:/tmp/alter.sql
docker exec $PG sh -c 'psql -U <user> -d postgres -v pw="$POSTGRES_PASSWORD" -f /tmp/alter.sql'
```

**`--clean`-Dumps.** Sie starten mit `DROP DATABASE <db>` / `DROP ROLE <user>`. In ein frisches
Cluster eingespielt sind das **zwei erwartbare Fehler**. Ohne `ON_ERROR_STOP` einspielen und die
Fehlerliste gegen genau diese zwei prüfen — nicht gegen „null Fehler".

**Postgres-Image-Tag ≠ kompatibel.** Ab `postgres:18` liegt `PGDATA` auf
`/var/lib/postgresql/18/docker` und `VOLUME` auf `/var/lib/postgresql`. Ein bestehender Mount auf
`/var/lib/postgresql/data` zeigt dann ins Leere, der Container legt ein anonymes Volume an und
startet mit leerer DB. Vor dem Tag-Wechsel im Dockerfile des Ziel-Images prüfen:
`grep -E 'PGDATA|VOLUME'`. Im Zweifel die konservativere Major nehmen.

**Gleiche Volume-Namen im Ziel-Compose ueberschreiben den Bestand.** Wenn das Upstream-Compose der
neuen Major dieselben Volume-Namen verwendet wie die laufende Installation (typisch: Daten- und
Config-Volume), kollidiert ein zweiter Stack unter demselben Projektpraefix und schreibt in die
produktiven Daten. Kein Redeploy — **neues Projekt / neue App / eigener `COMPOSE_PROJECT_NAME`**
(je nach Plattform), damit ein neues Praefix entsteht. Der alte Stack bleibt gestoppt stehen und ist
der Rollback.

**Manche Dienste pruefen Owner/Gruppe/Modus bei jedem Start und verweigern dann.** Neben dem
Datenvolume betrifft das Zertifikate und Config-Dateien: erwartet wird oft eine bestimmte Gruppe
(z. B. `root:<dienstgruppe>`, `0640`) und fuer Schluessel `0400` in einem `0700`-Verzeichnis.
Fehlermeldungen wie `MISSING`, `UNSAFE`, `INVALID` erscheinen **vor** dem ersten Daemon — also nicht
als Dienstfehler debuggen, sondern Rechte numerisch setzen. Wenn die Gruppe nur im Ziel-Image
existiert, den Init-Schritt **aus diesem Image** laufen lassen, damit `chown root:<gruppe>` aufloest.

**Zustand, der erst beim sauberen Stopp geschrieben wird.** Manche Dienste flushen ihre Registry oder
Gruppenmitgliedschaften erst beim Shutdown. Docker killt 10 s nach `SIGTERM` — Zustand weg, oft ohne
Fehlermeldung (Symptom: alles landet in der Default-Gruppe / im Default-Mandanten). `docker compose
stop -t 120 <service>` statt `restart`, und danach gegenpruefen, dass die Zuordnung angekommen ist.

**Konfiguration ist Neuschreiben, nicht Uebersetzen.** Neue Majors validieren ihre Config oft streng
gegen ein Schema: unbekannte Optionen und doppelte Abschnitte sind Startfehler, nicht Warnungen.
Vorher zaehlen, was in der laufenden Config steht, statt sie zu editieren:
```bash
docker exec "$C" sh -c "grep -oE '^ *<[a-z_-]+' /pfad/konfig.conf | tr -d ' <' | sort | uniq -c | sort -rn"
```
Dann pruefen statt starten: das Werkzeug des Dienstes (`... conf validate`, `... control check`),
sofern vorhanden.

**Deploy ≠ fertig.** Nach dem Deploy dauert die Migration. Erst wenn Healthcheck grün ist UND die
Zählprobe stimmt, ist das Upgrade durch. Ein `running` allein sagt nichts: ein Crash-Loop zeigt
minutenlang `Up … (health: starting)`.

## Wenn der Nutzer eine Prüfung ausdrücklich abwählt

„Ressourcen brauchst du nicht prüfen" heißt: **nicht als eigenen Aufwand betreiben**. Es heißt
nicht, gesehene Zahlen verschweigen. Wer für andere Zwecke ohnehin auf dem Host misst
(`df`, `free`, `nproc`), hat die Werte im Blick — dann gehören sie als **eine Zeile Risiko-Hinweis**
in den Plan, versehentlich und ohne den Auftrag zu blockieren.

Der Grund: die Anforderung des Herstellers und die Realität des Hosts gehen oft weit auseinander
(2 vCPU / 7,4 GB gegen die dokumentierten 4 Cores / 8 GB). Wer das verschweigt, weil es nicht
definiert war, plant einen Dienst, der knapp läuft — und der Nutzer merkt es beim ersten Lastfall.
Formulierung: „Du hast gesagt, ich soll nicht prüfen — beim Messen habe ich es trotzdem gesehen:
<Zahlen>. Es läuft damit, aber <Konsequenz>." Nicht als Nachfrage, nicht als Blocker.

## Verifikation, die zählt
Eine Kette, die ein defektes Upgrade zuverlässig auffliegen lässt:
1. Beide Container `healthy`, `RestartCount` = 0.
2. DB-Version + Tabellenzahl wie erwartet.
3. **Zählprobe** identisch zur Baseline aus Schritt 1 (Datensätze, nicht nur „läuft").
4. Health-Endpoint über den echten Hostnamen, nicht nur intern.
5. **Ein echter Funktionsdurchlauf** — ein Job/Webhook/Query, der die ganze Kette benutzt
   (DB + Credentials + externer Dienst). Ein gesunder Container mit unlesbaren Credentials sieht
   in 1–4 fehlerfrei aus.
6. Logs auf `decrypt`, `EACCES`, `password authentication`, `ERROR` prüfen — nicht auf „läuft".

## Rollback
Im Plan **vor** der Ausführung festhalten, mit konkreten Kommandos:
- Tag zurück + Volume-Tar zurückspielen → funktioniert nur, solange die neue Version die DB noch
  nicht migriert hat.
- Nach erfolgter Migration führt der Weg ausschließlich über Dump/Volume-Tar.
- Dumps und Tar vor dem Schnitt **außerhalb des Hosts** sichern. Ein Backup, das auf der Maschine
  liegt, die man gerade umbaut, ist keins.

## Auto-Updater nach dem Upgrade anpassen
Ein Major-Upgrade ändert die Update-Policy. Prüfe nach dem Schnitt, ob der automatische
Image-Updater die neue Linie richtig behandelt — Details und Verifikation:
`references/image-auto-updater-policy.md`.

## Berichtsform
Der Nutzer will vor der Ausführung einen Plan, und zwar mit den **gemessenen** Werten. Kurz, mit
Tabelle (Ist-Stand), klaren Blockern, Phasen und Rollback. Keine Wiederholung des Ablaufs in Prosa.
HTML-Bericht nur, wenn ausdrücklich gewünscht; dann als eigenständige Seite.