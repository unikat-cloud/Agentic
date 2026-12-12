---
name: proxmox-operations
description: "Proxmox VE: Exposition messen, haerten, fail2ban."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [proxmox, pve, haertung, fail2ban, exposition, notfallzugang, firewall]
    related_skills: [firewall-audit, opnsense-caddy, wazuh-operations]
platforms: [linux]
---

## When to Use

Alles am Proxmox-Host selbst: „welche Ports sind von aussen erreichbar", Management-Zugang
absichern, Notfallzugang entwerfen, fail2ban gegen Login-Rateversuche, TFA-/Token-Bestand prüfen,
Router-Rolle des Hosts (DNAT) verstehen. Nicht für VM-Inhalte und nicht für die Firewall-GUI — für
OPNsense-Regeln siehe `firewall-audit`, für Caddy-vHosts `opnsense-caddy`.

Support-Dateien:

- `references/fail2ban-proxmox.md` — welche Muster sich lohnen (gemessen) und welche nicht,
  Filter und Jails, Stufenplan, Rückweg, Überwachung ohne sudo — inklusive der Sperrfalle bei
  vorgeschaltetem Reverse Proxy, der eingebauten XFF-Lösung über `/etc/default/pveproxy` und der
  Zuordnungsgrenze beim `pvedaemon`.

## Grundregel: Exposition messen, nicht aus der Firewall-Konfiguration schliessen

Die Frage „ist Port X offen" wird regelmässig falsch beantwortet, weil drei Dinge unabhängig sind:
was die Firewall weiterleitet, was der Host selbst lauscht, und für welche Adressfamilie beides gilt.

```bash
pveversion; pve-firewall status                      # Firewall-Dienst vs. Firewall aktiv
ss -lntp | awk '$4 ~ /^(\*|0\.0\.0\.0):/'           # was wirklich auf allen Adressen lauscht
iptables -t nat -S PREROUTING                        # Weiterleitungen des Hosts
ip6tables -S                                          # gibt es ueberhaupt v6-Regeln?
iptables --version                                    # legacy oder nftables-Backend
```

### Die DNAT-Ausnahme ist der eigentliche Befund

Wenn der Proxmox-Host die öffentliche IP hält und die Firewall eine VM darauf ist, steht in der
NAT-Kette typischerweise:

```
-A PREROUTING -i vmbr0 -p tcp -m multiport ! --dports ${PORT},8006 -j DNAT --to-destination <firewall-wan>
```

Das `!` heisst: **alles ausser** diesen Ports geht an die Firewall — die genannten Ports werden vom
Host selbst bedient. Wer nur „die Firewall hat keine Regel für 8006" liest, schliesst daraus
fälschlich „nicht erreichbar". Beleg ist der Zugriff im Dienst-Log, nicht die Firewall-Regel:

```bash
awk '{print $1}' /var/log/pveproxy/access.log | sort | uniq -c | sort -rn | head
```

Stehen dort öffentliche Adressen, kommt der Verkehr direkt am Host an und läuft an der Firewall
vorbei.

### IPv6 ist eine zweite, oft ungefilterte Welt

Die `nat`-Kette ist IPv4. Eine v6-Adresse auf `vmbr0` heisst: `pveproxy` (lauscht auf `*:8006`) ist
über IPv6 erreichbar, auch wenn IPv4-Weiterleitung und -Filter lückenlos sind. `ip6tables -P INPUT
ACCEPT` ohne eine einzige Regel ist der Normalfall nach einer Standardinstallation. Jede Aussage
„Port ist zu" braucht beide Familien, sonst ist sie halb.

## Notfallzugang: unabhängig statt offen

Der verbreitete Kompromiss „Port bleibt offen, falls die Firewall mal weg ist" löst das falsche
Problem. Wenn der Proxmox-Host die Firewall als VM hostet, ist der **key-only SSH-Zugang auf den
Host** bereits ein von der Firewall unabhängiger Notfallweg — und `qm start <vmid>`, `qm list`,
`pct enter` decken den Notfall ab. Die Weboberfläche trägt dazu nichts bei, weil man dort dieselben
Befehle braucht.

