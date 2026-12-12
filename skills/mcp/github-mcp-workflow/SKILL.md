---
name: github-mcp-workflow
description: "Arbeitet mit GitHub über MCP: Konten und Rechte klären, Dateien und Commits schreiben, pushen und verifizieren."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [github, mcp, repository, commits, api]
---

# GitHub-MCP-Workflow

## Einsatz

Für jede GitHub-Aufgabe — Repositories, Issues, Pull Requests, Code-Suche, Commits, Releases, Branches, Tags, Reviews und Teams — werden die über MCP angebundenen GitHub-Tools verwendet. Die genaue Tool-Zusammensetzung variiert je nach Anbindung; Namen und Parameter deshalb zur Laufzeit über `tools/list` bzw. `tool_search` ermitteln, statt sie zu raten. Ein Tool-Call mit falschem Namen scheitert sonst mit „is not a known tool name".

## Konto und Rechte zuerst

Bevor irgendetwas gelesen oder geschrieben wird, die Identität des aktiven Kontos und dessen Rechte klären — etwa über `get_me` in der jeweiligen Tool-Familie. Verschiedene Familien können auf verschiedene Konten oder Organisationen zeigen; ein Write in der falschen Familie legt das Repository unter dem falschen Konto an. `search_repositories` findet eigene und private Repos zuverlässiger mit einer Einschränkung wie `user:<login> <name>`, nachdem das Konto bekannt ist.

## Lesen und Orientierung

- `search_repositories`, `list_repositories` und `get_repository` zur Orientierung.
- Issues: vor dem Anlegen `list_issue_types` (bei Organisationen) und `search_issues` gegen Duplikate; beim Schließen `state_reason` setzen.
- Pull Requests: vor `create_pull_request` ein vorhandenes PR-Template suchen und verwenden. Komplexe Reviews laufen als `pull_request_review_write` (create) → `add_comment_to_pending_review` → `pull_request_review_write` (submit_pending).
- `minimal_output` dort setzen, wo das Schema es erlaubt. Sortierung und Reihenfolge bei `search_`-Tools als eigene Parameter übergeben, nicht in den Query-String.

## Schreiben

- **Mehrere Dateien in einem Commit:** `push_files(owner, repo, branch, files=[{path, content}], message)`. Der Commit-Diff listet nur tatsächlich geänderte Dateien — eine kleinere Zahl als übergebene Dateien ist korrekt und belegt, dass nichts Ungewolltes mitgeschrieben wurde.
- **Leere Ordner:** Git kennt keine leeren Ordner. Ein Ordner entsteht nur durch eine Datei darin, üblicherweise `Ordner/.gitkeep`. Dabei `content: "\n"` verwenden; `content: ""` wird mit „missing required parameter: content" abgelehnt. Sobald echter Inhalt im Ordner liegt, das `.gitkeep` mit `delete_file` entfernen.
- **Bestehende Datei ändern:** vorher `get_file_contents(..., ref=<branch>)` aufrufen, die Blob-SHA aus der Antwort nehmen und sie als `sha` an `create_or_update_file` übergeben. Ohne aktuelle SHA schlägt das Update fehl.
- **Löschen:** `delete_file(owner, repo, path, message, branch)`; eine SHA ist je nach Schema optional. Umbenennen kostet einen Commit pro Datei — das vorher ankündigen, statt den Nutzer mit einer Commit-Flut zu überraschen.
- **Große Einzeldateien:** `get_file_contents` kann bei einer großen Datei nur „successfully downloaded text file (SHA: …)" ohne Inhalt liefern. Den Inhalt dann über die API abrufen und die SHA zum Verifizieren nutzen.

## Verifizieren nach dem Push

Ein erfolgreicher `push_files`-Call ist kein Beweis. In dieser Reihenfolge prüfen:

1. **Commit:** `get_commit(sha)` — die Dateiliste enthält nur geänderte Dateien; unveränderte fehlen zu Recht. Die zurückgegebene Commit-SHA ist die Referenz für alle weiteren Prüfungen.
2. **Inhalt über die Contents-API:** `https://api.github.com/repos/{owner}/{repo}/contents/{path}?ref=<branch>` liefert Base64 und `size`. Der Roh-Content-Host ist CDN-gecacht und liefert nach einem Push minutenlang den alten Stand; ein Vergleich darüber meldet fälschlich einen Unterschied. Auch die Contents-API kann unmittelbar nach dem Push kurz den alten Blob liefern — bei einem Mismatch einmal neu lesen, statt den Push zu wiederholen.
3. **Pfade mit Nicht-ASCII-Zeichen URL-kodieren**, etwa `Prüfung` → `Pr%C3%BCfung`. Unkodiert bricht `urllib` mit `UnicodeEncodeError` ab bzw. die Contents-API antwortet 404.

## Pitfalls

- Die MCP-Tool-Liste wird beim Session-Start als Snapshot gelesen. Neu freigeschaltete Tools fehlen bis zum Neustart in der Tool-Suche; übergangsweise direkt per JSON-RPC gegen die konfigurierte MCP-URL arbeiten (`tools/list`, `tools/call`) und den Token aus der bestehenden Verbindung nehmen, nie ausgeben. Antworten können SSE-geframet sein.
- Berechtigungen können sich zwischen Sitzungen ändern. Bevor ein fehlender Schreibweg konstatiert wird, die Tools erneut abfragen.
- Keine Tokens oder Secrets in Ausgaben. Real aufrufen, nie Ergebnisse erfinden.
