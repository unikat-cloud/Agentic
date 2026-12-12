---
name: mcp-server-effizient-nutzen
description: "Use when calling MCP tools: discovery, errors, batching."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [mcp, efficiency, discovery, debugging, batching]
    related_skills: [mcp-shortcuts, native-mcp, ${OWNER}-gitlab-mcp]
---

# MCP-Server effizient und schnell nutzen

Wie man aus einer großen Zahl registrierter MCP-Tools in wenigen Sekunden das richtige findet und aufruft, ohne zu raten.
Ergänzt `native-mcp` (Client-Konfiguration) und `mcp-shortcuts` (Kurzbefehle pro Plattform).

## When to Use

Laden, wenn MCP-Tools gefunden, aufgerufen oder debuggt werden sollen — besonders bei
Gateway-Setups mit vielen registrierten Servern — sowie beim Anlegen neuer Server oder beim
Einbinden öffentlicher Dokumentationsserver. Nicht nötig für reine Client-Konfiguration
(`native-mcp`) oder Plattform-Kurzbefehle (`mcp-shortcuts`).

## 0. Die drei Grundregeln

1. **Tool-Liste scannen, nicht raten.** Wenn der Nutzer eine Plattform nennt, ist der Server
   fast immer schon eingebunden. Erst `tool_search`, dann aufrufen.
2. **Nie curl gegen einen Endpoint, solange ein MCP-Tool existiert.** Der Umweg kostet
   mehrere Aufrufe statt einem.
3. **Argumente aus dem Schema, nicht aus dem Gedächtnis.** Tool-Namen und Pflichtfelder
   ändern sich mit jedem Server-Rebuild.

### Tool-Namen folgen dem Schema `mcp__<server>__<tool>`

Bevor du einen Namen errätst: MCP-Tools heißen **nicht** wie der Server-Toolname. Aus
Server `server-a`, Tool `tool-name` wird `mcp__server-a__tool-name`. Aus Server
`server-b`, Tool `tool-name` wird `mcp__server-b__tool-name`.

**Fallstrick, der echte Zeit kostet:** nach `tool-name` oder `<server>-tool-name` zu
suchen findet nichts — der Name ist schlicht anders. `'X is not a known tool name'` ist
ein **Namens**fehler, kein Verbindungs-, Auth- oder Vererbungsproblem. Nicht die Toolset-
Vererbung untersuchen, bevor `tool_search` mit dem Plattform-Wort probiert wurde.

Bei gemischter Groß-/Kleinschreibung im Server-Präfix (`server-a` klein, `Server-B` groß)
`search_files` in den Logs nutzen:

```
search_files(pattern="mcp__[A-Za-z_-]+__[A-Za-z_-]+", path="${HOME}/logs/agent.log", output_mode="content")
```

### `tool_search` — der Primärweg

Deferred Tools sind **nicht** in der Tool-Liste. Sie werden über `tool_search` gefunden:

```
tool_search(queries=["<service> <aktion> <objekt>"])
```

**Regel:** ein Keyword-Triplett pro Query, nie eine Frage.

⚠️ **Ein Treffer in `tool_search` beweist nicht, dass das Tool existiert oder heißt wie gedacht.**
`tool_search` matcht Volltext über Namen *und* Beschreibungen. Der zurückgegebene Name ist die
Wahrheit; der geratene Name existiert daneben nicht. Deshalb: **nie** aus dem Suchtreffer
auf einen Namen schließen und ihn dann per `tool_call` ansprechen, ohne ihn aus
`tools/list` bestätigt zu haben.

| ❌ Schlecht | ✅ Gut |
|---|---|
| "wie liste ich projekte" | `["<service> list projects"]` |
| "kannst du in dateien suchen" | `["<service> search files"]` |
| "deployen" | `["<service> deploy application"]` |

Mehrere unabhängige Suchen **in einem Call** bündeln:

```
tool_search(queries=["<service-a> <aktion>", "<service-b> <aktion>"])
```

Danach `tool_describe([...])` für die Schemas, dann `tool_call([...])`.

### `tools/list` selbst abfragen (wenn du den exakten Namen brauchst)

Nützlich vor allem, um zu sehen, wie ein Plattform-Präfix **wirklich** heißt
(`server-a` vs. `Server_B` vs. `server-b`). Genau daran scheitert `Tool 'X' not found`
am häufigsten — der nackte Tool-Name ohne Präfix existiert nie.

```python
import json
# Antwort im SSE-Format: event: message / data: {...}
raw = ...  # z. B. aus einem MCP-Client-Session-Trace
d = json.loads(raw.split("data: ", 1)[1])
tools = {t["name"]: t for t in d["result"]["tools"]}
```

