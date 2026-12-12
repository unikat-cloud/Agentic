# AGENTS.md

Diese Datei gilt für alle automatisierten und menschlichen Mitarbeitenden in diesem Repository.

## Zweck

Agentic verfolgt zwei Ziele:

1. **Hermes selbst in Docker betreiben** — nachvollziehbar, reproduzierbar und ohne produktive Zugangsdaten im Repo.
2. **Skills für alle verfügbar machen** — erprobte Fähigkeiten als wiederverwendbare Bausteine dokumentieren und teilen.

Änderungen sollen immer beide Ziele im Blick behalten: Eine Erleichterung beim Betrieb darf die Offenheit der Skills nicht gefährden, und ein neues Skill darf den Betrieb nicht unüberprüft verändern.

## Arbeitsweise

- Auf `main` arbeiten und Änderungen in kleinen, nachvollziehbaren Commits zusammenfassen.
- Bei Änderungen an Compose, Env-Schema oder Skills immer `README.md` und `CHANGELOG.md` mitziehen.
- Keine fremden Repos, Dienste oder Konten ohne ausdrücklichen Auftrag verändern.
- Nach einem Push den Erfolg über die GitHub-API prüfen; eine Erfolgsmeldung allein ist kein Beweis.

## Betrieb und Secrets

- `.env` wird nie committet. `.env.example` ist das verbindliche Schema.
- Keine Tokens, Passwörter, OIDC-Client-Secrets, echten Hostnamen, IPs oder internen Pfade in Dateien, Commits, Issues oder Pull Requests.
- Image-Tags, Ports und Zugangswerte gehören in Variablen, nicht in die Compose.
- Wenn die Compose geändert wurde, vorher `docker compose config` prüfen.
- Ein versehentlich versioniertes Secret sofort melden und rotieren; eine History-Bereinigung wird separat abgestimmt.

## Compose-Regeln

- Der Stack besteht aus `hermes`, `hindsight` und `hindsight-db` in `hermes-net`.
- Die Abhängigkeit `hindsight` → `hindsight-db` mit `service_healthy` sowie die Healthchecks nicht entfernen.
- Container-Pfade wie `/opt/data` und `/var/lib/postgresql/18/docker` bleiben erhalten.
- Volumes `hermes-data` und `hindsight-pg` nicht ohne Abstimmung umbenennen oder entfernen.

## Skills

- `skills/` ist absichtlich ein Platzhalter. Keine Skills ohne gemeinsame Auswahl und Freigabe hochladen.
- Ein Skill ist ein eigener Ordner mit einer `SKILL.md`: kurzer Zweck, klarer Auslöser, erwartetes Ergebnis.
- Vorschläge laufen über ein Issue; Auswahl und Veröffentlichung erfolgen in einem eigenen Schritt.
- Der Skill-Hub bleibt die Bezugsquelle zur Laufzeit; dieses Repository hält die Definitionen nachvollziehbar und offen.

## GitHub-Hinweise

- Zuständiges Repo ist `unikat-cloud/Agentic`.
- Für dieses Repo den MCP-Server `github` verwenden. Der Server `github_work` gehört zum Konto `ee-mto` und darf hier nicht verwendet werden.
- Andere Repos des Accounts nicht ohne expliziten Auftrag löschen oder umbenennen; `mcp-lockfile-bootstrap` bleibt unangetastet.

## Dokumentation

- `README.md` beschreibt Ziele, Aufbau und Nutzung.
- `CONTRIBUTING.md` regelt Beiträge.
- `SECURITY.md` regelt Meldungen.
- `CHANGELOG.md` hält die Änderungen nachvollziehbar.
