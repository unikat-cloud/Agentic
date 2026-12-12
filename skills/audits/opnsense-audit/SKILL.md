---
name: opnsense-audit
description: "Read-only-Auditmethodik für OPNsense/pfSense: Beweiskette, vier Bewertungsachsen, externe Exposition und kontrollierte Umsetzung."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [audit, security, opnsense, pfsense, network, methodology, evidence, reporting]
---

# OPNsense/pfSense-Audit: Methodik

Gegenstand ist die Bewertung einer Netzwerk-Appliance (Router, Firewall, VPN-Konzentrator, Edge-Gerät): Absicht der Konfiguration, effektiver Zustand und tatsächliche Wirkung nach außen. Das Ergebnis ist ein priorisierter Befundbericht. Diese Anleitung ist bewusst produktunabhängig: sie beschreibt ein Vorgehen, keine Befehle, Pfade, Portlisten oder produktspezifischen Eigenheiten.

Abgrenzung: Eine Website wird nicht über dieses Vorgehen bewertet, ein Mailserver nicht mit derselben Achseneinteilung. Methodik darf geteilt werden, Befunde nicht ineinander umgedeutet werden.

## OPNsense-/pfSense-spezifische Prüfpunkte (generisch)

Die oben beschriebene Methodik bleibt produktunabhängig; bei OPNsense/pfSense werden zusätzlich folgende Flächen mit denselben Beweisregeln gelesen:

- **config.xml** — die gepflegte Konfiguration und damit die Absicht. Filterregeln, Aliase, NAT-Regeln, Interface-Zuordnung und Systemeinstellungen werden hier gelesen. Die Datei ist nie alleiniger Beleg für Wirksamkeit; sie wird gegen Laufzeit und Außenwirkung gehalten.
- **pf** — der effektive Paketfilter. Regeln werden mit Reihenfolge, Zustandsverhalten und Gegenrichtung betrachtet; die Laufzeitansicht ist der Beleg, nicht die Oberfläche. Ein „gesetzter" Filter ist erst nach provoziertem Ereignis und Zählerdelta belegt.
- **Aliase** — Sammelbegriffe für Adressen, Netzwerke und Ports. Leere, ungenutzte oder widersprüchliche Aliase sind ein Hygiene-Befund; ein Aliasname allein bedeutet weder „offen" noch „zu". Die tatsächliche Auflösung wird in der Laufzeit geprüft.
- **NAT** — Ziel- und Quellübersetzung (Port-Forward, 1:1, Outbound). Eine Übersetzung ist keine Freigabe: Die Kette Weiterleitung → Filter → Zieladresse → Lauscher → Dienst → Authentifizierung wird vollständig verfolgt. Separate Adressfamilien und die implizite Outbound-Regel werden getrennt ausgewiesen.
- **Schnittstellen und Zonen** — LAN, WAN, OPT und VLANs sind logische Trennungen; die Zugehörigkeit wird an der Laufzeit geprüft, nicht am Namen. Eine Ausnahme bei der Umleitung ist ein eigener Befund.
- **Verwaltungsfläche** — Erreichbarkeit der Admin-Oberfläche von außen und über einen möglichen umgekehrten Proxy gegenprüfen; Zertifikate und ACME-Verwaltung werden wie jeder exponierte Dienst behandelt. Vor dem Schließen eines Zugangs wird der enge Ersatzzugang gebaut.

Alle Angaben sind Platzhalter ohne echte Werte: keine Hostnamen, IPs, Ports, Tokens oder UUIDs. Jede Aussage nennt Fundstelle und Messung; „gesetzt" ist nicht „gewirkt".

## Grundregel: Erheben und Umsetzen sind zwei Aufträge

Ein Audit liest. Es ändert nichts, startet nichts neu, schaltet nichts frei. Es erhebt, bewertet und liefert Anforderungen als Text. Schreibende Maßnahmen sind während der Erhebung unzulässig, auch wenn sie eindeutig erscheinen.

