---
name: wazuh-operations
description: "Generische Betriebsmethodik für Wazuh: Registrierung, Transport und Portziel in einer festen Reihenfolge prüfen, LAN und WAN getrennt messen, API-Routen verifizieren, Flotten sauber ausrollen, Skripte laut scheitern lassen und Alarme aus Findings belegen."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [wazuh, siem, operations, enrollment, fleet, alert-triage, api]
---

# Wazuh-Betrieb: Reihenfolge, Beleg, Datenquelle

Gegenstand ist der Betrieb einer Wazuh-Installation: Anbindung von Agenten, Enrollment, Transport, Erreichbarkeit, API-Arbeit, Flotten-Rollout, Alarm-Triage und Ausbau der Erkennung. Die Anleitung ist produktbezogen, aber umgebungsunabhängig: sie nennt keine Installation, keine Hostnamen, keine Dienste, keine Volumes, keine Adressbereiche, keine konkreten Ports, keine Begebenheiten mit Datum und keine Kennungen. Produktkonstanten werden als Semantik beschrieben und gegenüber der laufenden Version verifiziert.

## Entscheidungsbaum: Registrierung → Transport → Portziel → Agent

Meldet ein Agent sich nicht im Portal, ist er fast nie die Ursache. In dieser Reihenfolge messen; jeder Schritt schließt eine andere Ursache aus. Erst wenn alle vorherigen Stufen belegt sind, den Agenten selbst ansehen.

**Registrierungsversuch angekommen?** Im Protokoll der zentralen Komponente nach Registrierungsereignissen suchen. Kommt nach dem Start keine weitere Zeile, ist kein Paket angekommen — die Strecke fehlt, nicht der Agent. „Kein Versuch im Log“ und „Versuch mit Fehler“ sind zwei grundverschiedene Befunde und entscheiden alles Weitere.

**Ist der Agent tatsächlich registriert?** Die Registrierungsliste und den Status über die API lesen, mit letztem Lebenszeichen. Die zentrale Komponente selbst ist kein Client. Formatierungs- und Filterparameter der API können abgelehnt werden; ein solcher Fehler ist kein Registrierungsbefund.

**Welcher Transportzustand besteht?** Die Verbindungsinformation je Kanal auslesen. Kurzlebige Anfragen hinterlassen andere Zustände als dauerhafte Sitzungen: eine alte, sitzungsorientierte Strecke bleibt als dauerhafte Verbindung sichtbar, während eine neuere, request-orientierte Strecke überwiegend im Wartezustand auf den nächsten Request erscheint. Aus „keine dauerhafte Verbindung“ zu schließen, die Agenten seien weg, ist falsch. Umgekehrt belegt eine dauerhafte Verbindung auf dem Legacy-Kanal, dass noch ein Alt-Agent mitspielt.

**Wohin zeigt das Portziel?** Der häufigste Netzfehler ist kein fehlender Port, sondern ein falsches Ziel: die Weiterleitungsregel existiert, nennt die richtigen Ports und zeigt auf ein anderes System. Dann landen Pakete im Nichts, und im Log steht nichts — genau das Bild aus Schritt eins. Ziel und Ports jeder Regel lesen, das Ziel anschließend vom Weiterleitungssystem aus direkt beweisen. Das bloße Vorhandensein eines Alias mit passendem Namen ist kein Beleg; entscheidend ist, welcher Alias in der Regel steht und wohin er aufgelöst wird. Für Clients über einen Tunnel muss die Regelt auch die Tunnelschnittstelle umfassen, sonst greift sie für diesen Pfad nicht. Die Wirkung wird am tatsächlichen Regelsatz belegt, nicht mit einem Test von einem Host, dessen Weg gar nicht durch die Regel läuft.

**Erst jetzt den Agenten selbst prüfen:** Dienststatus, Agentenprotokoll und die im Agenten konfigurierte Adresse der Zentrale. Ein Agent, dessen Pakete nie ankommen, protokolliert nur Wiederholungen — das ist kein Agentenfehler.

Dem Nutzer das Ergebnis als kleine Tabelle geben: Regel, Ziel Soll, Ziel Ist, Ports, Protokoll. Er ändert die Freigabe selbst.

## LAN und WAN getrennt messen

Zwei Messwelten dürfen nicht vermischt werden:

- Vom **LAN** aus gegen die Zentrale testen: ist dort alles offen, ist der Dienst gesund und der Netzweg das Problem.
- Von **außen** gegen denselben Dienst testen: mehrere externe Prüfpunkte, als TCP-Test, nicht als HTTP-Test auf einem TCP-Port. Ein einzelner Prüfpunkt kann irren.
- Ein Test gegen die eigene außen sichtbare Adresse ist ohne Haarnadel-Weiterleitung ungültig — er kann für einwandfrei erreichbare Dienste „zu“ melden.
- Zwischen „keine Antwort“ (gefiltert) und „abgelehnt“ (System antwortet, Port zu) unterscheiden. Beides sind verschiedene Befunde.

