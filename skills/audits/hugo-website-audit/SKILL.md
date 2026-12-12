---
name: hugo-website-audit
description: "Website-Auditmethodik für Hugo-Projekte: messen, inventarisieren, belegen, subagentenweise bewerten, berichten und fixen ohne Livegang."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [audit, website, hugo, methodology, evidence, reporting, performance, seo]
---

# Hugo-Website-Audit: Beweisführung und Berichterstattung

Gegenstand sind eine oder mehrere Produktivseiten zusammen mit ihrem Quellrepository: Ist-Zustand, technische und inhaltliche Mängel, Behebungsplan und anschließende Fix-Phase. Kern ist die **Beweiskette**: zuerst messen, dann delegieren, dann bewerten. Ein Befund ohne Messwert, Header oder Dateistelle gehört nicht in den Bericht.

Abgrenzung: Reine Sicherheitsprüfung, reine Gestaltungskonventionen oder ein Repository ohne Live-Bezug haben eigene Vorgehen. Diese Methodik ist produktunabhängig; Domains, Produktnamen, Skriptpfade und interne Spiegelrezepte sind nicht Teil davon.

## Hugo-spezifische Prüfpunkte (generisch)

Die Methodik bleibt quellen- und produktunabhängig; für ein Hugo-Projekt werden zusätzlich diese Orte mit denselben Beweisregeln gelesen:

- **content/** — Inhalte und Frontmatter. Metadaten, Sprachvarianten und Referenzen werden gegen die tatsächlich gerenderten Seiten geprüft; ein leerer Ordner ist kein Befund, eine verwaiste Seite oder ein Draft im Build schon.
- **layouts/** — Templates, Partials und Shortcodes. Eine Änderung wirkt erst, wenn der Build sie übernimmt; Partials werden gegen alle Aufrufstellen geprüft, nicht nur gegen eine Seite.
- **static/** — unverarbeitete Assets. Dateien werden unverändert ausgeliefert; Größe, Bildabmessungen und Cache-Header werden am Live-Host gemessen, nicht aus dem Repository geschätzt.
- **public/** — generiertes Ausgabeverzeichnis und damit Artefakt. Es wird nicht von Hand editiert; manuelle Edits verschwinden beim nächsten Build. Vor der Abgabe wird geprüft, ob das Artefakt zum geprüften Quellstand passt.
- **`hugo --minify --panicOnWarning`** — der Build muss ohne Warnungen und ohne unterdrückte Fehler laufen; das Protokoll wird als Beleg abgelegt. Eine grüne Baustrecke allein ist kein Nachweis für die Live-Wirkung.
- **linkcheck** — interne und externe Links werden nach dem Build gegen die generierte Site geprüft. Tote Ziele sind Befunde mit Fundstelle; Weiterleitungen und Anker werden separat ausgewiesen. „Nicht messbar" bleibt zulässig.

Keine internen Repositories, Domains, Skriptpfade oder echten Werte in Befunden — nur Pfadmuster, Messwerte und Quellen.

## 1. Baseline messen, nie aus dem Erinnerungswert

Zu Beginn werden für jede Seite Header, Weiterleitungen, Auflösung, Robotik, Sitemap-Umfang und Zertifikatsdaten erhoben. Wurzel- und Unterdomäne sowie unverschlüsselter und verschlüsselter Zugang getrennt betrachten: Eine Variante kann unauflösbar sein, während die andere läuft. Ein Auflösungsfehler ist ein Befund, kein Messfehler.

## 2. Vollständig crawlen und als Inventar ablegen

Alle URLs aus der Sitemap werden abgerufen, die **unkomprimierten** Antwortkörper gespeichert (sonst sind alle Byte-Vergleiche falsch), pro Seite Status und Header erfasst und danach alle referenzierten Ressourcen mit Größe und Cache-Control nachgeladen. Ergebnis ist ein Inventar mit absoluten Pfaden — die einzige Datenbasis für alle weiteren Schritte. Ohne diesen Schritt misst jede parallele Bewertung dasselbe erneut.

## 3. Repository spiegeln und Integrität prüfen

Ist ein direkter Zugang nicht möglich, wird das Repository über eine verfügbare Schnittstelle gespiegelt. **Jede Datei wird über eine Inhaltsprüfsumme gegen den Baum verifiziert**, nicht nur über ihren Namen. Der Spiegel enthält typischerweise nur Textdateien: Fehlt im lokalen Build ein Bild oder eine andere Binärdatei, ist das ein Artefakt des Spiegels und kein Seitenfehler. Die Datei wird über HTTP vom Live-Host geholt und gegen den Baum geprüft, bevor etwas gemeldet wird.

Abweichungen um ein oder zwei Zeilenenden sind inhaltlich gleich und kein Befund — aber auch kein Beweis für Vollständigkeit. Ein Spiegel ist niemals die Wahrheit über die Live-Seite.

## 4. Behauptungen quantifizieren

Jede Aussage der Form „zu groß, zu langsam, unnötig" braucht eine messbare Größe:

| Behauptung | Messung |
|---|---|
| Bild zu schwer | Original laden, neu kodieren, Byte-Differenz und Faktor bestimmen |
| Stildatei ungenutzt | Klassentokens der Seite gegen die Regeln der Stildatei zählen |
| Zwei Seiten teilen Code | Prüfsummen aller Dateien beider Bäume, Schnittmenge zählen |
| Blockierende Ressourcen | Skript- und Stil-Referenzen im Kopfbereich zählen, extern gegen intern |
| Bilder erzwingen Sprünge | Bilder ohne Abmessungen, Größenhinweise oder Ladehinweis zählen |

„Nicht messbar" ist eine zulässige und erwünschte Antwort. Erfundene Bewertungsscores oder geschätzte Kennzahlen machen den gesamten Bericht unglaubwürdig. Zahlen aus fremden Analysen werden nachgerechnet, weil sie methodisch zu hoch liegen können; Selektoren werden gegen **alle** Quellen geprüft, nicht nur gegen gerendertes Markup.

## 5. Ein Briefing für alle Subagenten

Die Bewertung wird auf vier Achsen parallelisiert: Technik/Leistung, Inhalt/Suche/Barrierefreiheit, Sicherheit/Recht, Code/Repository/Baustrecke. Jedes Kind schreibt genau eine Befunddatei und sonst nichts.

Vorher entsteht **ein Briefing**, das in jeden Kontext gegeben wird. Es enthält:

1. absolute Pfade zu Inventar, Seitenkörpern und Repository,
2. die bereits gemessenen Tatsachen als zitierfähige Liste,
3. das JSON-Zielschema und die Schweregrad-Definition,
4. die Regel: Beleg Pflicht, „nicht messbar" erlaubt, keine erfundenen Scores.

Schema (kurz): `findings[]` mit `id`, `title`, `severity`, `site`, `category`, `evidence`, `impact`, `fix`, `effort`; dazu `notes` mit höchstens fünf Zeilen für Positivbefunde. Wird ein Fakt im Briefing korrigiert, erhalten alle laufenden Kinder die Korrektur — sonst baut jedes auf einem eigenen Fehler auf. Selbstberichte der Kinder sind Behauptungen: jeder hohe Schweregrad wird einmal selbst gegenprüft.

## 6. Befunde zusammenführen

Mehrere Achsen finden dasselbe mehrfach: Cache-Verhalten in Technik, Sicherheit und Code; Sicherheitsheader in zwei Bereichen; eine fehlende Prüfstufe in beiden Baustreckenberichten. Die Zusammenführung fasst je Thema zusammen, **behält den härtesten Schweregrad** (nicht den der zuerst gefundenen Fassung) und hängt die Belege der verworfenen Fassungen an den Gewinner, damit keine Messung verloren geht.

Zwei Regeln, die sonst Löcher reißen:

- Repository-Befunde zählen in die Bewertung **jeder** Site, nicht in eine separate Kategorie, die aus den Scorecards fällt.
- Interne Befund-IDs aus `fix`-Texten brauchen ein sichtbares Gegenstück auf der Karte, sonst ist der Verweis toter Text.

## 7. Score, Status und Bericht

Der **Score wird aus den Befunden berechnet**, mit Gewicht je Schweregrad und Deckelung je Kategorie — kein von Hand gesetzter Wert. Gewichte und Formel gehören in den Bericht.

**Status je Befund**, nicht nur Schweregrad: `resolved` mit Beleg oder `open_reason` mit Begründung. Die Zuordnung erfolgt über die stabile ID, nie über einen Titel-Regelausdruck; Titel werden im Laufe von Fixes umformuliert. Eine To-do-Liste filtert konsequent auf nicht erledigte Befunde.

Zwei Kennzahlen statt einer: Der Straf-Index sättigt nach vielen Behobungen und zeigt dann gleiche Werte bei unterschiedlich offenen Befunden. Daneben steht die gewichtete **Erledigungsquote**, die nicht sättigt, weil ein offener kritischer Befund sichtbar mehr kostet als mehrere niedrige. Beide werden benannt, die Grenze des Index offengelegt.

Aufbau: Ergebnis mit Bewertungskarten je Site und Zählung; Befunde nach Schweregrad mit Beleg, Wirkung und Maßnahme; **was bereits gut ist**; Quellen im Fuß. Darstellung neutral und transportierbar — keine personenspezifischen Farbschemata, Lieferformate oder frontendspezifischen Ausgabezeilen. Auch Meta-Aussagen im Dokument altern: nach einem Deploy stehen dort sonst noch Sätze wie „nichts veröffentlicht", die der eigenen Erfolgsmeldung widersprechen.

## 8. Browser-Verifikation vor Abgabe

Bericht im echten Tab laden, ganzseitig und bei schmaler Breite prüfen. Typische Fehler, die nur so auffallen:

- Stiländerungen erst nach **cache-freiem Neuladen im selben Tab** bewerten; ein neuer Tab kann eine alte Stildatei liefern und einen korrekten Fix als wirkungslos zeigen. Die erwartete Regel im berechneten Stil gegenprüfen.
- Horizontales Überlaufen durch lange Pfade: mit `scrollWidth` gegen `clientWidth` prüfen und die verursachenden Elemente finden; Tabellen dürfen scrollen, der Rest nicht. Unter geringer Breite werden Datentabellen zu gestapelten Karten, nicht in einen Scroll-Wrapper gezwängt; Spaltenköpfe werden als Beschriftung in die Zellen übernommen.
- Codeblöcke mit langen Zeilen umbrechen lassen und im berechneten Stil prüfen, nicht nur im Screenshot.
- Zahlen aus Bildanalyse oder Texterkennung nie als Beleg zitieren; Werte aus dem Dokumentenmodell nehmen.
- Interaktion und reduzierte Bewegung direkt im Browser prüfen: Zustände aktiv setzen, Emulationen setzen, Tastaturereignisse vollständig auslösen und nach dem Umschalten warten. Ein vermuteter Fehler ist oft ein Messartefakt der Testumgebung.

## 9. Fix-Phase ohne Livegang

Regeln vorab:

- **Vor jedem Edit die vollständige Änderungsliste nennen und freigeben lassen.** Vorschläge als Pakete annehmen; erst nach ausdrücklicher Auswahl Dateien anfassen. „Weiter" oder eine lesende Prüfung ist keine Freigabe, eine unbeantwortete Anfrage ebenso wenig. Ist der Auftrag dagegen eine eng begrenzte, ausdrückliche Änderung, liegt die Freigabe im Auftrag selbst. Fordert der Auftrag ein Konzept, werden nur Mechanik, Abwägungen und Rückfälle geliefert.
- **Nur das sagen, was der Auftrag nennt.** Nicht genannte Stufen bleiben unangetastet und werden am Ende ausdrücklich als nicht gemacht benannt.
- **Arbeitskopie, kein Push, kein Deploy.** Ein Testbranch ist eine eigene Freigabe. Vor einem Commit wird der Unterschied auf Geheimnis-Muster geprüft; Zugangsdaten werden aus Ausgaben maskiert.
- **Dokumentation und rechtliche Texte mitziehen**, sobald sie den alten Zustand als Tatsache beschreiben. Jede neue Verhaltensaussage wird am Laufsystem belegt, bevor sie geschrieben wird.
- **Vor jeder Stufe einen Ist-Abgleich fahren:** frühere Fixes haben Befunde miterledigt. Ergebnis in drei Listen: erledigt, offen, entfallen. „Entfallen" ist eine eigene Kategorie, kein Synonym für offen.
- **Berichte nach jeder Fix-Stufe neu erzeugen.** Alt generierte Artefakte führen erledigte Befunde weiter als offen. Vor dem Neugenerieren prüfen, welche Befunddatei die Generatoren tatsächlich lesen.
- **Rückfall-Sperren mitliefern:** Regeln dorthin schreiben, wo sie beim nächsten Mal gelesen werden — Beitragsregeln und eine Kapselung der korrekten Build-Reihenfolge.

## 10. Nach dem Deploy gegen die echte Site prüfen

Eine grüne Baustrecke ist kein Nachweis, dass die Seite das Neue ausliefert; dazwischen liegen Container-Build, Fernkonfiguration und Cache. Nach jedem Deploy wird jede zugesagte Änderung einzeln gegen die Produktions-URL geprüft und je Site tabellarisch berichtet. Dazu im Browser interaktiv klicken und Sicherheitsrichtlinien-Verstöße mitschreiben.

Eine nicht gefundene Route kann je Site korrekt sein: Erwartungen werden je Site formuliert, nicht global. Vier Zustände bleiben getrennt benannt: geändert, committet, deployt, live verifiziert. Ein fehlgeschlagener Deploy bei grüner Baustrecke ist ein normaler Infrastrukturfehler und wird als Aufgabe an den Betreiber berichtet, nicht als „fertig".

## Grundsätze

- Kein Befund ohne Messwert oder Fundstelle; keine Zahl ohne Quelle.
- „Nicht messbar" ist besser als ein erfundener Score.
- Ein Fix, der nur Kommentare ändert, ist kein Fix — wirksame Werte werden alt gegen neu verglichen.
- Lokal erledigt ist nicht remote erledigt; der Abstand zum Repo ist ein offener Punkt, bis er geprüft ist.
- Erfundene oder übernommene Kennzahlen werden als Richtwert gekennzeichnet, nicht als exakte Tatsache ausgegeben.
