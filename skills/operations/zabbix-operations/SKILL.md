---
name: zabbix-operations
description: "Generische Betriebsmethodik für Zabbix jenseits einfacher Datenabfragen: Messen vor Architekturvorschlägen, unabhängige Proxy- und Checkrichtungen, Auto-Registration, Trapper- und TLS-Semantik, APM-Diagnose sowie belastbare Reports."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [zabbix, monitoring, operations, proxy, apm, trapper, tls, reporting]
---

# Zabbix-Betrieb: messen, zuordnen, belegen

Gegenstand ist der Betrieb einer Zabbix-Installation: Ausbauentscheidungen, Proxy-Einführung und -Umzug, Agenten-Onboarding, Transportverschlüsselung, Trapper-Wege, APM-Anbindung und Berichterstellung. Reine Datenabfragen sind nicht Gegenstand. Die Anleitung ist produktbezogen, aber umgebungsunabhängig: sie nennt keine Installation, keine Adresse, keinen Hostnamen, keine konkreten Kennzahlen und keine kundenspezifischen Schwellen. Werte und Codes, die das Produkt selbst definiert, werden als Semantik beschrieben und bei Bedarf gegen die laufende Version verifiziert.

## Grundregel: messen, bevor Architektur vorgeschlagen wird

Ein Ausbau- oder Scale-out-Vorschlag ohne Messung ist wertlos. Vor jeder Empfehlung die tatsächliche Last und Zusammensetzung erheben:

- Hosts nach Status getrennt zählen. Die Gesamtzahl „Hosts“ ist ohne Filter irreführend, weil Vorlagen und inaktive Einträge mitzählen.
- Zählen, wie viele aktive Hosts überhaupt Items haben. Eine große Hostliste ohne Items ist keine Last.
- Items nach Typ und nach aktivem Status gruppieren. Daraus folgt der echte Bedarf an eingehenden Kanälen und die Frage, welche Strecken der Server selbst pollt.
- Laufzeitauslastung und Betriebszeit der beteiligten Serverkomponenten messen, nicht aus der Größenordnung des Projekts schließen.
- Vor Versionsurteilen die tatsächlich laufenden Versionen von Server, Proxies und Agents erheben und zuordnen. Ein bereits versionsgleicher Proxy braucht kein Upgrade und kein Parallelprofil. Empfehlungen aus einem Repo-Stand oder einer Angebotsliste sind kein Befund.

Erst wenn messbare Last oder eine echte Netzgrenze vorliegt, trägt das Argument für einen Proxy. Andernfalls ist der Umbau Aufwand ohne Gegenwert.

## Zwei unabhängige Achsen: Proxy-Modus und Checkrichtung

Der Proxy-Modus beschreibt **nur** die Strecke zwischen Proxy und Server, nicht die Art, wie der Proxy Hosts abfragt:

| Modus | Bedeutung |
|---|---|
| aktiv | Der Proxy verbindet zum Server; am Server ist kein eingehender Kanal nötig. |
| passiv | Der Server verbindet zum Proxy; der Proxy muss von außen erreichbar sein. |

Ein Proxy im aktiven Modus kann trotzdem passiv abfragende Agenten bedienen; umgekehrt ist ein passiver Proxy nicht mit passiven Agent-Checks gleichzusetzen. Beide Achsen immer getrennt benennen und getrennt prüfen. Wer den Modus mit der Checkrichtung verwechselt, baut Freigaben an der falschen Stelle und deutet Logzeilen falsch.

Ebenso gilt: ein lauschender Prozess ist nicht gleichbedeutend mit Erreichbarkeit von außen. Für jede Aussage über Exposition einen Socket-Test von außerhalb machen und eine Gegenprobe gegen einen bekanntermaßen erreichbaren Dienst desselben Ziels. Antworten auch dieser Dienst mit „verweigert“, ist die Adressseite oder der Testweg falsch, nicht der untersuchte Dienst. Zwischen „gefiltert“ (keine Antwort) und „verweigert“ (Antwort mit Ablehnung) unterscheiden — das sind verschiedene Befunde mit verschiedenen Folgen. Selbsttests gegen die eigene, außen sichtbare Adresse sind wegen Haarnadel-Effekten ungültig; mehrere externe Prüfpunkte sind der Belastungsbeleg.

## Zustand vor Messwert: Trigger, Laufzeitdaten, LLD-Artefakte

Zabbix trennt Objekte von Laufzeitzustand. Wer den Wert eines Triggers oder eines Items in den Objekt tabellen sucht, liest die falsche Quelle:

- Trigger-Zustand, Zeitpunkt der letzten Änderung und Fehlertext stehen in den Laufzeit-Tabellen, nicht beim Trigger selbst. Vor jeder Bewertung Zustand und Fehlertext lesen und erst danach den Messwert betrachten.
- Verfügbarkeit steht je Interface beziehungsweise in gesonderten Laufzeit-Tabellen; `active_available` ist die Quelle des aktiven Verfügbarkeitsbildes und bei reinen Passiv-Hosts kein Beleg gegen die Verbindung.
- Letzte Werte und Verlauf gehören über die API gelesen, nicht als Spalte der Item-Tabelle. Vorlagen-Items haben keinen letzten Zeitstempel und keine Trendpunkte.
- Die API-Felder für PSK und Identität sind schreibgeschützt; zur Kontrolle die Konfiguration auf den beteiligten Systemen gegenlesen, nicht die API.

**LLD-Leichen und Lifetime:** Gefundene Objekte können ihren Ursprung überleben. Ein verschwundener Container, ein umbenanntes Gerät oder ein beendeter Sensor hinterlässt Items und Trigger, die weiterhin fehlen oder einen statischen Fehler tragen. Solche Artefakte am normalen Trigger-Objekt zu ändern scheitert bei gefundenen oder vererbten Triggern; der richtige Hebel ist die Entdeckungsregel beziehungsweise deren Aufbewahrungsdauer, nicht das manuelle Quittieren. Vor dem Quittieren immer prüfen, ob der Nachfolger tatsächlich gesund liefert: ein echter Ausfall wird nicht quittiert. Ein Artefakt wird im Bericht als solches benannt und nicht in die Zahl behobener Störungen eingerechnet. Nach dem Aufräumen den gefundenen Zustand erneut messen, statt auf das Verschwinden eines einzelnen Alarms zu vertrauen.

## Trapper-Semantik: Ziel zuerst, Sender danach

Nur Trapper-Items und aktiv meldende Agenten brauchen einen eingehenden Kanal auf der Empfangsseite; alle übrigen Item-Typen werden vom Server oder Proxy abgeholt. Daraus ergibt sich der Portbedarf, nicht aus der Hostzahl.

Ein Sender, der gegen einen noch nicht existierenden Item-Key schickt, meldet korrekt einen Fehler. Das ist kein Senderdefekt, sondern eine fehlende Zieldefinition. Reihenfolge: Item und Trigger anlegen → mit `item.get` gegenlesen → Sender testen → History mit dem zum Item passenden Wertetyp abfragen. Ein falscher Wertetyp liefert eine leere History, die wie „keine Daten“ aussieht.

Bei jeder neuen Empfangs- oder Proxy-Anbindung gehören Items für den Dienst selbst dazu, nicht nur für dessen Randbedingungen. Monitoring, das nur Zertifikate oder Zuläufe prüft, deckt den Ausfall des Dienstes nicht ab.

## Auto-Registration: zwei Schalter in der richtigen Reihenfolge

Neue Clients sollen sich selbst registrieren, nicht hostweise per Hand. Zwei Einstellungen sind beide nötig, in dieser Reihenfolge:

- **Zuerst:** Global nur verschlüsselte Registrierung zulassen. Damit setzt der Server an neuen Hosts die empfangende und verbindende TLS-Seite automatisch auf das gemeinsame Verfahren; ein Client ohne passendes Geheimnis kommt gar nicht durch. Das ist zugleich der Zugriffsschutz — eine gesonderte Adress-Whitelist entfällt.
- **Danach:** Eine Aktion mit der Ereignisquelle „Autoregistrierung“ anlegen: Clients in die passende Gruppe aufnehmen, aus der Gruppe der gefundenen Hosts entfernen und das passende Template verknüpfen. Die Operationstypen sind nicht verwechselbar: Gruppe hinzufügen, Gruppe entfernen, Template verknüpfen; „Host entfernen“ ist ein anderer Typ und nimmt keine Gruppenliste.

Weitere Regeln:

- Autoregistrierte Hosts landen zusätzlich in der Fundgruppe. Wer eine saubere Gruppenzuordnung will, braucht die Operation zum Entfernen aus dieser Gruppe.
- Mehrere Plattformen brauchen je Plattform eine eigene Aktion mit einer Bedingung auf `HostMetadata` und „enthält“-Semantik. Eine Aktion ohne Filter gibt ihr Template an jeden Client und erzeugt unbrauchbare Items. Der Agent setzt das Merkmal selbst in seiner Konfiguration; der Wert muss im Metadata-Text enthalten sein, nicht exakt gleich.
- Die PSK-Identität muss global eindeutig sein — über Autoregistration, Hosts und Proxies hinweg. Vor dem Setzen auf Kollisionen prüfen.
- Der Heartbeat lässt gelöschte Hosts zurückkehren. Zum dauerhaften Entfernen den Agenten stoppen oder deinstallieren, nicht nur den Host löschen. Auch Test-Agenten müssen danach auf beiden Seiten entfernt werden.
- Ein für einen bestehenden Host eingebettetes Geheimnis lässt sich nicht neu rendern, weil die API es nicht zurückliest. Der Weg ist Rotation mit frischem Geheimnis bei gleichbleibender Identität und anschließend erneutem Einspielen; vor dem ersten Lauf des alten Skripts ist das gefahrlos, danach ist der Agent bis zur Neuinstallation stumm.

## Transport-TLS: Reihenfolge hängt von der Richtung ab

Der Server hat keinen globalen Schalter für Agentenverschlüsselung. Gesteuert wird sie in der Datenbank je Host und je Proxy: die verbindende Seite ist ein Enum, die empfangende Seite ist additiv und kann mehrere Verfahren gleichzeitig akzeptieren. Ein Befund „Agenten senden unverschlüsselt“ entsteht durch Zählen über die API, nicht aus Umgebungsvariablen.

- **Aktive Checks:** Reihenfolge Agentenkonfiguration → Host-Eintrag → Dienst-Neustart. Die empfangende Seite kann beide Verfahren akzeptieren, daher ist diese Reihenfolge unterbrechungsarm.
- **Passive Checks:** zuerst den Host-Eintrag auf das gewünschte Verfahren setzen, dann Agentenkonfiguration schreiben und den Dienst neu starten. Die verbindende Seite ist ein Enum; ein „beides“ gibt es dort nicht. Falsche Reihenfolge führt zu einer stillen Unterbrechung mit leerem Fehlertext oder fehlender Berechtigung.
- **Proxies:** zuerst die Container- beziehungsweise Dienstkonfiguration, dann der API-Eintrag, dann neu erzeugen. Die Datenbankseite zuerst zu ändern kappt die Verbindung im Sekundentakt.
- **Zertifikat:** der Server benötigt eigene CA- und Zertifikatsdateien. Ein einzelner Proxy mit Zertifikat genügt nicht; ohne Serverdateien scheitert der Handshake für alle Proxies gleichzeitig, obwohl deren Zertifikate gültig sind. Vor dem Wechsel die effektiven Pfade im laufenden Server prüfen und nach dem Wechsel gegenlesen, dass Variablen aufgelöst sind.
- **PSK auf der Proxy→Server-Strecke:** vorher auf Identitätskonflikt prüfen. Ein Proxy hat nur einen Satz Identität für beide Richtungen; bedient er Agenten per PSK, kollidiert eine zweite Proxy-Identität. Dann Zertifikat wählen oder den Schritt zurückstellen.

Nach jeder Phase **alle** betroffenen Hosts einzeln prüfen. Ein vergessener Host fällt still aus: keine Daten, kein Alarm. Der Nachweis ist ein verfügbares Interface mit leerem Fehlertext, nicht ein gesund wirkender Agent.

## APM/OTLP: die Ursache steht im Collector-Log

Meldet ein Client nur „Socket geschlossen“ oder „Verbindung zu allen Adressen fehlgeschlagen“, ist das keine Diagnose — der gRPC-Client sieht vom TLS-Handshake nichts. Zuerst das Log des APM-Collectors lesen. Ein Hinweis auf fehlende Gegenstellenzertifikate bedeutet: der Collector verlangt gegenseitige Authentifizierung, nicht nur Server-TLS. Die CA- und Zertifikatsoptionen sind gekoppelt und lassen sich nicht einzeln abschalten; ohne sie lauscht der Collector gar nicht. Ein selbstsigniertes Collector-Zertifikat taugt nicht als Vertrauensanker — Collector und Clients müssen aus derselben CA kommen.

„Port erreichbar“ ist keine Anbindbarkeit. Vor dem Bauen prüfen, ob ein Exporter und ein Auto-Instrumentor vorhanden sind; jeder Dienst hat einen eigenen Hauptschalter, generische Variablen allein aktivieren nichts. Nach jeder Anbindung in der Trace-Datenbank nach ServiceName zählen, nicht dem Anwendungslog glauben: ein Selbsttest kann Fehlschlag melden, während Traces ankommen; ein fehlender Hauptschalter sieht umgekehrt wie ein Netzproblem aus.