**Die Annahme, die hier schiefgeht:** „Alle Agenten stehen im LAN“ rechtfertigt eine Bindung an eine interne Adresse — bis ein Client über WAN oder Tunnel hereinkommt. Vor dem Binden klären, wo die Clients stehen, nicht nur wo der Server steht. Hilft der Vergleich mit einem anderen Dienst desselben Hosts, der für denselben Client über einen eigenen WAN-Weg erreichbar ist, ist das der Beleg für die Fehlannahme.

## Registrierung und Transport: Aussagen nur mit Quelle

Ohne einen der Authentifizierungsmechanismen nimmt die Registrierung **jeden** Agenten an, der den Port erreicht. Die Optionen und ihre Grenzen:

| Mechanismus | Leistung | Grenze |
|---|---|---|
| Gemeinsames Passwort | Agent muss es mitbringen | gemeinsames Geheimnis, identifiziert keinen Agenten; der Name ist selbstgemeldet |
| Client-Zertifikate | Gegenseitige Prüfung, optional mit Hostabgleich | Zertifikatspflege nötig |
| Externe Schlüsselabfrage pro Registrierung | einzige Variante, die einzelne Agenten unterscheidet | Skript muss zuverlässig sein |
| Quelladresse | einfach | bei dynamischen Client-Adressen unbrauchbar |

Ein gemeinsames Passwort ist ein gemeinsames Geheimnis, keine Identität. Wer Identität braucht, braucht Zertifikate oder die externe Schlüsselabfrage. Die zugehörige Datei gehört in den vom Image vorgesehenen Konfigurationsweg, nicht in ein Transkript oder ein manuell angelegtes Volume; eine leere Vorgabe muss den Start abbrechen, sonst erzeugt die Komponente bei jedem Neustart ein neues Geheimnis und alle Agenten fallen beim nächsten Enrollment heraus. Abnahmetest ist die Logzeile, nicht die Datei: einmal ohne Geheimnis (muss scheitern), einmal damit.

**Verschlüsselungsaussagen nur aus dem Quellcode oder der Spec der laufenden Version.** Weder das Vorhandensein noch das Fehlen einer Option im Konfigurationsblock erlaubt eine Aussage darüber, ob ein Kanal verschlüsselt ist, welche Verfahren und Schlüssellängen verwendet werden oder ob Vorwärtsgeheimhaltung besteht. Die Version aus der laufenden API nehmen, dann die einschlägige Quelldatei dieser Version lesen. Ein Konfigurationsblock, der keine TLS-Optionen kennt, ist wirkungslos — ein dort gesetztes Optionsfeld erzeugt keinen Fehler und wird nie beachtet. Wenn ein Paketnachweis verlangt wird, die Voraussetzungen vorher klären, nicht nachträglich feststellen, dass das Werkzeug fehlt.

## API-Routen gegen die laufende Version prüfen

Basic-Auth reicht nicht; der Token kommt aus dem Authentifizierungsendpunkt. Tokens und Passwörter nie als Literal in einen Befehl schreiben, sondern aus einer Datei oder Umgebung redigieren und Ausgaben bereinigen.

Die Route ist nicht aus einer Web-Suche oder einer älteren Dokumentation ableitbar:

- Eine Spezifikationsroute kann in der einen Version vorhanden und in der nächsten entfernt sein. Nicht aus einer Antwort auf eine andere, nicht existierende Spezifikationsroute schließen, es gebe keine Spec.
- Wo keine Spec mehr kommt, bleibt die Routensonde: jeden Kandidaten mit der **richtigen** Methode aufrufen und den Status deuten. Antwort mit „Methode nicht erlaubt“ bedeutet: Route existiert, andere Methode probieren. „Nicht gefunden“ bedeutet: Route existiert nicht. „Ungültiger Body“ bedeutet: Route existiert, Parameter fehlen.
- Suchtreffer zu alten Versionen beschreiben andere Operationen; ein erfundener Pfad liefert „nicht gefunden“, kein Rechte- oder Authentifizierungsproblem.
- Die Sonde als Datei ablegen und ausführen, damit verschachtelte Anführungszeichen über einen Fernaufruf nicht zerlegt werden und ein Shell-Syntaxfehler nicht wie ein API-Fehler aussieht.

Umbenennen heißt in vielen Versionen Neuregistrierung: der gewünschte Name gehört in den Enrollment-Block der Agentenkonfiguration, nicht in den Client-Block; falsch platziert wird er still ignoriert. Vorher prüfen, ob der Zielname frei ist — sonst lehnt die Registrierung ab, der Agent bleibt ohne Schlüssel und der Dienst meldet dennoch „aktiv“. Die Identität ändert sich, die bisherige Alert-Historie bleibt unter dem alten Namen: das vorher ansagen. Löschen braucht den tatsächlichen Status und eine Altersgrenze; ein zweiteiliger Status wie „alle“ wird abgelehnt, und fehlende Pflichtparameter werden ausdrücklich gemeldet.