Das liefert den **aktuellen Tool-Katalog inklusive `inputSchema`** mit allen Pflichtfeldern.
Schneller und verlässlicher als jedes Raten.

**⏱️ Latenz ernst nehmen:** ein vollständiger `tools/list`-Aufruf kann bei vielen registrierten
Servern deutlich länger dauern als ein einzelner Tool-Call — das Gateway serialisiert alle
Tool-Schemas. Der Client bricht bei zu kurzem `connect_timeout` ab, registriert dann **keine**
Tools, und `tool_search` findet danach kommentarlos nichts mehr. Wenn plötzlich alle Tools einer
Plattform fehlen, ist das der erste Verdacht: `hermes mcp list` zeigt den Server,
`hermes mcp test <server>` braucht lange, `tool_search` liefert eine unerwartet kleine Zahl
verfügbarer Tools. Fix: `connect_timeout` pro Server ausreichend hochsetzen (siehe
`self-hosted-hermes`).

Setz beim Direktaufruf `timeout` im Request entsprechend hoch, sonst schlägt dein
eigener Probe-Call fehl und du suchst den Fehler beim Server.

## 2. Tool-Bestand nie aus einer Tabelle zitieren

Es gibt keine stabile Liste von Tool-Namen oder -Anzahlen — beides ändert sich mit jedem
Server-Rebuild. Immer `tools/list` live abfragen und zählen, was wirklich da ist.

### Schema zuerst lesen

```
tool_describe(["mcp__<server>__<tool>"])
→ required: ["<feld>"]
```

Ein fehlendes Pflichtfeld liefert eine **klare Fehlermeldung**, keine stille Fehlfunktion:

```
"Validation error: <feld> is missing"
```

Das ist billig — aber jeder Fehlversuch kostet einen Roundtrip. Schema vorher lesen spart ihn.

### Typische Argument-Fallen

| Falle | Umgang |
|---|---|
| Pflichtfeld fehlt | Schema lesen, Feld ergänzen |
| `project` statt `project_id` | Exakten Feldnamen aus `inputSchema` nehmen |
| `filter` als Objekt statt String | Typ aus dem Schema prüfen |
| Pfade mit führendem `/` oder `..` | Relative Pfade gemäß Tool-Doku nutzen |
| Such-Parameter ohne `scope` | Beide Pflichtfelder aus dem Schema ergänzen |

Wenn ein Tool `Tool 'X' not found` meldet: nicht den Namen raten, sondern
`tools/list` filtern und den nächsten Verwandten nehmen. Beim Auffinden eines solchen
Fehlers den betroffenen Skill sofort korrigieren — sonst wiederholt die nächste
Session denselben Fehlversuch.

## 4. Fehler lesen

Das Gateway antwortet oft mit HTTP 200, auch bei Fehlern. Der Fehler steht im Body:

```json
{"result":{"content":[{"text":"Validation error: <feld> is missing","type":"text"}],
 "isError":true}}
```

**Regel:** `isError` prüfen, nicht den HTTP-Status. Ein 200 heißt nichts.

| Meldung | Bedeutung | Fix |
|---|---|---|
| `Validation error: X is missing` | Pflichtfeld fehlt | Schema lesen, Feld ergänzen |
| `User not allowed to call this tool` | Key-Scope reicht nicht | Key mit passendem Scope nötig |
| `insufficient_granular_scope` | Suche zu unspezifisch | Anderes Tool oder engerer Scope |
| `Tool 'X' not found` | Name falsch oder Server neu gebaut | `tools/list` prüfen |
| `Tool 'tool-name' not found`, obwohl der Server existiert | Das Plattform-Präfix ist **Teil des Tool-Namens**, nicht ein Namensraum, den das Gateway ergänzt | Vollen Namen aus `tools/list` nehmen, nie den nackten Tool-Namen senden |
| `401 Unauthorized` (HTTP) | Header fehlt | Auth-Header gemäß Server-Doku setzen |
| `rejected the last N calls … Paused for ~Ns` | Circuit-Breaker nach wiederholten Fehlern | Aufhören zu wiederholen; Argumente/Ziel korrigieren oder Pause abwarten |
| `Error: timeout` (wiederholt, gleiches Ziel) | Shell hinter dem Ziel blockiert oder Kanal nur vorübergehend weg | Mit einem billigen Probe-Call (`echo OK`) trennen: bei Erfolg den Lesebefehl einmal wiederholen, bei Scheitern des Probes anderen Kanal nutzen — nie den schweren Befehl dreimal wiederholen |

### Das Gateway sperrt nach wiederholten Fehlversuchen

Mehrere abgelehnte Aufrufe in Folge lösen eine Pause aus:

