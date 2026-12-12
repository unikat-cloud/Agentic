---
name: stalwart-audit
description: "Read-only-Auditmethodik für Stalwart-Mailserver: Blackbox, Adminflächen-Gegenprobe, Evidenzschema und dokumentierte Artefakte."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [audit, security, email, stalwart, methodology, evidence, dns, tls]
---

# Stalwart-Mailserver-Audit: Methodik

Gegenstand ist die vollständige Bewertung eines Mailservers: DNS-Authentifizierung, Transportverschlüsselung, Protokollangebot, Erreichbarkeit, Betrieb, Abwehr, Aufbewahrung und Datenschutz. Ergebnis ist ein priorisierter, aus Zählern abgeleiteter Bericht. Die Methodik ist produktunabhängig; konkrete Schnittstellen, Feldnamen, Produktobjekte und Ports sind nicht Gegenstand dieser Anleitung.

Abgrenzung: Netzwerk-Apparate und Websites werden mit eigenen Vorgehen bewertet. Ein gemeinsames Score-Schema kann übernommen werden, damit Audits vergleichbar bleiben; Befunde werden nicht zwischen den Bereichen umgedeutet.

## Stalwart-spezifische Prüfpunkte (generisch)

Die Methodik bleibt produktunabhängig; bei Stalwart werden zusätzlich folgende Flächen mit denselben Beweisregeln gelesen:

- **JMAP** — Fähigkeitsabfrage und Session-Objekt von außen; beworbene Fähigkeiten werden gegen tatsächlich nutzbare Endpunkte gehalten. Ein erreichbarer Endpunkt ist kein Beleg für autorisierten Zugriff: Rechte werden vor jeder Aussage über fehlenden Zugang enumeriert.
- **DANE/TLSA** — TLSA-Records werden zusammen mit dem DNSSEC-Validierungsflag gelesen. Die Verwendungsart entscheidet, wogegen gehasht wird: Trust-Anchor-Verwendungen gegen Kettenglieder, Endpunkt-Verwendungen gegen das ausgelieferte Blatt. Ein vorhandener Record allein ist kein Beleg für eine gültige Zuordnung.
- **TLS** — Matrix aus Protokollversionen, Cipher-Suiten, Ketten und Fingerabdrücken je Lauscher und Dienst. SMTP-, Submission-, IMAP- und JMAP-Ports werden getrennt ausgewiesen; der Klartext-Zweig wird mit einem negativen Test geprüft (abgewiesen), der verschlüsselte mit einem positiven (akzeptiert).
- **Adminfläche** — Erreichbarkeit und Rechte der Verwaltungsoberfläche von außen und von innen gegenprobe. Ein nicht gefundener Pfad beweist nichts; Rollen, Aufbewahrungsfristen, Signaturschlüssel-Zustände, Zertifikate, Sperrlisten und Lauscher werden erst nach der Rechte-Enumeration bewertet.

Keine echten Hosts, IPs, Ports, Tokens, Konten oder Schlüssel in Befunden — nur Platzhalter, Fundstellen und Messwerte. Auch hier gilt: „gesetzt" ist nicht „gewirkt", und Spuren werden namentlich offengelegt.

## Grundregel: nur lesen, und ehrlich bleiben

Keine Konfigurationsänderung, kein Neustart, kein Löschen während der Erhebung. Erzeugt eine Prüfung notwendig einen Zustand — etwa eine Testnachricht, eine registrierte Testanwendung oder ein temporäres Konto —, gilt:

- minimaler Fußabdruck,
- namentliche Nennung des Artefakts im Bericht, mit Aufräumversuch und dessen Ergebnis,
- nicht entfernbare Spuren bleiben als offener Punkt stehen.

Ein Audit, das Spuren hinterlässt und sie verschweigt, ist wertlos.

## Drei Runden statt einer

Eine Runde von außen findet die Wirkung, aber nie die Innenwahrheit. Die zweite schließt die Lücken, die die erste als „nicht verifizierbar" markiert. Die dritte prüft die eigene Arbeit.

### Runde 1 — von außen (Blackbox)

1. **DNS-Authentifizierung** erheben: Zustell- und Identitätsrecords, Selektoren, Richtlinien und Berichtsadressen, Ableitungs- und Sperrvermerke. Das DNSSEC-Validierungsflag wird immer mitgelesen.
2. **TLS messen**: Matrix der unterstützten Versionen, Cipher-Suiten, Ketten, Fingerabdrücke, jeweils pro Port und pro Dienst.
3. **Protokolle aushandeln**: Fähigkeitsabfrage je angebotenem Dienst, vor und — wo nötig — nach dem Wechsel in den verschlüsselten Modus.
4. **Externe Erreichbarkeit** nach der Pflichtregel unten.
5. **Laufzeit lesen**: Kennzahlen, Logs und Bereitstellungsmetadaten, soweit zugänglich.
6. **Außenwirkung**: Reputationslisten, Zertifikatsbewertung, Vorwärts-/Rückwärtsauflösung, Offen-Relay-Test.

