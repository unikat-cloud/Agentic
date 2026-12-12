---
name: litellm-spend-audit
description: "Untersucht Verbrauch, Kosten, Tokenverbrauch, Budgets und Cache-Wirkung eines LLM-Gateways und erstellt einen quellenbasierten Read-only-Bericht."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [litellm, spend, kosten, tokenverbrauch, cache, audit]
---

# Spend-Audit für ein LLM-Gateway

## Einsatz

Dieser Skill wird geladen, wenn Verbrauch, Kosten, Tokenverbrauch, Budgets, eingesetzte Modelle oder Optimierungspotenzial eines LLM-Gateways untersucht und als Bericht aufbereitet werden sollen — etwa bei Fragen wie „was kostet uns das?", „wo sparen wir Token?" oder „Spend prüfen". Er ist bewusst read-only: Es werden Empfehlungen gegeben, aber ohne Freigabe nichts verändert.

Die Basis-URL und der privilegierte Admin-Key werden aus der vorhandenen Konfiguration bezogen, nicht in den Skill geschrieben. Der Key darf weder ausgegeben noch in Berichten, Dateien oder Commits landen; er wird nur in einer Variablen gehalten und für die Requests verwendet.

## Ablauf

1. **Erreichbarkeit klären.** Zuerst Liveness- und Readiness-Endpunkte abfragen und prüfen, ob die Datenbank angebunden ist. Ohne Datenbank sind Budgets und belastbare Verlaufsdaten nicht verfügbar.
2. **Inventar aufnehmen.** Key- und User-Objekte, Modellinformationen, verfügbare Modelle und Tags abfragen. Für Auswertungen die Spend-Key-Endpunkte mit vollständigen Objekten verwenden, nicht die reine Key-Liste — letztere enthält nur Strings und zu wenige Einträge.
3. **Logs paginiert ziehen.** Die paginierte Spend-Log-Variante mit `page`/`page_size` und `start_date`/`end_date` verwenden und solange weiterseiten, bis eine Seite kürzer als die gewählte Seitengröße ist. Rohzeilen zuerst in einer Datei sichern, bevor aggregiert wird. Der Legacy-Endpunkt ist serverseitig auf eine feste Zeilenzahl gekappt und liefert dadurch ein zeitlich unvollständiges Fenster — genau daraus entsteht der Schein, als gäbe es keinen Cache.
4. **Cache-Wirkung messen.** Die Summe aus `metadata.usage_object.prompt_tokens_details.cached_tokens` (alternativ `additional_usage_values`) über alle Zeilen bilden und Zeilen mit `cached_tokens > 0` zählen. Der Cache-Anteil ist `cached_tokens / prompt_tokens`. Das Feld `cache_hit` ist auf dem Proxy-Pfad oft `None` oder `False`, auch wenn tatsächlich gecacht wird — es darf nie als Grundlage dienen.
5. **Kostenmodell verifizieren.** Preis je Token, Off-Peak-Tarife und `cache_read_input_token_cost` aus den Modellinformationen lesen und die Quelle der Preisliste samt Revision prüfen. Modelle ohne hinterlegten Preis markieren: sie werden still mit 0 $ gebucht und lassen den Spend zu niedrig erscheinen. Teilweise Preis-Overrides fallen nicht auf Default-Tarife zurück — vollständige Ratecards je Deployment angeben.
6. **Konfigurationsort bestimmen.** Wenn `general_settings.store_model_in_db=true` gesetzt ist, liegt die Konfiguration in der Datenbank und nicht in der YAML im Repository. Ein in der Deployment-Oberfläche sichtbarer Config-Volume-Eintrag kann tot sein; live gegenprüfen, bevor etwas empfohlen wird. Bevor ein Config-Key empfohlen wird, ihn gegen die aktuelle offizielle Doku prüfen — veraltete Namen wie `cache_ttl` oder `response_cache` existieren dort nicht; korrekt sind `litellm_settings.cache`, `cache_params.ttl` und `cache_params.type`.
7. **Aggregate nachrechnen.** Summe der Tageswerte gegen den Gesamt-Spend prüfen, den Cache-Anteil aus den Rohzeilen neu berechnen. Weicht ein Wert von der KPI der Endpunkte ab, wird im Bericht der nachgerechnete Wert verwendet.
8. **Baseline sichern.** Wenn Optimierung gefragt ist, vor der Änderung eine wiederholbare Momentaufnahme ziehen (`before`), nach der Änderung erneut (`after`) und die Kennzahlen vergleichen. Ohne Baseline ist „wir haben gespart" nicht belegbar.
9. **Bericht erstellen.** Read-only, mit Quellenangabe je Zahl (Endpunkt plus Zeitfenster). Schätzungen, Off-Peak- und Batch-Rabatte sowie Modelle ohne Gateway-Preis als *unverifiziert* kennzeichnen. Empfehlungen als priorisierte Pakete: A = sofort und risikoarm, B = mit Qualitätsprüfung, C = strukturell. Vor jeder Änderung die komplette Liste zur Freigabe vorlegen.

## Fallstriche

- `cache_hit` ist kein Beleg für Cache-Aktivität; nur `cached_tokens` zählt. Prompt-Caching hat Mindestlängen und wird darunter still übersprungen.
- `reasoning_tokens` und Cache-Werte stehen in den paginierten Logs nicht als Top-Level-Felder, sondern unter `metadata` — beide Pfade proben. Fehlt der Pfad, wird der größte Kostentreiber als 0 gemessen.
- Budgets brauchen eine Datenbank; ohne Datenbank greift ein globales `max_budget` fail-open. `max_budget` ohne `budget_duration` ist kein wirksames Limit.
- Off-Peak-Pricing kann im Modellinfo hinterlegt, aber ohne Routing nicht aktiv genutzt sein — „hinterlegt" und „ausgeschöpft" getrennt berichten.
- Zahlen aus Hilfsagenten sind Self-Reports. Jede Zahl vor der Veröffentlichung aus den Rohdaten nachrechnen.
- Ein „after"-Snapshot direkt nach der Änderung zeigt meist noch die alten Kosten, weil das Standardfenster überwiegend Calls von vor der Änderung enthält. Das ist ein Messfensterproblem, kein Beleg für ausbleibende Wirkung. Erst vergleichen, wenn neuer Traffic ein kurzes Fenster füllt, und einen nicht eindeutigen Vergleich ausdrücklich so bezeichnen.

## Ergebnis

Ein deutschsprachiger, quellenbasierter Read-only-Bericht mit nachgerechneten Kennzahlen, klar markierten Unverifiziert-Hinweisen und priorisierten, freigabepflichtigen Empfehlungen.