```
MCP server '<server-name>' rejected the last N calls (it is reachable; see the error text
those calls returned). Paused for ~Ns. Do NOT repeat the same call
```

**Regel:** Nach dem **ersten** Fehler nicht die Argumentform variieren, sondern das
Schema lesen — `tool_describe([...])`. Rateversuche kosten Sperre und verbrennen den
Kontext. Wer die Fehlermeldung schon hat („This field is required“), weiß, welches Feld
fehlt — aber nicht, **wo** es liegen muss; das steht nur im Schema.

### SSE-Parsing ist Pflicht

Gateway-Antworten kommen im SSE-Format (`event: message\ndata: {...}`), nicht als reines JSON:

```python
def parse_sse(raw):
    for line in raw.strip().split("\n"):
        if line.startswith("data: "):
            return json.loads(line[6:])
    return json.loads(raw)
```

Ohne das schlägt `json.loads()` mit `Expecting value: line 1 column 1` fehl — der häufigste
selbstgebaute Fehler bei Direktaufrufen.

### Der Wrapper muss den Namen unverändert durchreichen

Ein selbstgebauter JSON-RPC-Wrapper (z. B. `mcp_call.py tool <name>`) reicht den
Namen 1:1 an `tools/call`. Er **präfixt nichts**. Wer `tool-name` übergibt, bekommt
`Error: Tool 'tool-name' not found` — nicht weil das Präfix fehlt, sondern weil das Tool
**umbenannt oder entfernt** wurde. Die Fehlermeldung verschluckt das Präfix, was in die
falsche Richtung diagnostiziert.

**Regel:** bei `Tool 'X' not found` **nie** am Wrapper schrauben. `tools/list` aufrufen,
die vorhandenen Namen prüfen und den echten Namen einsetzen — die tatsächliche Tool-Menge
ändert sich mit jedem Server-Rebuild.

## 5. Batching und Parallelität

**Unabhängige Aufrufe bündeln.** `tool_call` nimmt ein Array:

```
tool_call(calls=[
  {"name": "mcp__<server>__<tool>", "arguments": {}},
  {"name": "mcp__server-a__tool-name", "arguments": {}},
  {"name": "mcp__server-b__tool-name", "arguments": {}},
])
```

Mehrere Reads parallel statt sequenziell spart Zeit.

**Grenzen:** `execute_code` hat eine feste Obergrenze an Tool-Calls pro Aufruf. Bei mehr:
Ergebnisse in eine Datei schreiben und in Wellen arbeiten.

**Sequenziell nur bei Abhängigkeit:** lesen → Argument für den nächsten Call ableiten.

## 6. Zwei-Ebenen-Auth verstehen

| Ebene | Was | Wo |
|---|---|---|
| 1 | Client → Gateway | Gateway-Key in der Client-Konfiguration |
| 2 | Gateway → Backend (server-a, server-b …) | Container-Env des jeweiligen Servers |

Ein `401` vom Backend heißt **nicht**, dass der Gateway-Token falsch ist. Meist fehlt in der
Container-Env die Backend-Credential.

Ein `403`/`User not allowed to call this tool` heißt dagegen: der Gateway-Key hat den
falschen Scope.

## 6a. Server am Gateway anlegen und öffentliche Docs einbinden

Neue MCP-Server gehören in die **Management-API des Gateways**, nicht in eine
YAML-Datei oder Env-Variable: bei DB-gestützter Konfiguration ist die Datenbank die Quelle der
Wahrheit und ein in der Orchestrierung gelisteter Config-Volume kann tot sein. Vor dem Anlegen
immer Back-up der Serverliste, Trockenlauf auf Namenskollisionen, danach pro Server verifizieren.

**Verifikation mit dem Produktiv-Key, nicht nur mit dem Master-Key:** der Master-Key ist
unscoped und sieht alle registrierten Server; ein LLM-Key mit expliziter Server-Whitelist
sieht nur die dort gelisteten IDs. Neu registrierte Server sind für ihn unsichtbar, bis sie
in die Whitelist aufgenommen sind. Master-Zahlen belegen die Registrierung, nicht die
Nutzbarkeit.

**Nur der Tool-Katalog des Upstreams geändert (gleiche URL/Auth)?** Vor jedem Re-Register
zuerst Allowlist, Key-Permissions und Tool-Listen-Cache prüfen — meist holt das Gateway die
neue Liste selbst.

**Vor jedem Schreibzugriff den Ist-Zustand erneut lesen.** Ein älterer GET ist keine
gültige Baseline mehr, wenn der Nutzer in der Admin-UI dazwischen etwas geändert hat.
Weicht der aktuelle Zustand von der freigegebenen Planannahme ab: Plan minimal anpassen
und erneut freigeben, statt das alte Payload unverändert anzuwenden.