### Runde 2 — von innen (Verwaltungsfläche erschließen)

Der entscheidende Schritt. **Bevor „keine Verwaltungszugriff" geschrieben wird, werden Rechte enumeriert.** Eine nicht gefundene Adresse beweist nichts; auch ein ungewöhnlicher Zugriffsweg kann die Verwaltung öffnen.

Sind Systemrechte im vorhandenen Konto enthalten, ist die Verwaltungsfläche offen. Erst damit prüfbar werden Rollen, Aufbewahrungsfristen, Signaturschlüssel-Zustände, Zertifikate, Sperrlisten, Lauscher und Ablaufverfolgung. Diese Felder tragen die halbe Bewertung; ohne sie bleibt der Bericht bei Vermutungen.

### Runde 3 — Gegenprüfung

Mindestens eine gegnerische Achse auf die eigene Arbeit ansetzen: Doppelzählung suchen, Schweregrade gegen die Evidenz prüfen, eine Handvoll der folgenschwersten Behauptungen selbst nachmessen. Erwartet wird, dass sie Fehler findet; dafür wird Zeit eingeplant, statt sie als Formalie zu behandeln. Das Ergebnis ist ein eigener Berichtsabschnitt und der Vertrauensbeweis des Dokuments.

## Subagenten führen, aber Deutungshoheit behalten

1. **Eine Evidenzdatei zuerst.** Alle Messwerte, Feldpfade und Rohausgaben in eine Datei; die Subagenten arbeiten ausschließlich darauf. Sonst sucht jeder eigene Zugänge und erfindet Werte.
2. **Ein JSON je Bereich** mit festem Schema: `findings[]` mit `id`, `severity`, `title`, `evidence`, `impact`, `fix`; Anhang in den Arbeitsbereich, nicht in das Gespräch.
3. **Schweregrade nie übernehmen.** Score und Note werden zentral aus den Zählern berechnet, sonst stehen widersprüchliche Angaben nebeneinander.
4. **Widersprüche vor dem Rendern auflösen** und die Auflösung im Abschnitt „was die Gegenprüfung widerlegt hat" benennen.
5. **Bereiche überschneidungsfrei zuschneiden**, sonst zählt dieselbe Lücke in drei Noten.

## Pflichtregeln

### Exposition nur von außen messen

Vom Zielhost oder aus demselben Netz gemessene Erreichbarkeit ist kein Beleg. Ein Dienst kann intern lauschen und von außen gefiltert sein. Für Port-Aussagen werden mehrere externe Messpunkte über verschiedene Netze herangezogen. Eine interne Verbindung auf die öffentliche Adresse des Hosts geht durch eine Umleitung und beweist nichts über die Außenwirkung.

### Zähler erst nach provoziertem Ereignis zitieren

Ein Zähler, der Schutz belegen soll, muss durch Auslösen der Schutzfunktion steigen. Sperre provozieren und Delta prüfen; einen Pfad mehrfach anfordern und Antworten zählen; Anfragen im Sekundentakt senden und auf einen Statuswechsel achten. Ein niedriger Fehlversuchszähler ist kein Beweis für funktionierenden Schutz — er kann ein Aggregationsfenster oder eine zu hohe Protokollschwelle sein.

### Zwischenadressen empirisch bestimmen

Eine im Log dominante Adresse ist nicht automatisch der vorgeschaltete Proxy; oft ist es die Adresse des Hosts selbst. Zwei Anfragen — eine über den Proxy, eine direkt — und ein Vergleich der protokollierten Adresse klären die Lagerung. Wird der Header gesetzt, aber nicht ausgewertet, braucht der Dienst eine Vertrauenskonfiguration für den Proxy, nicht einen neuen Header. Diese Einstellung gilt pro Lauscher und nur dort, wo tatsächlich ein fähiger Proxy davorsteht; eine globale Einstellung kann den ganzen Dienst offline nehmen.

### Signaturfähigkeit nur an einer echten Nachricht belegen

Ein DNS-Eintrag vorhanden ist nicht gleichbedeutend mit Signierung. Entscheidend ist der **Zustand des Schlüssels im Server**: aktiv im Gegensatz zu ausstehend oder auslaufend. Beweis ist eine Testnachricht mit Prüfung der Rohheader auf Signatur und Authentifizierungsergebnis. Ein Selektorenname wird aus der Konfiguration oder echten Headern abgeleitet, nicht geraten; generische Namen erzeugen falsch-negative Befunde. Eine Nachricht von sich an sich selbst belegt nur die Signatur des Servers, keine externe Verifikation.

### Aufbewahrung empirisch prüfen

Konfigurierte Frist ist nicht gelebte Frist. Ältestes Element je Ordner gegen das behauptete Fenster halten. Reicht der Papierkorb nur bis in das Fenster, wirkt die Frist; reicht der Haupteingang Monate zurück, gibt es dort keine. Beides zusammen ist der typische Befund: eine einseitige Richtlinie, die an einer Stelle zu früh löscht und an anderer zu lange hält.

