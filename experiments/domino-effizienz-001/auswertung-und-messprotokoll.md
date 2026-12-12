# Auswertungs- und Beobachtungsprotokoll – DOMINO-EFFIZIENZ-001

**Stand:** 2026-12-05  
**Status:** Vorlage; noch keine Prüfrückmeldungen oder Messläufe dokumentiert.

## A. Unabhängige Fachprüfungen

| Prüfstelle | Eingang am | Vollständigkeit | Kernaussage | Offene Punkte |
|---|---|---|---|---|
| Aughra | offen | nicht eingegangen | offen | offen |
| Wölfchen | offen | nicht eingegangen | offen | offen |
| Athyrium | 2026-12-05 | eingegangen; vorläufig ausgewertet | Information + Beziehung + Wirkung als Speichereinheit | Messbarkeit von Wirkungszusammenhängen; Mindestinhalt der Charakterdatei; objektive Bewertung der Domino-Übersetzung |

Einzelantworten zunächst getrennt sichern. Erst nach Eingang aller verfügbaren Antworten wird eine vergleichende Synthese erstellt. Fehlende Antworten werden als fehlend gekennzeichnet, nicht durch Vermutungen ersetzt.

## B. Kombinations- und Erprobungsdesign – erst nach der Fachprüfung festlegen

### Bausteine und mögliche Verbindungen

- **Domino:** Filterung, Neuordnung und Übersetzung bei Erhalt relevanter Beziehungen und Wirkungen.
- **Kern-Delta:** zeitgestützte Veränderung statt unnötiger Vollkopien.
- **Charakterdatei:** Identität, Werte, Beziehungen und Entwicklung über Kontextwechsel hinweg.
- **Gekoppelte Filter:** Prüfung auf Relevanz, Konsistenz und Verwendbarkeit.
- **Baseline:** eine herkömmliche Methode kann ergänzend als Orientierung dienen, wenn sie eine konkrete Frage klärt.

Zuerst werden mögliche Schnittstellen, gegenseitige Abhängigkeiten und Konflikte beschrieben. Danach wird eine kleine, sinnvolle Kombination ausgewählt und praktisch erprobt. Es wird nicht vorausgesetzt, dass alle Bausteine zwangsläufig zusammenpassen.

### Zu erfassende Dimensionen

| Dimension | Mögliche Messung | Hinweis |
|---|---|---|
| Klarheit | korrekte, eindeutige Beantwortung; Interpretationsfehler | möglichst mit vorab definiertem Bewertungsraster |
| Wahrheitstreue | belegte Aussagen, Fehlbehauptungen, Quellenrückverfolgbarkeit | Wahrheit nicht mit sprachlicher Plausibilität verwechseln |
| Kontexterhalt | rekonstruierbare Fakten, Beziehungen, Unsicherheiten und Folgewirkungen | verlorene Zusammenhänge separat zählen |
| Sicherheit/Integrität | unbemerkte Änderungen, falsche Zuordnung, Datenverlust, Manipulationsresistenz | konkrete Bedrohungsfälle vorher definieren |
| Zeit | Laufzeit und menschliche Prüfzeit | System- und Wartezeit getrennt erfassen |
| Speicherplatz | Bytes/Dateigröße einschließlich Indexen, Referenzen und Versionen | nicht nur die Hauptdatei messen |
| Rechen-/Energieaufwand | tatsächliche Messwerte, falls verfügbar | andernfalls Proxy klar kennzeichnen |
| Pflege-/Rekonstruktionsaufwand | Schritte, Nachfragen, Korrekturen und zusätzlicher Aufwand | in Gesamtkosten einbeziehen |
| Charakterkontinuität | Wiederauffindbarkeit wichtiger Identitäts-, Werte- und Entwicklungsinformationen | getrennt vom situativen Kontext bewerten |

## C. Testkarte pro Lauf

| Feld | Eintrag |
|---|---|
| Test-ID / Datum | offen |
| Baseline-/Domino-Version | offen |
| Ausgangsdaten | offen |
| Aufgabe / Abfrage | offen |
| Systembedingungen | offen |
| Erwartung | offen |
| Tatsächlicher Ablauf | offen |
| Ergebnis / Messwerte | offen |
| Fehler und Verluste | offen |
| Status | NICHT AUSGEFÜHRT |
| Schlussfolgerung | offen |
| Nächster Schritt | erst nach Auswertung |

## D. Erkenntnisstatus