Umsetzung erfolgt nur auf einen ausdrücklichen, nachgelagerten Auftrag. Dabei gilt eine Berechtigungsgrenze als Voreinstellung, nicht als absolutes Verbot: Was der Auftrag ausdrücklich nennt, ist beauftragt und wird umgesetzt — mit Sicherung, Trockenlauf und Verifikation. Was nicht genannt ist, bleibt beim Betreiber. Im Zweifel wird nachgefragt statt die Grenze auszudehnen. Eine Ablehnung mit Verweis auf die Grenze ist falsch, wo ein klarer Auftrag vorliegt; eine stillschweigende Ausweitung ist ebenso falsch.

## Beweiskette: Behauptungen brauchen Herkunft

Drei Ebenen sind zu unterscheiden und getrennt zu erheben, weil sie auseinanderfallen können:

1. **Konfiguration** — die Absicht, deaktivierte Objekte, Aliase, Kommentare.
2. **Laufzeit** — der effektive Regel- und Bindungszustand, inklusive Systemregeln und Reihenfolge.
3. **Außenwirkung** — das, was von außerhalb tatsächlich beobachtbar ist.

Regeln, die gelten:

- Keine Zahl ohne Quelle. Jede Aussage nennt die Fundstelle; Schätzungen werden als Schätzungen markiert.
- Konfiguration und Laufzeit werden beide gelesen. Eine gepflegte Oberfläche ist kein Beleg für Wirksamkeit.
- **Exposition wird ausschließlich von außen gemessen**, über mehrere unabhängige Netze. Erreichbarkeit vom Zielhost oder aus demselben Netz ist kein Beleg. Zeitüberschreitung bedeutet gefiltert, erfolgreiche Verbindung bedeutet offen; zu wenige Messpunkte sind keine Messung. Antworten eines Ratenlimits sind keine Messwerte, sondern ein Hinweis, die betroffenen Objekte mit Pause erneut zu prüfen.
- **Zähler sind erst Evidenz, wenn sie bewegt werden können.** Ein Zähler, der eine Schutzfunktion belegen soll, muss durch Auslösen genau dieser Funktion steigen. Bleibt er stehen, misst er etwas anderes; die Erzählung ist dann ein Zirkelschluss. Ein niedriger Stand ist kein Wirksamkeitsbeweis.
- Absenz-Behauptungen („hat kein X") werden direkt gegen die Laufzeit geprüft, nicht aus einer Datei abgeleitet, in der ein Feld fehlt.
- Eine misslungene Gegenprobe ist kein Widerlegungsbeweis: Zuerst wird am Fundort der anderen Messung nachgemessen. Erst wenn beide Stellen sauber sind, ist ein Befund entkräftet.
- Zahlen aus parallelen Bewertungen werden vor der Abgabe nachgemessen. Widersprüche werden benannt und korrigiert; stillschweigend geglättete Zahlen machen den Bericht nicht prüfbar.
- Geheimnisse in Konfiguration und Protokollen werden vor jeder Ablage redigiert. Ein Geheimnis, das in Backup-Kopien fortbesteht, ist selbst ein Befund.

## Exposition ableiten, nicht aus einer Regel schließen

Ob etwas erreichbar ist, hängt von drei voneinander unabhängigen Fragen ab: Was lauscht auf welcher Adresse? Was wird weitergeleitet? Für welche Adressfamilie gilt beides? Aussagen werden erst belastbar, wenn alle drei beantwortet sind.

- Die Kette wird bis zum **eigentlichen Dienst** verfolgt: Weiterleitung → Filter → Zieladresse → Lauscher → Portzuordnung des Dienstes → wirksame Authentifizierung. Ein offener Port ist nicht automatisch ein administrativer Zugang.
- Eine **Weiterleitungsausnahme** ist ein eigener Befund: Werden bestimmte Ports von der Umleitung ausgenommen, werden sie vom Gerät selbst bedient und laufen an der Firewall vorbei. „Die Firewall hat keine Regel dafür" bedeutet dann das Gegenteil von „zu". Beleg ist das Dienstprotokoll mit öffentlichen Quelladressen, nicht die Regelansicht.
- **IPv6 ist eine zweite Welt.** Regeln der einen Adressfamilie sagen nichts über die andere aus. Jede Aussage „Port ist zu" ist ohne beide Familien unvollständig.
- Vor der Bewertung wird die **vorgelagerte Ebene** geklärt. Leitet ein übergeordnetes Gerät den Verkehr um, greifen Regeln, die auf die öffentliche Adresse matchen, nie oder ungewollt. Wird der gesamte Verkehr auf ein einziges Gerät umgeleitet, ist dieses ein zentraler Punkt für Sicherheit und Verfügbarkeit.
- Ein Lauscher auf allen Adressen und ein Lauscher auf einer einzelnen Adresse sind verschieden zu bewerten; die Bindung wird anhand der tatsächlichen Laufzeit geprüft, nicht anhand der Konfigurationsdatei.
- Ein Verwaltungszugang, der über einen umgekehrten Proxy erreichbar bleibt, ist auch dann offen, wenn der direkte Port gefiltert ist. Beide Wege werden geprüft, auch in die Gegenrichtung nach dem Schließen.

## Vier Bewertungsachsen, überschneidungsfrei

Die Achsen werden so geschnitten, dass jeder Befund genau einmal gezählt wird:

1. **Perimetrie, Regelwerk und Adressumsetzung** — Reihenfolge, Quell- und Zielbreite, Zustandsgrenzen, Hygiene von Sammelbegriffen, Protokollierung, tote Regeln.
2. **VPN und Segmentierung** — Peers, erlaubte Netze, geteilte Geheimnisse, Interface-Regeln, Vertrauenszonen.
3. **Host-Härtung** — Verwaltungsoberflächen, Fernzugang, Benutzer und Rechte, Namensauflösung, Dienste, Aktualisierungen, Sicherung.
4. **Exponierte Dienste, Edge und Betrieb** — umgekehrte Proxy-Ziele, TLS und Header, Geheimnisse, Hochverfügbarkeit, Überwachung.

Vorgehen: Zuerst eine **einzige Evidenzdatei** mit allen Messwerten, Feldpfaden und Rohausgaben. Danach werden die Achsen parallel an Subagenten delegiert. Jeder Subagent liest ausschließlich die Evidenz; ihm ist untersagt, eigene Zugänge zu suchen oder Werte zu erfinden. Die Deutungshoheit, die Schweregrade und der Score bleiben bei der steuernden Instanz. Widersprüche zwischen Achsen werden vor der Abgabe selbst aufgelöst.

## Deduplizierung und Score

- Ein gemeinsames Register mit durchlaufenden Befund-IDs und einer Spalte für die ursprünglichen Achsen-IDs. Die Achsendokumente bleiben als Detailtiefe erhalten.
- Bei Mehrfachfund wird **der härteste Schweregrad** behalten, nicht der des zuerst gefundenen; die Belege der verworfenen Fassungen werden angehängt, damit keine Messung verloren geht.
- Der **Score wird aus den Zählern der Schweregrade berechnet**, nicht aus einer Stimmung. Gewichte und Formel gehören in den Bericht und an eine zentrale Stelle im Generator. Eine Zahl aus einem anderen Schema ist nicht mit einem früheren Bericht vergleichbar; das wird ausdrücklich gesagt.
- Sättigt ein lineares Abzugsschema bei vielen Befunden, wird stattdessen der Mittelwert der Achsenbewertungen verwendet und die Abweichung begründet.
- Nachträglich behobene Befunde bekommen einen Status mit Datum und Gegenprobe. Die Bewertung bleibt der Erhebungsstand; beides wird nebeneinander ausgewiesen, statt eine Note nachzuziehen.

## Bericht

Der Bericht liegt als versionierbare Quelle und als für die Zielgruppe geeignetes Artefakt vor. Pflichtinhalte:

- **Methode und Abgrenzung**: was geprüft wurde und was ausdrücklich nicht.
- Kernbefund in Prosa, Score, Zähler je Schweregrad, priorisierte Roadmap in Stufen.
- **Ein expliziter Abschnitt „Was gut ist"** — ein reines Mängelverzeichnis ist unvollständig.
- Korrekturen eigener Fehldiagnosen erscheinen als klar markierter Korrekturblock mit dem echten Befund; die widerlegte Hypothese bleibt stehen. Stille Ersetzungen zerstören die Nachvollziehbarkeit.
- Zahlen werden aus dem Lauf des Generators übernommen, nicht aus dem Gedächtnis einzelner Zeilen. Nach einer Änderung wird gezählt statt aus einer Kopfzahl fortgeschrieben.

Darstellung ist neutral und transportierbar: keine personenspezifischen Farbschemata, Lieferformate oder frontendspezifischen Ausgabezeilen. Die Form richtet sich nach dem Empfänger; im Zweifel wird nachgefragt. Wird der Bericht im Gespräch gelesen, genügt eine kompakte Bewertung mit vollständigen hohen Schweregraden und Einzeilern für den Rest — ein vollständiger Langtext bricht die Antwort ab.

## Änderungen: Trockenlauf, Sicherung, Validierung, Gesundheit, Rückweg

0. **Trockenlauf zuerst.** Das Änderungsvorhaben wird als Liste „Objekt · Feld · alt → neu" ausgegeben, ohne zu schreiben. Diese Ausgabe ist der Beleg, dass nur das Beauftragte berührt wird.
1. **Sicherung vor dem Schreiben** — betroffene Objekte mit Zeitstempel kopieren, Prüfsumme vor und nach dem Kopieren vergleichen.
2. **Erzeugte Dateien nicht von Hand editieren.** Sie werden bei der nächsten Generierung überschrieben. Update-feste Wege sind die gepflegte Konfiguration, geplante Aufgaben oder eigene Skripte an vorgesehenen Stellen.
3. **Validieren vor dem Anwenden** — die Syntax- oder Konfigurationsprüfung des betroffenen Dienstes muss erfolgreich sein.
4. **Danach Gesundheit prüfen**, nicht nur den geänderten Dienst: Erreichbarkeit, Bindungen sowie Regel-, Adressumsetzungs- und Peer-Zahlen gegen die Sicherung.
5. **Rückabwicklung dokumentieren** — exakte Schritte zurück und der Hinweis, was eine vollständige Wiederherstellung sonst noch mit zurücksetzt.
6. **Alte Zustände berücksichtigen.** Bestehende Verbindungen behalten ihre alte Übersetzung und können eine Korrektur scheinbar wirkungslos machen; nach dem Löschen wird gegen den erwarteten Zielzustand geprüft.
7. **Ersatzweg vor dem Schließen bauen.** Wer einen pauschalen Zugang entfernt, muss den engen Ersatzzugang in derselben Änderung mitbauen; sonst ist die Änderung unvollständig, auch wenn sie technisch aufgeht.
8. **Bei Nebeneffekten differenzieren statt zählen.** Eine gestiegene Regelzahl kann eine Verschärfung oder harmlose Expansion sein; bewertet werden nur die hinzugekommenen Zeilen.

## Wiederholungsaudit: neu erheben, nicht neu rendern

Ein erneuter Auftrag ist ein Erhebungsauftrag. Der alte Bericht mit neuem Datum ist die falsche Abkürzung; zwischen zwei Läufen ändern sich Objekte, Zähler und Zustände, und genau diese Deltas sind der Wert. Zeitabstand prüfen, schlanken Snapshot ziehen, gegen den Vorstand differenzieren, geänderte Sammelbegriffe beachten, Kennzahlen mitziehen und ausdrücklich benennen, was sich nicht geändert hat. Ohne frischen Beleg lautet der Status „offen, nicht nachgeprüft", nicht „erledigt".

## Grundsätze

- „Deaktiviert", „vorhanden aber wirkungslos" und „nicht vorhanden" sind drei verschiedene Befunde mit drei verschiedenen Maßnahmen.
- Ein Standard-Deny ist kein Befund; das Fehlen von Begrenzungen und ungetrennte Vertrauenszonen schon.
- Widersprüche im Bericht werden nebeneinandergestellt und benannt, nicht geglättet.
- Keine Zahl, kein Produktname und kein Befund ohne Messung oder Quelle.