### Fehlende Obergrenzen als Ausreißerrisiko

Vor jeder Dramatisierung die tatsächliche Belegung messen und dem freien Platz gegenüberstellen. Ist der Bestand klein, lautet der Befund „fehlender Deckel": die Gefahr ist der einzelne Ausreißer, nicht die Menge.

### Negative Tests und Gegenprobe

Eine Regel, die das eigene Netz ausnimmt, lässt sich aus dem eigenen Netz nicht prüfen. Wer die Wirkung messen will, testet von außen oder entfernt die Ausnahme vorübergehend und nimmt sie danach zurück. Beide Zweige sind zu prüfen: Der Klartext muss abgewiesen, der verschlüsselte Weg akzeptiert werden. Nur die Kombination zeigt, dass die Erkennung greift und nicht bloß die Ausnahme.

### Weitere Messregeln

- **Rollenadressen** werden per Empfängerprüfung getestet. Fehlt eine Adresse, laufen Berichte ins Leere, obwohl der DNS-Eintrag korrekt aussieht. Eine Sammelannahme macht jeden Empfängertest wertlos und muss vorher ausgeschlossen werden.
- **Die Version wird aus dem laufenden System gelesen**, nicht aus Unterlagen oder Erinnerung. Ohne Beleg heißt es „in der geprüften Fassung", ohne Nummer. Versionsspezifische Fehlerbilder ohne Quelle gehören nicht in den Bericht.
- **Ein fehlendes Feld ist kein Beweis für eine fehlende Funktion.** Es heißt zunächst, dass das falsche Objekt gelesen wurde. Widerspricht der Betreiber einem Befund, ist er meist im Recht: erst den Mechanismus in der Herstellerdokumentation finden, dann suchen — nie die Beobachtung gegen eine Feldabfrage stellen.
- **Alte Verschlüsselungsversionen nicht mit einem modernen Client testen.** Ein Client-Fehler ist keine Serveraussage. Erst einen geeigneten Testmodus erzwingen und auf das erwartete Ablehnungsmuster bei der Handshake-Prüfung achten.
- **Bei DANE entscheidet die Verwendungsart**, wogegen gehasht wird: Trust-Anchor-Verwendungen gegen die Kettenglieder, Endpunkt-Verwendungen gegen das ausgelieferte Blatt.
- **Klartext-Geheimnisse in Protokollen** werden vor der Ablage redigiert; nie ungekürzt in Berichte oder Antworten übernehmen.
- **Gesetzt ist nicht gewirkt.** Nach jeder Konfigurationsänderung den gelesenen Wert, die Kennzahl oder die Wirkung beim Client prüfen; eine Speicherbestätigung allein genügt nicht. Bei „gesetzt, Wirkung fehlt" den Wert auf das Gegenteil setzen und prüfen, ob sich das Artefakt verändert.

## Deduplizieren — auch den Maßnahmenplan

Mehrere Bereiche finden denselben Mangel. Zwei Register sind Pflicht:

1. **Befunde** — ein Register mit Themenspalte und den ursprünglichen IDs daneben.
2. **Maßnahmenplan** — themenweise dedupliziert, sonst enthält die höchste Stufe Dutzende Positionen, von denen mehrere derselbe Befund sind.

Die **Note wird immer aus dem Score abgeleitet** und nie separat gespeichert. Eine Funktion, eine Skala, eine Stelle — im Bericht offengelegt.

## Fix-Modus

Kippt der Auftrag von „prüfen" auf „lösen", ändert sich die Beweislast:

- Sichern, dann ändern; betroffene Objekte vollständig ablegen.
- No-Op-Probe zuerst: den Ist-Zustand erneut schreiben, um das falsche Feld zu finden, ohne etwas zu verändern.
- Nachlesen statt glauben: gelesener Wert, Kennzahl oder Client-Wirkung.
- Reihenfolge bei Selbstaussperrung: erst Ersatzzugang schaffen und prüfen, dann entziehen.
- Fehlversuch dokumentieren als „gesetzt, Wirkung unbestätigt" — nicht als erledigt.

## Bericht

Versionierbare Quelle und zielgruppengerechtes Artefakt, nie nur eines davon. Pflichtteile: Score mit Zählern, Schichtenbild von Transport/Krypto über Authentifizierung und Protokolle bis Zugriff, Datenhaltung, Betrieb und Verantwortlichkeit; je Bereich Evidenz, Wirkung und Maßnahme; **Was gut ist**; Maßnahmenpakete mit Aufwand und Risiko; Methodik und Grenzen; Abschnitt „was die Gegenprüfung widerlegt hat".

Darstellung neutral und transportierbar: keine personenspezifischen Farbwelten, Lieferformate oder frontendspezifischen Ausgabezeilen. Vor Abgabe im Browser rendern und auf schmaler Breite prüfen; breite Tabellen werden dort zu Karten, nicht zum horizontalen Scrollen gezwungen.
