---
name: n8n-mcp-workflow-ops
description: "Erstellt, ändert, publiziert und diagnostiziert n8n-Workflows über MCP und prüft Upgrade-Fähigkeit."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [n8n, mcp, automatisierung, workflows, upgrade]
---

# n8n-Workflow-Betrieb über MCP

## Einsatz

Für n8n-Aufgaben über MCP: Workflows anlegen, auflisten, ausführen, testen, archivieren, Executions auswerten, Credentials und Data Tables verwalten sowie Upgrade-Fähigkeit prüfen. Tool-Namen nicht raten — die exakte Bezeichnung über `tool_search` bzw. `tools/list` ermitteln; `tool_call` bricht bei unbekanntem Namen ab. Jeder Eintrag in `calls` benötigt ein `name`-Feld als Geschwister von `arguments`; ein `name` innerhalb von `arguments` lässt den JSON-Parser abbrechen.

## Workflow-Bau: Reihenfolge

1. SDK-Referenz abrufen, bevor Workflow-Code geschrieben wird — Syntax raten erzeugt invalide Workflows.
2. Best-Practices pro Technik lesen.
3. Nodes für die gebrauchten Dienste suchen.
4. Für **alle** geplanten Nodes die exakten Typ-Parameter inklusive Diskriminatoren abrufen.
5. Reale Werte für dynamische Optionen (`@searchListMethod`, `@loadOptionsMethod`) erkunden.
6. Node-Konfiguration einzeln validieren.
7. Gesamten Workflow validieren, bis keine Fehler mehr kommen.
8. Erst dann anlegen, mit einer kurzen Beschreibung (maximal 255 Zeichen).

## Edit-Regeln

Der Schema-Validator ist strikt und nennt das betroffene Feld; Fehler treten vor der Ausführung auf, und der Batch ist atomar — es wird nichts halb geschrieben.

- `jsCode` ist **kein** Feld der Update-Operation. Code-Node-Inhalt immer als `parameters: {jsCode: "…"}` mit `replace: true` setzen; `replace: true` ist nötig, sonst wird nur gemerged und alte Keys bleiben stehen.
- `updateNodeParameters` nimmt ausschließlich `parameters` entgegen. Direkt auf der Operation angegebene Node-Felder werden mit „Additional properties are not allowed" abgewiesen.
- `setWorkflowMetadata` verwendet `description` und `name`, nicht `nodeName`; `description` maximal 255, `name` maximal 128 Zeichen. Längere Texte in eine Notiz auslagern.
- `setNodeCredential` braucht `credentialKey` (aus der Node-Typ-Definition, z. B. `sshPrivateKey`) **plus** `credentialId` und `credentialName`.
- **Sticky Notes sind Nodes.** Nach einem Umbau müssen sie separat mit `updateNodeParameters` mitgezogen werden, sonst beschreibt die Notiz einen Ablauf, den es nicht mehr gibt.
- Nicht `removeNode` und `addNode` für denselben Node kombinieren — das trennt Sub-Nodes.

## Publizieren ist Pflicht

`update_workflow` schreibt nur den **Draft**. `activeVersionId` bleibt auf der alten Version, und ein Schedule-Trigger führt weiter den alten Graphen aus. Nach jedem sachlichen Edit:

1. `publish_workflow(workflowId)` aufrufen.
2. `get_workflow_details` erneut abrufen und prüfen, dass `versionId == activeVersionId`.

Ein nie publizierter Workflow antwortet bei `execute_workflow` mit „has no published (active) version to execute" — das ist die API-Bestätigung des Publish-Zwangs, kein Laufzeitfehler. Ein noch nicht publizierter Workflow darf auch nicht als Fehler-Workflow verlinkt werden.

Vor dem Edit `get_workflow_details` lesen (Nodes, Credential-IDs, `versionId` gegen `activeVersionId`) und `list_credentials` abfragen, weil eine Node auf eine gelöschte Credential-ID zeigen kann. Gleiche Credentials desselben Typs und Namens wiederverwenden.

## Execution-Diagnose

- `search_workflow_executions(workflowId=…)`: Ein Lauf, der nach wenigen Millisekunden mit `error` endet, scheitert **vor** dem ersten echten Node — meist Konfiguration oder Credential, nicht Laufzeitlogik.
- `get_workflow_execution(..., includeData=true)`: `redaction.reason: "credential_inaccessible"` bedeutet, die referenzierte Credential-ID existiert nicht mehr. Dann nicht das Skript debuggen, sondern `list_credentials` plus `setNodeCredential`.
- Für einen echten Lauf `execute_workflow` im Produktionsmodus mit dem Namen des Trigger-Nodes verwenden. Ein grüner Status allein ist keine Abnahme: Bei SSH- und Code-Nodes den Exit-Code **und** die Ausgabe im Ergebnis lesen. Ein SSH-Node meldet `status: success`, auch wenn das Kommando fehlschläuft; der Fehler steht nur im Item (`code: 1`). Im Skript selbst prüfen und den Grund ausgeben, downstream bei `code != 0` werfen, und bei Webhooks erst danach antworten — sonst erhält der Aufrufer trotz Fehler HTTP 200.
- Freitext aus Webhook- oder Node-Daten nie direkt in ein Shell-Kommando interpolieren: Anführungszeichen, Zeilenumbrüche und Metazeichen zerlegen es. Stattdessen im Code-Node Base64-kodieren und erst im Zielskript dekodieren. Der Code-Node hat keinen Netzwerkzugriff; für HTTP und SSH die eigenen Nodes nehmen.
- Workflows mit abgeschaltetem `availableInMCP`-Schalter fehlen in der Liste bzw. antworten mit „Workflow is not available in MCP". Vorab danach filtern. Ein leeres MCP-Ergebnis ist generell kein Beweis für Abwesenheit.

## Upgrade-Sicherung

Zielversion und Ist-Zustand nie aus einer Quelle ableiten:

- Produktionsreife über `dist-tags` (`latest`/`stable`/`beta`/`next`) und das `prerelease`-Flag der GitHub-Releases klären. Ein vorhandener nackter Docker-Tag `X.Y.Z` beweist **nicht**, dass es ein Stable-Release ist — Vorabversionen sehen genauso aus. Ein automatischer Image-Updater, der nur SemVer vergleicht, würde sonst ungefragt in eine Vorabversion springen; nach einem Major-Sprung auf „nur Patches" stellen und prüfen, ob Minor-Updates überhaupt noch automatisch kommen.
- Vor einem Major-Upgrade einen Datenbank-Dump **und** eine Volume-Sicherung extern ablegen, danach den Migrationsbericht der Oberfläche auf null Fehler prüfen. Major-Upgrades sind einweg; vorher den Rollback-Weg benennen.
- Node-Inventar über alle Workflows (Node-Typ und `typeVersion`) gegen die Breaking-Change-Liste der Zielversion abgleichen und als Tabelle berichten; außerdem Expressions-Helfer und Umgebungsvariablen auf entfallene Namen prüfen.
- Datenbank-Major-Version gegen die Support-Matrix der Zielversion prüfen und die tatsächliche Mount-Konfiguration mit dem `PGDATA`-Zielimage abgleichen, bevor ein Image-Tag gewechselt wird.
- Bestandszahlen für Berichte nie aus der MCP-Liste ableiten — sie ist gefiltert. Gegen die Datenbank zählen und dabei aktiv und archiviert getrennt ausweisen.