## Flotten-Rollout: Vorprüfung, Verteilung, Nachkontrolle

Für „Agent auf viele Hosts ausrollen“ gilt eine feste Reihenfolge:

- **Vorprüfung:** Rechte für Paketinstallation und Dienstneustart klären. Fehlt der Weg, Skript plus Anleitung liefern und offen sagen, dass die Ausführung nicht möglich ist — nicht „fertig“ melden.
- **Namen und Version festlegen:** Ohne expliziten Agentennamen meldet jeder Agent seinen Systemnamen; gemischte Flotten entstehen. Der richtige Moment ist vor dem ersten Enrollment. Die Agentenversion auf die Version der Zentrale pinnen; das Repositorium kann flach sein und auch nicht offiziell getestete Releases enthalten.
- **Verteilung:** Das Installationsskript verteilen, nicht das gemeinsame Geheimnis. Ein gemeinsames Secret auf viele Maschinen zu legen ist eine Entscheidung des Betreibers.
- **Nachkontrolle:** Status, Registrierung und vor allem **Daten** prüfen. Ein neues Modul greift erst nach einem Agenten-Neustart; ein Konfigurations-Push aktualisiert die Datei und startet vorhandene Module neu, startet aber kein neues. Erfolg wird an eintreffenden Daten gemessen, nicht am Gruppenstatus oder daran, dass eine gemergte Konfigurationsdatei liegt.

## Skripte, die der Nutzer ausführt, müssen laut scheitern

Bei „hat nicht geklappt“ oder „gibt nix aus“ ist die erste Frage nicht „was ist kaputt“, sondern „konnte die Meldung überhaupt gesehen werden“.

- Fehlermeldungen gehen auf **beide** Ausgabeströme und zusätzlich in eine Protokolldatei, deren Pfad in der Meldung steht. Eine reine Stderr-Meldung ist weg, wenn ein Wrapper nur Stdout einsammelt.
- Für menschenbediente Skripte kein stilles Beenden bei der ersten unerwarteten Stelle; jede Anweisung meldet sich einzeln mit eigenem Fehlerpfad. Jede Vorprüfung gibt einzeln aus, wie weit es gekommen ist.
- Der Fehlertext nennt die Lösung, nicht nur das Problem — einschließlich der Zeile, mit der eine fehlende Datei angelegt wird.
- Anleitungen einzeilig halten, ohne interaktive Shell-Wechsel: ein Block aus Rechtewechsel und Folgezeilen führt beim Einfügen gelegentlich nur die letzte Zeile aus.
- Vorsicht mit Pipeline-Fehlerbehandlung: ein früh beendeter Filter kann dem Erzeuger ein Signal senden, und die Pipeline gilt als fehlgeschlagen, obwohl der Treffer da war. Bedingungen ohne Pipeline bauen oder den Exit-Code gezielt auswerten; für Schlüsselimport erst in eine Datei, dann verarbeiten.
- Paketstatus über die Paketliste prüfen, nicht über eine Versionszeile, deren Treffer leer bleibt und fälschlich „nicht installiert“ meldet.
- Trockenlauf und echter Lauf müssen je für sich plausibel enden; ein übersprungener Schritt muss auch die nachfolgende Prüfung überspringen und das sagen.

## Alarm-Triage: vom gemeldeten Alarm zum Beleg

Ein Alarm (Zeit, Agent, Regeltitel, Stufe, Kategorie) ist ohne das zugrunde liegende Finding nicht bewertbar. Die Alarmkarte auf die Felder des Findings abbilden: Agentenname, Regeltitel, Stufe, Kategorie, Zeitfenster mit Toleranz.

- Null Treffer heißt meistens falsche Abfrage. Der unterscheidende Feldwert liegt an der Integrationskennung und braucht einen exakten Filter, keine freitextliche Suche.
- Nicht auf ein Top-Level-Feld mit dem Regel namen filtern oder aggregieren; dort kann je nach Finding der Prozess- oder Dateiname stehen. Regeltitel und Regelkennung sind eigene Felder.
- Mehrstufige Gruppierungen können unvollständige Buckets liefern. Je Achse getrennt aggregieren: Agent, Regel, Meldung.
- Ein Bündel direkt nach einer Konfigurationsverteilung ist ein Reload-Effekt: Module starten neu und lösen einen außerplanmäßigen Scan aus. Erst danach „neuer Vorfall“ erwägen.
- Bekannte, rechnerisch erklärte Artefakte auf bestimmten Dateisystemen sind Dauerrauschen, kein Fund. Das im Beleg benennen, statt es zu einem Vorfall zu machen.
- Ein Finding vorhanden heißt nicht, dass der Agent aktuell ist — die Version prüfen.