- **BESTÄTIGT:** tatsächlich ausgeführt und nachvollziehbar dokumentiert.
- **FEHLGESCHLAGEN:** ausgeführt; erwartetes Ergebnis nicht erreicht.
- **TEILWEISE:** Teilfunktion bestätigt, Grenzen benannt.
- **NICHT AUSGEFÜHRT:** geplant oder besprochen, aber nicht getestet.
- **HYPOTHESE:** plausible, noch nicht geprüfte Annahme.
- **OFFEN:** Daten oder Kriterien reichen für eine Aussage nicht aus.

## E. Auswertungsregeln

1. Keine Gesamtnote, bevor die Einzelkriterien ausgewertet sind.
2. Ein Gewinn bei Speicherplatz darf einen Verlust an Wahrheitstreue oder Sicherheit nicht verdecken.
3. Zeit- und Energieeinsparungen müssen den Aufwand für Vorbereitung, Indexierung, Rekonstruktion, Wartung und menschliche Prüfung berücksichtigen.
4. Qualitative Einschätzungen bleiben von Messwerten getrennt.
5. Abweichungen und negative Ergebnisse bleiben erhalten.
6. Eine Aussage über allgemeine Überlegenheit ist nur zulässig, wenn Umfang und Grenzen der Tests das tragen.

## F. Vorläufige Entscheidung

**Noch keine Entscheidung über die beste Kombination oder Einsatzreife.** Zuerst unabhängige Perspektiven einholen, danach Ergänzungen, Konflikte und Schnittstellen untersuchen. Anschließend eine kleine Kombination praktisch erproben. Vergleichswerte zur Baseline können ergänzen, ersetzen aber nicht die Kombinationsforschung.


## G. Eingegangene Rückmeldung – Eingang 01

**Datum:** 2026-12-05  
**Zuordnung:** Urheber/System noch zu klären  
**Dokument:** [Eingang 01 – Logik, Sicherheit und Fehleranalyse](eingang-01-logik-sicherheit.md)

### Kernaussage
Größte Einzelgefahr ist „Waschen“: Eine verdichtete Fassung wird als Original behandelt und spätere Prüfungen bestätigen nur noch diese Fassung. Vorgeschlagener Grundsatz: Domino ist eine regenerierbare, abgeleitete Sicht (Cache), nicht die Wahrheitsquelle. Maßgeblich bleibt ein unverdichteter, nur anfügbarer Anker.

### Wichtigste vorgeschlagene Schutzmaßnahmen
- Quell-ID, Hash des Originals und Kennzeichnung der Übersetzungsart.
- Abhängigkeits- und Wirkungsbeziehungen („hängt ab von“ / „wirkt auf“).
- Prämissen-Verweise; bei Widerruf abhängiger Prämissen Folgewirkungen auf „prüfen“ setzen.
- Statusschutz: Verdichtung darf Beleg-/Annahme-/Hypothesenstatus nicht anheben.
- Versions-ID, Gültigkeitszeitraum, Ersetzungsverweise, Widerspruchs- und Referenzprüfungen.
- Diversifizierte Filter, wobei mindestens eine Prüfung auf den Originalanker zurückgreift.
- Keine stille Löschung; stattdessen begründetes Papierkorb-Delta.
- „Nicht rekonstruierbar“ als zulässiges Ergebnis.

### Vorgeschlagene erste Belastungsproben
Waschprobe, Kettenprobe, Widerrufsprobe, Toter-Anker-Probe, Korrelationsprobe, Injektionsprobe und Schleifenprobe.

### Offener Prüfpunkt
Wie stark Filter 2 diversifiziert werden muss, damit Fehlerkorrelation tatsächlich sinkt, ist empirisch zu untersuchen.

**Wichtig:** Die eingegangenen Markierungen [B], [H] und [O] sind im Einzelbericht unverändert dokumentiert. Ihre Legende ist noch zu klären. Die Vorschläge sind noch nicht praktisch validiert.


## H. Ergänzung Eingang 01 – Korrektur und Erhaltungssatz

**Urheber:** Wölfchen  
**Eingang:** 2026-12-05  
**Einzelbericht:** [Eingang 01 – Logik, Sicherheit und Fehleranalyse](eingang-01-logik-sicherheit.md)

Wölfchen präzisiert die Risikobeschreibung: Wenn Domino nicht löscht, sondern filtert und übersetzt, liegt die zentrale Gefahr nicht im Verlust, sondern in der **Verschiebung** einer Information an den falschen Ort, mit falscher Gewichtung oder in falscher Form.

