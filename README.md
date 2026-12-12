# Agentic

Agentic verfolgt zwei Ziele:

1. **Hermes selbst in Docker betreiben.** Dieses Repository liefert eine bereinigte Compose, mit der eine eigene Instanz nachvollziehbar und ohne produktive Zugangsdaten im Repo gestartet werden kann.
2. **Skills für alle verfügbar machen.** Die Fähigkeiten, die sich im Betrieb bewähren, sollen als wiederverwendbare Bausteine dokumentiert und der Community zugänglich gemacht werden.

## Warum beides zusammen?

Ein Agent ist nur so gut wie die Umgebung, in der er läuft, und die Fähigkeiten, die er nutzen kann. Deshalb stehen hier zwei Dinge gleichberechtigt nebeneinander: ein reproduzierbarer Docker-Stack als Fundament und eine offene Sammlung von Skills als Nutzen für alle, die einen eigenen Agenten betreiben.

Alles in diesem Repository ist absichtlich ohne echte Hostnamen, Zugangswerte oder Tokens. Was lokal gebraucht wird, gehört in eine nicht versionierte `.env`.

## Aufbau

Der Stack besteht aus drei Diensten in einem gemeinsamen Netz `hermes-net`:

| Dienst | Aufgabe | Gesundheitsprüfung |
| --- | --- | --- |
| `hermes` | Gateway und Admin-Dashboard; API auf `8642`, Webapp auf `9120`, Dashboard intern auf `9119` | `curl` auf `/health` und `/api/status` |
| `hindsight` | Langzeitgedächtnis des Agenten mit `pgvector` | `python3`-Aufruf von `/health` auf Port `8888` |
| `hindsight-db` | PostgreSQL mit `pgvector`, startet vor Hindsight | `pg_isready` |

Die Volumes `hermes-data` und `hindsight-pg` halten Zustand und Datenbankdaten. Alle Werte — Image-Tags, Host-IP, Ports, OIDC, Datenbank- und Modellzugang — kommen aus Variablen. Die verbindliche Liste steht in `.env.example`.

## Schnellstart

Voraussetzungen: Docker mit Compose-Plugin, ein OIDC-Anbieter sowie erreichbare Modell- und Embedding-Endpunkte.

```bash
git clone https://github.com/unikat-cloud/Agentic.git
cd Agentic
cp .env.example .env
# Werte in .env setzen; keine Secrets committen.
docker compose up -d
docker compose ps
```

Danach die Healthchecks prüfen, zum Beispiel gegen `${HERMES_HOST_IP}:${HERMES_GW_PORT}/health`. Die Webapp liegt auf `${HERMES_HOST_IP}:${HERMES_WEB_PORT}`.

## Konfiguration

| Gruppe | Enthaltene Variablen | Zweck |
| --- | --- | --- |
| Images | `HERMES_IMAGE`, `HINDSIGHT_IMAGE`, `HINDSIGHT_DB_IMAGE` | Versionen festlegen, ohne die Compose zu ändern |
| Adressen | `HERMES_HOST_IP`, `HERMES_GW_PORT`, `HERMES_WEB_PORT` | Gateway und Webapp auf dem eigenen Host erreichbar machen |
| OIDC | `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_SCOPES` | Dashboard-Anmeldung anbinden |
| Hindsight / PostgreSQL | `HINDSIGHT_API_DATABASE_URL`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | Langzeitgedächtnis und Datenbank verbinden |
| Modell / Embeddings | `HINDSIGHT_API_LLM_BASE_URL`, `HINDSIGHT_API_LLM_API_KEY`, `HINDSIGHT_API_EMBEDDINGS_OPENAI_BASE_URL` | Hindsight an die eigenen Endpunkte anschließen |

`.env` ist über `.gitignore` ausgeschlossen. Wenn ein Secret versehentlich versioniert wurde: sofort rotieren und melden, siehe [SECURITY.md](SECURITY.md).

## Skills

Der Ordner `skills/` enthält die Fähigkeiten, die wir gemeinsam ausgewählt und für alle verfügbar gemacht haben. Er ist nach Einsatzgebieten gegliedert:

| Gruppe | Skills |
| --- | --- |
| `docker/` | `postgres-container-backup`, `compose-service-upgrade` |
| `audits/` | `opnsense-audit`, `hugo-website-audit`, `stalwart-audit`, `mcp-server-audit-checklist` |
| `operations/` | `opnsense-package-ops`, `service-decommission`, `webhook-subscriptions`, `proxmox-operations`, `stalwart-tls-dns`, `zabbix-operations`, `wazuh-operations` |
| `mcp/` | `mcp-server-effizient-nutzen`, `litellm-spend-audit`, `github-mcp-workflow`, `n8n-mcp-workflow-ops` |

Ein Skill ist ein eigener Ordner mit einer `SKILL.md`: kurzer Zweck, klarer Auslöser, erwartetes Ergebnis. Alle Definitionen sind bereinigt und enthalten keine internen Hostnamen, Konten, Zugangsdaten oder Pfade. Vorschläge laufen weiter über ein Issue; die Auswahl und Veröffentlichung erfolgt in einem eigenen Schritt, damit nichts unabgestimmt landet. Der Skill-Hub bleibt die Bezugsquelle zur Laufzeit; dieses Repository hält die Definitionen nachvollziehbar und offen.

Wer eigene Fähigkeiten beisteuern will, findet den Ablauf in [CONTRIBUTING.md](CONTRIBUTING.md).

## Dokumente

- [Contributing](CONTRIBUTING.md)
- [Security](SECURITY.md)
- [Changelog](CHANGELOG.md)
- [AGENTS.md](AGENTS.md)
- [HERMES SOUL](HERMES-SOUL.md)
- [HERMES Agent](HERMES-AGENT.md)

## Lizenz

MIT — siehe [LICENSE](LICENSE).
