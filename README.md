# Agentic

Bereinigte Hermes-Agent-Konfiguration als Ausgangspunkt für eine eigene Instanz.

## Inhalt

- `docker-compose.yml` — Hermes mit Hindsight und PostgreSQL, alle Werte als Variablen.
- `.env.example` — nur Variablennamen, keine Zugangsdaten.
- `skills/` — Platzhalter für die Skills, die wir gemeinsam auswählen und später ergänzen.

## Nutzung

```bash
cp .env.example .env
# Werte in .env setzen; .env bleibt lokal und wird nicht versioniert.
docker compose up -d
```

Keine Tokens, Passwörter oder internen Hostnamen in diesem Repository ablegen.