Öffentliche, auth-freie Dokumentationsserver (Microsoft Learn, AWS Knowledge, Cloudflare,
OpenAI, Claude Code) sind die günstigste Erweiterung des Tool-Katalogs. Kandidaten,
Erreichbarkeitsprobe und Anbieter-Fallen: `references/public-docs-mcp-catalog.md`.
Tool-Namen und -Zahlen nie aus einer Tabelle übernehmen — immer `tools/list` live prüfen.

## 7. Wann NICHT über MCP

MCP ist der Default, aber nicht immer der beste Weg:

- **Große Dateien (>50 KB)**: Read-Tools haben `limit`/`offset`; für ganze Bäume ist ein
  `git clone` oder `curl` schneller.
- **Massenoperationen (100+ Dateien)**: ein einziger `git`-Befehl schlägt 100 Tool-Calls.
- **Wenn das Tool fehlt**: Web-UI oder PAT nutzen.
- **Antwort zu groß / `truncated_by: size`**: MCP-Read-Tools kappen die Antwort und sagen dann
  explizit, dass **nicht paginiert werden kann** („no way to page past this point“). Der Rest
  ist weg — nicht mit `offset` nachladen wollen. Stattdessen: Query enger fassen (konkrete IDs,
  `search`, kleineres Zeitfenster) oder die Backend-API direkt ansprechen, wo `limit`/`offset`
  wirklich greifen.
- **Server-Shell-Zugriff**: ein Shell-Tool ist ein Tool, kein Ersatz für `terminal` auf dem
  eigenen Host — aber der **einzige** Weg auf fremde Hosts, wenn SSH-Keys fehlen (siehe
  Abschnitt 7a). Root-Shells und die UBU-sudo-Regel: `references/xpipe-elevated-shells.md`.

## 7a. Bevor du einen Blocker meldest: alle Zugangswege durchgehen

Ein "das kann ich nicht, das musst du machen" ist teuer, wenn ein anderer Kanal es doch kann.
Vor jeder Zuarbeit-Anfrage diese Liste abarbeiten — in dieser Reihenfolge:

| Kanal | Was er kann |
|---|---|
| MCP-Tools der Plattform | Ressourcen, Metriken, Konfiguration lesen/ändern |
| `xpipe-run_command` | **Shell auf jedem in XPipe hinterlegten Host** — VMs, Hypervisor, Router |
| `docker run --rm --privileged -v /:/host alpine …` | Root-Rechte auf dem lokalen Host |
| `terminal` | nur der eigene Hermes-Container |

Konkret: fehlender SSH-Key auf `root@${HOST_IP}` heißt **nicht** "kein Zugang". XPipe hat die
Hosts oft als normaler User mit `docker`-Gruppe hinterlegt — das reicht für alles außer
`sudo`, und `sudo` lässt sich über einen privilegierten Docker-Container umgehen.
`xpipe-list_systems(filter="*")` beantwortet die Frage in einem Call.

**Auch prüfen, ob die Änderung schon gemacht wurde.** Bevor du eine Dimensionierung
vorschlägst (vCPU, RAM, Limits), den Ist-Zustand lesen: `qm config <vmid>` auf dem Hypervisor,
`docker inspect` für Container-Limits. Der Nutzer ändert oft schneller als der Plan schreibt,
und ein Plan gegen veraltete Zahlen ist wertlos.

## 8. Checkliste vor dem ersten Call

1. Plattform → Präfix klar? (`server-a` klein, `Server-B` groß)
2. Tool existiert? `tool_search` oder `tools/list`
3. Pflichtfelder bekannt? `tool_describe`
4. Mehrere unabhängige Calls? → in einen `tool_call` bündeln
5. `isError` im Ergebnis geprüft?

## 8a. Secrets aus `browser_vault` in Code übernehmen

`browser_vault fill` schreibt nur in Formularfelder der aktuellen Seite, `enter_code` liefert
TOTP. Wenn ein Skript das Secret braucht: nie im Chat erfragen, nie aus Tool-Output drucken.
Origin-abhängig füllen, Wert über einen lokalen Relay auf `127.0.0.1` an den Agenten geben,
danach Relay stoppen und Datei löschen. Details inklusive Relay-Snippet und Fallstricke:
`references/browser-vault-secret-relay.md`.

## Verwandte Skills

- `mcp-shortcuts` — Kurzbefehle und Plattform-Übersicht
- `native-mcp` — Client-Konfiguration, Transports, Troubleshooting
- `${OWNER}-gitlab-mcp` — GitLab-spezifische Fallen
