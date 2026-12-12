---
name: stalwart-tls-dns
description: "Stalwart-Betrieb: TLS/DNS/TLSA, Admin-JMAP, Wartungstasks."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [stalwart, dnssec, dane, tlsa, acme, opnsense, cloudflare]
    related_skills: [opnsense-haproxy, mcp-server-effizient-nutzen]
---

# Stalwart TLS/DNS-Betrieb (v1.2.3)

## When to Use

 Bei Fragen zu Stalwart-Zertifikaten, ACME-Erneuerung, Cloudflare-DNS, DANE/TLSA (insbesondere `_443._tcp.*`), zum Admin-JMAP-Zugriff und zu JMAP-Wartungstasks (Reindex, Spam-Retrain) nach Store-Migrationen.

## Zwei getrennte Zertifikats-Owner

- Öffentliches `:443`: HAProxy auf OPNsense terminiert mit `*.${HOST}` / `*.${HOST}`; Erneuerung durch `os-acme-client` per DNS-01/Cloudflare (Cron 03:17 `sign-all-certs`, 03:47 `haproxy reload`). Caddy ist entfernt.
- Mail-Ports 25/465/587/993/995/4190 und interner HTTPS-Listener `${PORT}`: Stalwart mit eigenem ACME-Provider DNS-01/Cloudflare, eigene LE-Accounts, `AcmeRenewal`-Tasks. Stalwart hört intern auf 443, kann aber öffentlich nicht mit HAProxy denselben Port teilen.

## TLSA-443-Falle

- `dnsManagement: Automatic` mit `publishRecords.tlsa=true` hardcodiert TLSA für 25/465/993/995 **und 443**. Es gibt keinen Port-Filter, keine Custom-Record-Overrides und kein `customRecords`-Feld.
- Nach **jeder** erfolgreichen ACME-Order wird ein `DnsManagement`-Task erzeugt und das komplette TLSA-RRset neu geschrieben — auch ohne geänderte Hashes. Manuell gelöschte `_443._tcp.*`-Records kommen dadurch zurück (hier: 04.01.2027). Nicht periodisch, nicht bei jedem Start.
- Beide Zonen sind DNSSEC-signiert (DS im `.de`, `AD=true`). Ein falscher TLSA ist für DANE-fähige HTTPS-Clients ein harter Validierungsfehler; normale Browser und SMTP-DANE sind unberührt.
- Mail-Tester-Scores prüfen weder DANE/TLSA noch TLS als eigene Punkte. TLSA-RRsets und SPKI-Hashes daher immer separat gegen DoH und echte Port-Handshakes verifizieren; ein 10/10-Mail-Test ersetzt diese Gegenprobe nicht.
- Stalwart veröffentlicht CAA mit dem `accounturi` **seines** LE-Accounts und ersetzt das gesamte `_acme-challenge.<domain>`-TXT-RRset — ein zweiter ACME-Client kollidiert.

## Admin-Zugriff

- WebUI-Login über `http://${HOST_IP}:${PORT}` scheitert mit `Unknown client id` (OAuth-Client nicht registriert); der öffentliche Hostname ist aus dem Agenten-Netz nicht erreichbar.
- Für lesende JMAP-Calls den im Vault gespeicherten `API_…`-Key als `Authorization: Bearer ${TOKEN} gegen `http://${HOST_IP}:${PORT}/jmap/` nutzen. TOTP gilt nicht für API-Keys/App-Passwörter. Key nie in Chat/Logs/Dateien schreiben.
- Zeigt die SPA nur den Username-Schritt: auf derselben Origin ein minimales sichtbares Formular mit `username` und `password` injizieren, per `browser_vault` füllen und den Token im selben `browser_exec`-Aufruf aus dem DOM lesen — nie ausgeben. `Email/query` erfordert `urn:ietf:params:jmap:mail` in `using`.

## JMAP-Wartungstasks (nach Store-Migration/Index-Reparatur)