| Variante | Was offen bleibt | Unabhängig von der Firewall | Haken |
|---|---|---|---|
| key-only SSH auf dem Host | ein Port, ohne Passwort nutzbar | ja | Konsole statt GUI |
| Management-Port an die Firewall weiterleiten | derselbe Port, ein Hop mehr | **nein** | bringt sicherheitstechnisch nichts, kostet Abhängigkeit |
| WireGuard/Mesh auf dem Host | ein UDP-Port bzw. nichts | ja | Peer-Verteilung |
| Provider-KVM/Rescue | nichts | ja | buchbar, nicht dauerhaft vorhanden |

Merksatz für die Empfehlung: „Ein Notfallweg muss **unabhängig** sein, nicht **offen**." Wer den
Management-Port durch die Firewall leitet, um ihn zu schliessen, baut genau die Abhängigkeit ein,
die er vermeiden wollte.

## TFA-Bestand messen, nicht annehmen

„Alle Accounts haben 2FA" ist eine Annahme, die selten stimmt. Zwei Quellen, beide nötig:

```bash
pveum user list --output-format json | python3 -c \
  "import sys,json;[print(u['userid'],'aktiv='+str(u.get('enable',1))) for u in json.load(sys.stdin)]"
python3 -c "import json;print('\n'.join(sorted(json.load(open('/etc/pve/priv/tfa.cfg')).get('users',{}))))"
pveum user token list <user>                          # Tokens je Benutzer
```

- Nur Benutzer aus `tfa.cfg` haben einen zweiten Faktor; PVE-Realm-Konten ohne Eintrag sind
  passwort-only, auch wenn sie aktiv sind.
- **API-Tokens umgehen TFA konstruktiv.** Ein Token mit `expire=0` ist ein unbegrenztes
  Passwort-Äquivalent — beim TFA-Audit immer mitnennen.
- 2FA schützt nur den Anmeldeweg. Vor der Authentifizierung greift kein zweiter Faktor, und genau
dort liegen die Fehler, die Appliance-Software real treffen. TFA ist deshalb kein Argument dafür,
einen Management-Port im Internet zu lassen.

## Login-Angriffe erkennen: zwei Muster, zwei Spuren

Details, Filter und Jails: `references/fail2ban-proxmox.md`. Die Kernaussage vorab, weil sie die
Werkzeugwahl entscheidet:

- Proxmox antwortet auf einen fehlgeschlagenen Ticket-Request über den URL-Weg mit **HTTP 200 und
  `{"data":null}`**, nicht mit 401. Ein Filter auf Statuscodes fängt nichts.
- Die verlässliche Spur ist das Journal: `pvedaemon[…]: authentication failure; rhost=… user=…`.
- Angriffe über `GET …/access/ticket?…password=` erscheinen **nur** im Access-Log, nicht im Journal.
  Die echte Weboberfläche sendet `POST` ohne Query-Parameter — Passwort in der URL ist immer ein
  Angriff.
- Ergänzend tragen zwei Signaturen, die kein legitimer Client erzeugt: `401` auf `/api2/json/…`
  (auch Versuche, die nicht bis PAM kommen) und Pfade, die es auf einem PVE nie gibt
  (`wp-login.php`, `.env`, `.git`, `index.php`). Raten- und 4xx-Schwellen dagegen treffen den
  Betreiber mit offener GUI — die Oberfläche pollt selbst im Sekundentakt.

**Access-Log-Zeilen enthalten Klartext-Passwörter** (die der Angreifer rät). Nie unredigiert in
Berichte oder Antworten übernehmen: den Teil ab `password=` ersetzen.

## Hinter einem Reverse Proxy: Quell-IP vor dem Jail-Bau klären