## Berichte: Zahlen aus Daten, Lesbarkeit aus dem DOM

Ein Report, der Item-Keys aus der Dokumentation ableitet, liefert leere Tabellen. Vor dem Entwurf die vorhandenen Kennzahlen erheben und die Abfrage auf echte Hosts scoping: `item.get` ohne Hostfilter liefert Vorlagen-Items mit, die keine Trends haben. Wer daraus „keine Trenddaten“ schließt, zerlegt ein funktionierendes Konzept aufgrund eines Abfragefehlers.

- Keys auf den Hosts können von erwarteten Keys abweichen. Nicht vorhandene Plattformen als Lücke ausweisen, nicht mit Nullen füllen.
- Trendtiefe je Host prüfen, bevor ein Zeitraum zugesagt wird. Spitzen getrennt vom Mittel zeigen; bei Dauern den Median verwenden.
- Wartungsfenster entwerten Verfügbarkeitszahlen: Ausfälle im Fenster fehlen in der Statistik und erzeugen keinen Alarm. Vor jeder Zahl prüfen und im Bericht ausweisen. Eine Fensterverkleinerung ist eine Betreiberentscheidung, keine stille Nebenänderung.
- Der Bericht ist Teil des Auftrags, nicht der Nachtrag: Bestandsaufnahme → Berichtsgerüst mit Befunden → Behebung → Bericht mit Verifikationszahlen abschließen.
- Pro Befund eine Zeile mit vier Feldern: Alarm, Ursache als Mechanismus, Maßnahme, Beleg als gemessener Wert oder Logzeile. Nicht behobene Punkte mit Grund und offener Entscheidung ausweisen. Ein stummer Alarm ist kein behobener Alarm.
- **DOM-Verifikation statt Screenshot:** Codeblöcke und Endpoint-Listen sind die häufigste Ursache für horizontalen Überlauf. Die Seitenbreite im Browser messen — die Breite des Dokuments darf die des Viewports nicht überschreiten, sowohl bei schmaler als auch bei Desktop-Breite. Ein Screenshot ersetzt die Geometriemessung nicht. Bei PDF-Zustellung die Ankunft im Postfach prüfen; ein erfolgreicher Sendeaufruf ist kein Beleg.

## Do's / Don'ts

- ✅ Vor jedem Ausbau messen: Statusverteilung, Items nach Typ, Laufzeitlast, tatsächliche Versionen.
- ✅ Proxy-Modus und Agent-Checkrichtung als zwei getrennte Achsen beschreiben.
- ✅ Trigger-Zustand und Fehlertext vor dem Messwert lesen.
- ✅ Trapper-Ziel anlegen und gegenlesen, bevor der Sender getestet wird.
- ✅ Auto-Registration über zwei Schalter und plattformspezifische Aktionen; Identität auf Eindeutigkeit prüfen.
- ✅ Bei TLS die Reihenfolge aus der Checkrichtung ableiten und nach jeder Phase alle Hosts prüfen.
- ✅ APM-Fehler im Collector-Log belegen und in der Trace-Datenbank zählen.
- ✅ Reportzahlen host-gescopt erheben und die Darstellung per DOM messen.
- ❌ Keine Architektur empfehlen, die eine vom Nutzer bereits abgelehnte Vorgabe wieder einführt; stattdessen den Konflikt benennen und entscheiden lassen.
- ❌ Keine Hosts per SQL anlegen; Objekte gehören in die API-Schicht, sonst entstehen Items ohne Definition und gruppenweite Nebenwirkungen.
- ❌ Keine ungefilterten Löschaktionen auf Sessions, Container oder Listen; immer gezielt benennen.
- ❌ Keine Geheimnisse in Dateien, Logs oder transcripts schreiben und keine API-Antwort als Beleg für zurückgelesene Geheimnisse nehmen.
- ❌ Keine Sicherheitsaussage über Erreichbarkeit ohne Test von außerhalb und Gegenprobe.
- ❌ Keinen gefundenen oder vererbten Trigger am Objekt ändern, wenn die Entdeckungsregel der richtige Hebel ist.
- ❌ Einen stummen Alarm nicht als behoben melden und ein Artefakt nicht als Betriebsbefund zählen.
