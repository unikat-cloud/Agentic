---
name: postgres-container-backup
version: 1.0.0
author: Hermes Agent
license: MIT
description: "Backup and restore-test PostgreSQL inside Docker containers."
metadata:
  hermes:
    tags: [postgres, docker, coolify, backup, restore, pg_dump]
---

# PostgreSQL-Backup im Docker-Container (pg_dump + Restore-Test)

## When to Use

Bei `pg_dump`/Restore für eine PostgreSQL-Instanz, die in einem Docker-/Coolify-Container läuft — besonders, wenn kein Host-`psql`, kein passwortloses sudo und ein zweiter Host für eine Offsite-Kopie vorhanden ist.

## Scope vor dem Anlegen klären (gilt für diesen Nutzer)

Auf den Proxmox-/PBS-Hosts dieses Nutzers ist das VM-Backup die vorgesehene Sicherungsebene. Eine In-Guest-`pg_dump`-Kette mit Timer, Secret, Offsite-Kopie und Restore-Test ist ein Übergangswerkzeug, keine dauerhafte Backup-Strategie. Vor dem Anlegen zuerst klären, ob die VM bereits in die Proxmox-Sicherung eingebunden ist; wenn ja, nicht eigenmächtig eine zweite Kette installieren oder sie dem Nutzer als erforderlich hinstellen. Nach Abschluss einer Migration die temporäre Kette außer Betrieb nehmen, sobald die VM-Sicherung als zuständig bestätigt ist — inklusive Timer, Secret, SSH-Schlüssel, Alias und Dumps auf **allen** beteiligten Hosts.

## Reihenfolge

1. **Ziel auflösen.** Container über den Compose-Service-Namen finden, nicht über einen hartkodierten Namen mit Deploy-Timestamp:
   `docker ps --format '{{.Names}}|{{.Image}}|{{.Status}}' | grep <service>`.
2. **Secret einmalig bereitstellen.** Den Wert aus der laufenden App/Config in eine `0600`-Datei des ausführenden Users schreiben (nie ausgeben, nie ins Repo). Beim Aufruf nur als Env-Referenz übergeben: `docker exec -e <ENV_NAME> <ctr> …`. Der Wert darf nie in der Kommandozeile, in Logs oder im Skill-Text stehen.
3. **Dump nach stdout** des DB-Containers schreiben, damit keine Dateirechte im Container geklärt werden müssen:

   ```bash
   if ! docker exec -e "$SECRET_ENV_NAME" "$CTR" \
        sh -c 'PGPASSWORD="$PG_BACKUP_PASSWORD" exec pg_dump -h 127.0.0.1 -U "$1" -d "$2" -Fc' \
        sh "$DB_ROLE" "$DB_NAME" > "$DUMP_FILE"; then
     die "pg_dump fehlgeschlagen"
   fi
   ```

   Danach Exit-Code, Dateigröße > 0 und `pg_restore -l "$DUMP_FILE" >/dev/null` prüfen. Erst mit `sha256sum` signieren.
4. **Zweite Kopie** über einen dedizierten SSH-Key auf einen zweiten Host legen und dort die sha256-Summe gegenlesen. Nicht denselben Key wie für Admin-Zugriffe verwenden.
5. **Restore-Test gegen eine Wegwerf-DB**, nie gegen die Produktions-DB. SQL-Helper über TCP, mit dem OS-User des Images und dem DB-Rollen-Namen als Argument:

   ```bash
   db_psql() {
     local db="$1" sql="$2"
     docker exec -e "$SECRET_ENV_NAME" "$CTR" \
       sh -c 'PGPASSWORD="$PG_BACKUP_PASSWORD" exec psql -XAtq -v ON_ERROR_STOP=1 -h 127.0.0.1 -U "$1" -d "$2" -c "$3"' \
       sh "$DB_ROLE" "$db" "$sql"
   }
   ```

   Vorab prüfen, dass die Test-DB nicht existiert (sonst abbrechen), `CREATE DATABASE`, dann `pg_restore --no-owner --no-privileges --exit-on-error -h 127.0.0.1 -U "$DB_ROLE" -d "$TEST_DB" < "$DUMP_FILE"`. Tabellenanzahl und Zeilenanzahl mehrerer großer Tabellen gegen die Quelle vergleichen — eine reine Tabellenanzahl ist zu schwach. `DROP DATABASE ... WITH (FORCE)` im Erfolgsfall **und** in einem EXIT-Trap; danach Secret-Env unsetten.
6. **Planung ohne root.** Wenn kein passwortloses sudo existiert: systemd-**User**-Timer mit `OnCalendar`, `Persistent=true`, `StandardOutput=append:…`, und `loginctl enable-linger <user>`. Danach `systemctl --user is-active <timer>` und `systemctl --user list-timers` prüfen. Kein System-Cron anlegen, der als root das Passwort lesen müsste.
7. **Retention vor dem Löschen festlegen.** Mindestens zwei verifizierte Generationen behalten: den letzten Timer-Dump und einen zusätzlichen, per Restore-Test bestätigten Referenz-Dump. Ältere Dumps samt `.sha256` nur löschen, wenn ihre Hashes und die der verbleibenden Dumps auf **jeder** Kopie geprüft sind — sonst fehlt nach dem Aufräumen die letzte Rückfallebene.

## Pitfalls

- **`docker exec -u <db-role>` ist falsch, wenn die DB-Rolle kein OS-User im Image ist.** Alpine-Postgres-Images haben meist nur den OS-User `postgres`, während die DB-Rolle z. B. `stalwart` heißt. `-u postgres` (oder Default-User) verwenden und `-U <db-role>` / `PGUSER` für die DB-Authentifizierung setzen.
- **Ohne `-h 127.0.0.1` greift der Unix-Socket.** Dann wird `PGPASSWORD` ignoriert und Peer-Auth schlägt fehl (`FATAL: role "postgres" does not exist` oder `28P01`). Immer explizit TCP verwenden.
- **Passwörter mit Sonderzeichen nie in den `sh -c`-String interpolieren.** Nur den Env-Namen hineingeben; die Shell im Container liest ihn zur Laufzeit.
- **Vor jeder DB-Authentifizierung den Secret-Wert normalisieren.** Die Ausgabe von `printenv` und das Auslesen einer Datei hängen ein Newline an, `.env`-Zeilen können den Wert in Anführungszeichen speichern, Compose entfernt die Quotes beim Laden von `env_file`. Eine Auth-Probe mit rohem Dateiinhalt oder roher `.env`-Zeile liefert `28P01`, obwohl der kanonische Wert stimmt. Nur Länge und Hash-Präfix der getrimmten Form vergleichen; den Wert über die Container-Env an die Probe geben, nie über eine Datei oder `.env`-Zeile.
- **Ein existierender Test-DB-Name ist ein Abbruchgrund**, kein Überschreibgrund — sonst werden fremde Daten gelöscht. Vorab `SELECT 1 FROM pg_database WHERE datname=...` und bei Treffer stoppen.
- **Nur Exit-Code 0 reicht nicht.** Leere Datei, fehlender `pg_restore -l`-Erfolg und abweichende Zeilenzahlen müssen den Lauf rot machen. Ein still mit `|| true` abgefangener Restore-Test ist wertlos.
- **`pg_dump` ist kein PITR.** WAL/Base-Backup separat bewerten und nicht als „verfügbar“ dokumentieren, bevor es getestet ist.