Wenn der Management-vhost hinter HAProxy/Caddy hängt, protokolliert pveproxy zuerst nur den
TCP-Peer. Vor jedem Jail-Ausbau die Treffer **nach Quell-IP aufschlüsseln**: kommen fast alle vom
Proxy, sperren die neuen Jails nichts, weil die Proxy-IP in `ignoreip` steht. PVE kann XFF eingebaut
auswerten — `/etc/default/pveproxy` mit `PROXY_REAL_IP_HEADER` und
`PROXY_REAL_IP_ALLOW_FROM=<proxy-ip>`. Die Whitelist gilt dem **TCP-Peer**, nie dem Header allein;
ohne sie kann ein Client seine protokollierte Adresse selbst bestimmen. Danach immer mit einem
eindeutigen Query-Parameter durch den vhost und einem gefälschten XFF direkt an die Host-IP
gegenprüfen. Details und die `pvedaemon`-Grenze: `references/fail2ban-proxmox.md`.

## Berichte und Entscheidungen

- Zahlen vor Meinung: Fehlversuche/24 h, eindeutige Quell-IPs, legitime gegen angreifende Requests,
  offene Ports je Adressfamilie. Diese Tabelle ersetzt jede Prosa-Einschätzung.
- Firewall- und Port-Entscheidungen trifft der User. Der Agent liefert Messung, Varianten mit
  Haken und eine Empfehlung — und setzt Regeln erst nach Freigabe.
- Wird ein Risiko bewusst akzeptiert, gehört das dokumentiert, samt der Konten ohne zweiten Faktor.

## Do's / Don'ts

- ✅ Vor jeder Aussage über Erreichbarkeit `ss`, `iptables -t nat -S PREROUTING` und `ip6tables -S`
  zusammen lesen — die drei beantworten drei verschiedene Fragen.
- ✅ Bei „Port ist bewusst offen als Notfallweg" die Unabhängigkeit prüfen, nicht die Offenheit:
  existiert ein Weg, der auch bei toter Firewall-VM funktioniert?
- ✅ TFA-Bestand über `tfa.cfg` **und** `pveum user list` erheben und API-Tokens separat nennen.
- ❌ Aus „die Firewall hat keine Regel für Port X" nicht schliessen, X sei zu — eine DNAT-Ausnahme
  (`! --dports …`) bedeutet das Gegenteil.
- ❌ Eine v4-Filterregel nicht als „Port geschlossen" verkaufen, solange `ip6tables` leer ist und der
  Host eine globale v6-Adresse hat.
- ❌ Den Management-Port nicht durch die Firewall leiten, um ihn zu „schliessen" — das erzeugt die
  Abhängigkeit, die der Notfallweg vermeiden soll, ohne Sicherheitsgewinn.
- ❌ Keinen `iptables`-Regelsatz als dauerhaft melden, solange er nicht persistiert ist; ein Host-Neustart
  löscht ihn.
- ❌ Access-Log-Zeilen mit `password=` nicht unredigiert zitieren.
- ❌ `bantime.factor` nicht als Stufenliste lesen: die Default-Formel multipliziert zusätzlich mit
  2^ban.Count, `factor = 24` ergab 1 h / 48 h / 4 d. Explizite `bantime.multipliers` setzen und
  `dbpurgeage` mindestens so hoch wie `bantime.maxtime`.
- ❌ Nach einer Änderung an `action =` nicht nur `fail2ban-client reload` vertrauen — nur ein
  vollständiger Neustart übernimmt Actions; mit einer Kontroll-IP gegen die Kernel-Regel prüfen. Details
  und weitere Fallen in `references/fail2ban-proxmox.md`.
- ❌ Bei Root-Aktionen über ein gespeichertes Shell-Environment nicht annehmen, es sei der Host aus
  dem Gespräch — der Store ist an **einen** Host gebunden. Vor dem ersten schreibenden Befehl
  `hostname` **im selben Store** abfragen; sonst landen Paketinstallation und Firewall-Regeln auf
  einem anderen Server der Flotte und müssen dort zurückgebaut werden (inklusive der
  Abhängigkeiten, die der Paketmanager mitgezogen hat).
- ✅ Auf einem Hypervisor die offenen Ports nach Zweck trennen: was der User bewusst als
  Notfallweg offen lässt (Management-GUI, SSH), bleibt seine Entscheidung — Dienste, die nur
  intern gebraucht werden (Agent-Ports, Konsolen-Proxy), gehören trotzdem eingegrenzt. Sie sind
  niemandes Notfallweg und stehen nur zufällig im Internet.