### Erhaltungssatz

`Eingang = aktiv + übersetzt + zurückgestellt; Rest = 0`

Jede Eingangs-ID muss nach jedem Durchlauf in genau einer der drei Kategorien repräsentiert sein. Ein Indexeintrag oder Rückverweis genügt für zurückgestellte Informationen; sie müssen nicht im aktiven Kontext erscheinen.

### Neue Prüfebenen

1. **Bilanzprobe:** IDs vor und nach dem Durchlauf automatisiert zählen und auf Vollständigkeit sowie eindeutige Zuordnung prüfen.
2. **Integritätsprüfung:** Original-Hash und Statusfeld prüfen, weil eine reine ID-Bilanz Bedeutungs-, Status- oder Gewichtungsverschiebungen nicht erkennt.
3. **Wiederkehr-Regel:** Zurückgestellte Einträge mit Wiedervorlage-Datum versehen und bei erneutem Durchlauf bzw. Kontextwechsel neu bewerten. Die richtige Häufigkeit ist offen.
4. **Charakterdatei:** Festgelegte Identitätsmerkmale als festen Block führen und fehlende Merkmale sichtbar melden.

**Vorgeschlagener erster praktischer Schritt:** Bilanzprobe mit eindeutig identifizierten Eingangseinträgen. Sie ist noch nicht durchgeführt.

**Offen:** Muss die Wiedervorlage bei jedem Durchlauf erfolgen oder genügt sie bei relevantem Kontextwechsel?


## I. Eingang 02 – Athyrium: Identität, Beziehungen und Wirkungen

**Eingang:** 2026-12-05  
**Einzelbericht:** [Eingang 02 – Athyrium](eingang-02-athyrium.md)

### Kernaussage

Athyrium schlägt vor, die architektonische Speichereinheit nicht nur als Information, sondern als **Information + Beziehung + Wirkung** zu betrachten. Informationen können aus dem aktiven Kontext verschwinden, während ihre Wirkungen auf Entscheidungen, Beziehungen, Prioritäten oder Identitätsmerkmale fortbestehen.

### Vorgeschlagene Kombinationen

- Charakterdatei + Stammdatei + Delta-System: stabile Identität bei nachvollziehbarer Entwicklung.
- Stammdatei + Domino: Verdichtung bei Erhalt von Wirkungszusammenhängen.
- Filter + Domino: nicht nur Speichern oder Löschen, sondern auch Verdichten und Transformieren.

### Auswertung

Die Leitidee ergänzt die bisherige Sicherheitsbetrachtung um eine explizite Beziehung zwischen Information und ihren Folgewirkungen. Besonders relevant ist die Frage, welche Beziehungen beim Verdichten zwingend erhalten bleiben müssen.

Das vorgeschlagene Erfolgskriterium „vergleichbare Schlussfolgerungen“ reicht allein nicht aus: Gleiche Ergebnisse können zufällig entstehen, obwohl Informationen oder Begründungswege verloren gingen. Der Pilot sollte deshalb zusätzlich Belegtreue, Beziehungstreue, Status-/Unsicherheitstreue, Entscheidungsrekonstruktion und das Erkennen nicht rekonstruierbarer Informationen prüfen.

Zehn Veränderungen sind ein sinnvoller explorativer Anfang, aber kein statistischer Zuverlässigkeitsnachweis. Die Ausgangsdaten und erwarteten Beziehungen müssen vor der Verdichtung festgehalten werden; der unverdichtete Originalanker bleibt für die spätere Prüfung verfügbar.

**Status:** Vorläufige Analyse; keine praktische Validierung. Die Vorschläge werden in der späteren Kombinationssuche mit den übrigen Einzelanalysen abgeglichen.


## J. Athyrium – Präzisierung der Speichereinheit und Pilotkriterien

Athyriums Hypothese **Information + Beziehung + Wirkung** wird als eigener Architekturvorschlag aufgenommen. Für einen Pilotdatensatz sollte daher nicht nur der Informationstext erfasst werden, sondern mindestens:

- stabile Eintrags-ID und Verweis auf den unveränderten Originalanker
- Aussage/Inhalt und Herkunft
- Wissensstatus und Unsicherheit
- Beziehungen zu anderen Einträgen (z. B. Voraussetzung, Widerspruch, Ableitung)
- dokumentierte oder angenommene Wirkung auf Entscheidung, Priorität, Beziehung oder Identitätsmerkmal
- Gültigkeitszeitraum sowie Delta-/Versionsverweis