Ist ein Fehlalarm bestätigt, zuerst Beleg und Optionstabelle liefern und entscheiden lassen. Tuning ist die Entscheidung des Nutzers, nicht des Agenten. Unterdrückung gehört an die **Quelle**, nicht ans Wegwerfen von Events: ein Detektor-Klon ohne die eine Rauschregel erhält die übrigen Regeln und die Events; das Abschalten des gesamten Detektors reißt eine Lücke ohne nachträgliche Erkennung.

## Datenquelle vor Regelausbau

Sammeln, Erkennen und Alarmieren sind drei Schritte. Der Agent sammelt, die Erkennungsinstanz bewertet Regeln in einem aktivierten Detektor, und erst ein Trigger macht aus einem Finding einen Alarm. Wer Dashboards voller Daten sieht, aber keine Alarms, hat eine Erkennungslücke, keinen Anzeigefehler. Es zählt nur die Messung:

- Die Zahl der Detektoren und der Regeln erheben. Keine Detektoren heißt: keine Regelauswertung, kein Trigger, kein Alarm — unabhängig davon, wie viele Findings im Index liegen.
- „Aktiviert“ ist nicht „wirksam“. Vor jeder Abdeckungsaussage die Datenquelle belegen: das tatsächliche Logformat der Quelle gegen die mitgelieferten Decoder prüfen, an einer echten Zeile den Parseweg nachvollziehen, und prüfen, ob das Modul, das die Zeilen liefern soll, überhaupt läuft. Regeln ohne Quelle erzeugen null Erkennung.
- Vor dem Ausbau das Rauschen messen und nach Regeltitel aggregieren. Zwei Regeln können den Großteil des Volumens erzeugen; jede neue Regel geht darin unter. Erst Rauschen benennen, dann Regeln bauen.
- Standarderkennungen sind unveränderlich; eigene Regeln gehören in einen eigenen Detektor. Ein promoviertes Regelpaar bleibt ohne Detektor wirkungslos, und eine erfolgreiche Anlegeantwort beweist nur die Form, nicht die Wirkung.
- Nach jedem Ausbau anhand der Findings messen: die Rauschregel auf null, die übrigen Titel weiterhin aktiv. Nicht an HTTP-Statuscodes oder an der Anzahl angelegter Regeln.

## Verifikation nach Deploy oder Wiederherstellung

Ein Redeploy muss ohne Datenverlust überstehen. Vorher und nachher den Bestand an Ereignissen zählen; der Zähler darf nur steigen. Den Zertifikatsbestand prüfen — wenn er fehlt, erzeugt die Initialisierung neue Zertifikate und alle Agenten müssen sich neu enrollen. Bei einem vorgeschalteten Proxy beide Wege prüfen: den direkten Zugang und die öffentliche Adresse. Ein Fehler nur auf dem öffentlichen Weg deutet auf den Proxy, nicht auf den Dienst.

## Do's / Don'ts

- ✅ Registrierung → Transport → Portziel → Agent als festen Entscheidungsbaum abarbeiten.
- ✅ LAN und WAN getrennt messen und externe Prüfung von außen mit mehreren Punkten belegen.
- ✅ API-Routen gegen die laufende Version sonden und Statuscodes deuten.
- ✅ Flotten mit Vorprüfung, festen Namen, gepinnter Version und Nachkontrolle an Daten ausrollen.
- ✅ Nutzer-Skripte laut scheitern lassen: Meldung auf beide Ströme, in eine Logdatei, mit Lösungstext.
- ✅ Alarm vom Finding her belegen; Rauschen vor dem Regelausbau messen.
- ❌ Aus „kein Versuch im Log“ am Agenten suchen — die Strecke fehlt.
- ❌ Aus „keine dauerhafte Verbindung“ auf verschwundene Agenten schließen.
- ❌ Eine Weiterleitungsregel nach ihrem Namen beurteilen, statt ihr Ziel zu beweisen.
- ❌ Verschlüsselung aus einem Konfigurationsblock ableiten; nur die laufende Version ist Quelle.
- ❌ Ein gemeinsames Enrollment-Geheimnis als Agentenidentität ausgeben.
- ❌ Alte Suchtreffer als Routenbeleg nutzen oder eine Sonde über eine zerlegende Kommandozeile schicken.
- ❌ Erfolg eines Rollouts am Gruppenstatus statt an eintreffenden Daten messen.
- ❌ Regeln ausbauen, solange die zugehörige Datenquelle nicht belegt ist.
- ❌ Einen bestätigten Fehlalarm still unterdrücken oder Events wegwerfen, statt an der Quelle zu tunen.
