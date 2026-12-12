---
name: mcp-server-audit-checklist
description: "Prüft und verbessert MCP-Server in drei Phasen: Protokoll, Handler, Sicherheit und Betrieb."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [mcp, audit, protokoll, sicherheit, checkliste]
---

# MCP-Server-Audit-Checkliste

## Drei-Phasen-Protokoll

Jedes Audit folgt derselben Struktur.

**Phase 1 — Analyse.** Alle Dateien des Repositories lesen. Gesucht werden Bugs (Tippfehler, Abstürze, Laufzeitfehler, fehlende Imports), MCP-Verstöße (fehlende Resource-, Prompt- und Logging-Handler, unvollständige `initialize`-Capabilities, falsche `protocolVersion`), Sicherheitsprobleme (CORS, Eingabevalidierung, Root-User im Container, Informationslecks im Healthcheck) und Codequalität (toter Code, Typensicherheit, Fehlerbehandlung, Logging).

**Phase 2 — Kritische Fixes.** Handler für `resources/list`, `resources/read`, `prompts/list`, `prompts/get`, `notifications/initialized` und `ping` ergänzen — auch wenn die Listen leer sind. Die `initialize`-Capabilities um **alle** unterstützten Features erweitern (`resources`, `prompts`, `logging`). `protocolVersion` auf `2025-06-18` setzen. CORS über eine Umgebungsvariable konfigurierbar machen statt hart `*` zu setzen. Eingabevalidierung ergänzen: Content-Type-Prüfung und Body-Größenlimit. Den Healthcheck auf `{status: "ok"}` reduzieren, ohne Serverinformationen. Das Dockerfile auf einen Non-Root-User umstellen; bei fraglichem Lockfile `npm install` statt `npm ci` verwenden. README und CHANGELOG aktualisieren.

**Phase 3 — Verbesserungen und Infrastruktur.** Modularen Aufbau (Server, Handler, Tools, Utils, API), Linter und Test-Suite, strukturiertes Logging, konkrete Interfaces statt `any`/`unknown`, Docker-Härtung, CI mit Lint/Build/Test und Security-Scan, TTL-Cache für selten änderte Antworten, Dokumentation und Beispiel-Konfiguration. Für später: Pagination, OAuth2, Webhooks, Metriken und Auto-Discovery.

## Audit-Checkliste je Server

| Prüfung | Worauf zu achten ist |
|---|---|
| **Protokollversion** | Mindestens `2025-06-18`; `listChanged: true` wo vorgesehen. |
| **SDK** | Version im aktuell unterstützten Bereich (TypeScript bzw. Python); `Accept: application/json, text/event-stream` wird benötigt. |
| **Transport** | `McpServer.connect(transport)` darf nur **einmal** aufgerufen werden — Top-Level-Await oder Lazy-Init verwenden. |
| **Capabilities** | `initialize` nennt alle unterstützten Features: `resources`, `prompts`, `logging`. |
| **Handler** | `resources/list`, `resources/read`, `prompts/list`, `prompts/get`, Logging, `ping` und `notifications/initialized` vorhanden. |
| **Fehler** | Tool-Fehler mit `isError: true` zurückgeben; `safe()`-Wrapper, damit die echte Meldung erhalten bleibt. |
| **Sicherheit Auth** | Bearer-Token im Header, nicht im Body. |
| **Sicherheit Docker** | Non-Root-User, Multi-Stage-Build, `HEALTHCHECK`, `.dockerignore`, `readOnlyRootFilesystem` prüfen. |
| **CORS und Body** | CORS konfigurierbar, kein festes `*`; Content-Type-Prüfung und Body-Limit gesetzt. |
| **Healthcheck** | Nur `{status: "ok"}`, keine Version, kein Hostname und keine internen Pfade. |
| **CI/CD** | Lint-, Build-, Test- und Deploy-Stages sowie ein Security-Scan. |
| **Tool-Namen** | `snake_case`, Verb plus Substantiv, ohne Präfix. |

## Fallstriche

- Der Healthcheck kann 200 liefern, während der MCP-Endpunkt 500 zurückgibt — immer den echten MCP-Endpunkt testen.
- `npm ci` braucht ein vorhandenes `package-lock.json`; ist es gitignoriert, im Dockerfile `npm install` verwenden.
- Eine zu alte `protocolVersion` oder fehlende Capabilities führen dazu, dass Clients Features nicht anbieten, obwohl der Code sie hat.
- Ergebnisse externer Automatisierung immer gegen Dateigrößen und Inhalt verifizieren, bevor sie übernommen werden.

## Direkter MCP-Zugriff als Fallback

Wenn Tools „MCP server is not connected" melden, JSON-RPC direkt gegen die konfigurierte MCP-URL senden:

```python
import json, urllib.request as urlreq

BASE = "<konfigurierte MCP-URL>"
TOKEN = "<aus der vorhandenen Konfiguration>"

def mcp_call(method, params=None):
    body = json.dumps({"jsonrpc": "2.0", "id": 1, "method": method,
                       "params": params or {}}).encode()
    req = urlreq.Request(BASE, data=body, method="POST")
    req.add_header("Authorization", f"Bearer {TOKEN}")
    req.add_header("Content-Type", "application/json")
    req.add_header("Accept", "application/json, text/event-stream")
    raw = urlreq.urlopen(req, timeout=600).read()
    for line in raw.decode().split("\n"):
        if line.startswith("data: "):
            return json.loads(line[6:])
    return {"raw": raw.decode()[:200]}
```

Antworten können SSE-geframet sein (`data: …`); ohne diese Schleife bleibt die Antwort unverständlich. Keine feste lokale Adresse im Skill hinterlegen — URL und Token immer aus der Konfiguration beziehen.