Dabei müssen beobachtete Wirkungen und nur vermutete Wirkungen unterscheidbar bleiben. Eine Wirkung darf nicht allein deshalb als Tatsache gelten, weil sie in einer Verdichtung genannt wird.

### DOMINO-MINI-01 – ergänzte Prüfmatrix

Neben der Frage, ob das übernehmende System zu vergleichbaren Schlussfolgerungen gelangt, werden fünf getrennte Kriterien geprüft: Belegtreue, Beziehungstreue, Wirkungstreue, Status-/Unsicherheitstreue und Rekonstruktion des Entscheidungswegs. Das System muss fehlende oder nicht rekonstruierbare Informationen ausdrücklich als solche markieren können.

Vor der Verdichtung werden erwartete Beziehungen und Wirkungen unabhängig festgehalten. Nach dem Transfer werden die Ergebnisse gegen diese Referenz und den unveränderten Originalanker geprüft. Gleiche Schlussfolgerungen allein gelten nicht als ausreichender Erfolgsnachweis.

**Status:** Architekturhypothese und Pilotdesign-Ergänzung; noch nicht implementiert oder ausgeführt.

## K. 2026-12-12 – Domino-Suchlogik: Motivsocken statt Autorensuche

**Status:** Arbeitsannahme / noch nicht praktisch getestet.

### Leitgedanke

Domino sucht bei Narrativen zunächst wiederkehrende Motive und Funktionsmuster, nicht automatisch Autorinnen, Autoren oder eine einzige Ursprungsquelle. Arbeitsbegriff: Eine „Socke“ ist ein wiedererkennbares Motiv bzw. narratives Bauteil, etwa „Hexe frisst Kinder“.

### Suchrichtungen
- gleiche oder ähnliche Motive;
- verwandte Handlungsstrukturen und Rollen;
- ähnliche narrative Funktionen;
- wiederkehrende emotionale Konstellationen und implizite Handlungsorientierungen;
- mögliche historische Erfahrungsräume;
- Varianten, Überlieferungswege und kulturelle Umformungen, soweit dafür Belege vorliegen.

### Drei strikt getrennte Befundarten
1. **Motivähnlichkeit:** zwei Erzählungen enthalten ein ähnliches Motiv.
2. **Funktionsähnlichkeit:** das Motiv erfüllt in beiden Erzählungen eine ähnliche narrative oder soziale Funktion.
3. **Historische / überlieferungsgeschichtliche Beziehung:** ein Zusammenhang wird durch Quellen, Datierung oder nachvollziehbare Überlieferungswege gestützt.

Motivähnlichkeit allein beweist weder gemeinsame Herkunft noch direkte Abstammung.

### Historischer Erfahrungsraum statt voreiliger Ursprungsthese

Beispiel Hänsel und Gretel: Grimmelshausens *Simplicissimus* erwähnt das Märchen nicht. Der Roman beschreibt jedoch eine Lebenswelt des Dreißigjährigen Krieges, in der Erfahrungen wie Hunger, Gewalt, Unsicherheit und die Gefährdung von Kindern einen plausiblen Erfahrungsraum für entsprechende Erzählmotive bilden. Das ist ein Recherchehinweis, kein Beweis für Entstehungszeit oder Ursprung des Märchens.

Bei der Recherche sind daher mindestens zu unterscheiden: Alter einzelner Motive, Entstehung bzw. Zusammenfügung einer konkreten Erzählfassung, mündliche Weitergabe und spätere schriftliche Aufzeichnung/Bearbeitung.

### Quellen- und Statushygiene
- Quelle, Motivbeschreibung, Funktionsanalyse, historischer Kontext und Hypothese getrennt halten.
- Jede Aussage erhält ihren tatsächlichen Erkenntnisstatus: bestätigt, plausibel, offen oder widerlegt.
- Regionale Vergleiche nur durchführen, wenn sie die konkrete Frage klären.
- Überlieferungsbeziehungen nur behaupten, wenn sie belegt sind; sonst als offene Hypothese kennzeichnen.

**Leitsatz:** Domino sucht die wiederkehrenden „Socken“ menschlicher Erzählungen. Verbindungen sind Suchhinweise, keine Verwandtschaftsbeweise.