- Anlegen über `POST /jmap/` mit `using:["urn:ietf:params:jmap:core","urn:stalwart:jmap"]` und `x:Task/set` → `create`. Es gibt **kein** `x:Task/create` und keine Felder `type`/`action`: Diskriminator ist `@type`, Operation ist `maintenanceType`.
- Werte sind lowercase: `@type:"StoreMaintenance", maintenanceType:"reindexAccounts"` und `@type:"SpamFilterMaintenance", maintenanceType:"retrain"`. `status` explizit als `{ "@type":"Pending", due:<ISO-8601> }` setzen; eine `due` in der Vergangenheit startet sofort. Antwort unter `created` liefert die Task-ID; `notCreated` enthält einen SetError.
- Erfolg heißt **nicht** `Completed`: der Status-Enum kennt nur `Pending/Retry/Stalled/Failed`. Ein erfolgreicher Task verschwindet aus `x:Task/get` und `x:Task/query`. Identische Tasks sind Singletons — erneutes Create ersetzt einen bereits geplanten Task.
- `reindexAccounts` ist nur ein Fan-out: v1.2.3 erzeugt pro Account einen `AccountMaintenance(reindex)`-Task, gestreut über 0–300 s. Das Verschwinden des Store-Tasks beweist **nicht**, dass alle Indizes fertig sind; gegenprüfen mit `x:IndexQueueStatus/query` (`queuedUpdates`/`queuedDeletions`, `status`) und den Account-Tasks.
- Nachprüfung nach Abschluss: `x:IndexQueueStatus/query` muss 0 Einträge liefern, die `reindexAccounts`-ID und die Account-Task-ID müssen in `x:Task/get` als `notFound` erscheinen. Für den outbound Queue ist `x:QueuedMessage/query` der korrekte Management-Call (`ids: []` = leer); `x:Queue/query` liefert `unknownMethod`.
- `retrain` startet asynchron und endet selbst sofort. Abschluss oder Übersprung stehen nur im Log: `spam.train-started`, `spam.train-completed`, `spam.model-not-ready`. Ohne Enterprise-Lizenz und bei zu wenigen Samples wird das Training übersprungen — nicht als Migrationsfehler weiterverfolgen.
- Nach einem Store-Import sind beide Tasks nötig: der Suchindex wird nicht exportiert, Trainingsdaten/Modell wandern nicht mit.
- Vollständige JSON-Beispiele und Primärquellen: `references/jmap-wartungstasks.md`.

## Bewährtes Cleanup-Muster

- Bewährtes Cleanup-Muster: `--dry-run` → Backup der betroffenen Zone (0600) → DELETE nur der Allowlist-Namen → DoH-Verifikation. Auf dieser Installation seit 06.12.2026 **aktiv**: `/usr/local/sbin/stalwart_tlsa443_cleanup.py` (700 root:wheel) mit genau 9 `_443._tcp.*`-FQDNs, Log `/var/log/stalwart-tlsa443-cleanup.log`. Läuft täglich 03:55 über configd-Action `[cleanup]` in `/usr/local/opnsense/service/conf/actions.d/actions_stalwart_tlsa443.conf` und Cron-Job `//OPNsense/cron/jobs/job` (`enabled=1`, `origin=cron`, sichtbar in `/var/cron/tabs/nobody`); `[dryrun]` für Tests. Vor der XML-Änderung wurden zwei Backups unter `/conf/backup/manual-stalwart-tlsa443-cron-*.xml` (600) angelegt. Token nur zur Laufzeit aus `/conf/config.xml`, nie in Log/Doku. Nie `_25/_465/_993/_995._tcp.mail` anfassen.

## Alarmierung bei Cleanup-Fehlern (final, 06.12.2026)

- Das Cleanup-Script postet bei jedem Lauf `{status, error, mode, timestamp}` per `post_status()` als HTTP-POST an `${WEBHOOK_URL}`; ein Webhook-Fehler ändert den Exitcode nicht. Backup `/conf/backup/manual-stalwart-tlsa443-cleanup-${TIMESTAMP}.py`, `py_compile`/dryrun/apply Exit 0, Cron 03:55 unverändert.
- Webhook `POST` (`authentication=none`, `responseMode=responseNode`) → n8n-Workflow `${UUID}` „Stalwart TLSA-443 Cleanup → Zabbix", `version`/`activeVersion` `${UUID}` (aktiv), 5 Nodes: „Prepare TLSA Alert" (Status + Base64-Fehlertext), SSH auf `${HOST}` (Credential `${UUID}`), „Fail On SSH Error" (`code != 0` → Fehler, errorWorkflow `${UUID}`), RespondToWebhook 200.
- Sender `/opt/monitoring/stalwart-tlsa443-alert.py` (`755 root:root`) auf `${HOST}`: ein `zabbix_sender`-Aufruf pro Item, PSK-Datei `/opt/monitoring/zabbix-trapper.psk`, Identity `${HOST}`; Keys `stalwart.tlsa443.cleanup_status` und `stalwart.tlsa443.cleanup_error`; `--error-b64` zusätzlich zu `--error`. Die Items selbst liegen auf dem Zabbix-Host `${HOST}`.
- Zabbix Host `${HOST}` (${UUID}): Item ${UUID} (unsigned, 0=OK/1=Fehler) mit Trigger ${UUID} (P3 Average, `last=1`), Item ${UUID} (character, Fehlertext) mit Trigger ${UUID} (P2 Warning, `nodata(26h)`).
- End-to-End verifiziert 06.12.2026 ~16:39Z: `status=1` → HTTP 200, ${UUID}=1, ${UUID}=„TEST-Alarm End-to-End", n8n-Execution ${UUID} success; `status=0` → HTTP 200, ${UUID}=0, ${UUID}=„OK", Trigger ${UUID} `value=0`.
- Der Webhook ist ohne Auth: nur intern/firewallseitig erreichbar halten. Keine Token-, PSK- oder Passwort-Werte in Chat, Logs oder Doku notieren.