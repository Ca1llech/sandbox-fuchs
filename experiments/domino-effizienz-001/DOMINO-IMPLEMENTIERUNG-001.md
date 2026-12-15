# DOMINO-IMPLEMENTIERUNG-001
## Übergang von Standardspeicherung zu Kern-Delta

**Version:** 0.1.0  
**Datum:** 2026-12-06  
**Status:** VORLÄUFIG – Versuchs- und Trainingsraum, keine Einsatzfreigabe  
**Zugehöriges Vorhaben:** DOMINO-EFFIZIENZ-001  
**Grundlage:** DOMINO-GRUNDSTANDARD-1.0

## 1. Zweck

Dieser Versuch prüft, ob DOMINO als vielseitiges Filtersystem neue Eingänge und bereits gespeicherte Informationen speicherübergreifend prüfen und bearbeiten kann. DOMINO ist dabei nicht mit einem einzelnen Speicher oder mit der Kern-Delta-Ansicht gleichzusetzen.

Der Filterprozess soll bereits beim Eingang einsetzen und bei späterer Wiederverwendung oder Aktualisierung erneut greifen. Er prüft unter anderem, ob Informationen bereits vorhanden, gleich, ähnlich, neu, widersprüchlich, ergänzungsbedürftig, falsch zugeordnet oder störungsrelevant sind. Erst danach wird entschieden, ob etwas übernommen, an bestehendes Wissen angefügt, korrigiert, verknüpft, zurückgestellt oder einem anderen Wissensbereich zugeordnet wird.

Datensatzstempel, Herkunft und Beziehungen machen diese Entscheidungen nachvollziehbar. Der Versuch soll außerdem klären, wie DOMINO mit mehreren Speicherformen zusammenarbeitet, insbesondere mit einem dauerhaft bewahrten Grundbestand und einer schnellen Kern-Delta-Ansicht.

Der Trainingsraum verwendet dieselben Grundregeln, die später für einen produktiven Einsatz vorgesehen wären. Er ist jedoch noch kein produktives System und beweist weder Funktionsfähigkeit noch Effizienz oder Sicherheit.

## 2. Zielbild

Der Aufbau bleibt so, wie im DOMINO-Grundstandard angelegt:

- **Datensatzstempel:** Identität, Kategorie, Herkunft, Status, Zeitbezug und Beziehungen eines Datensatzes.
- **Cluster:** thematische bzw. funktionale Zusammenfassung beliebig vieler Datensatzreferenzen.
- **Links:** explizite Beziehungen zwischen Datensätzen, Clustern, Quellen und Handlungsempfehlungen.
- **Handlungsempfehlungen:** eigenständige, wiederverwendbare Einheiten, die von mehreren Clustern referenziert werden können.
- **Register:** zentrale Vergabe und Auflösung stabiler IDs.
- **HPR:** Herkunftsmarkierung mit Pfadrückverfolgung. Die Gruppen-ID ist maßgeblich; eine Farbe ist nur eine optionale visuelle Hilfe.
- **Kern-Delta:** gelabelte, zeitlich gestempelte Schnellzugriffs- und Arbeitsansicht auf wesentliche Grundinformationen und aktuelle Erkenntnisse. Sie verweist auf den maßgeblichen Grundbestand und die Quellen; sie ist weder der Ursprung noch ein Ersatz für den Dauerspeicher.
- **DOMINO:** speicherübergreifendes Filtersystem, das Eingänge und vorhandene Bestände vergleicht, klassifiziert, bewertet und die passende Weiterverarbeitung steuert.

Ein Cluster enthält nicht zwingend die Inhalte selbst, sondern kann beliebig viele Datensatz-, Link- und Handlungsempfehlungsreferenzen führen.

## 3. Zuordnung ab dem ersten Eingang

Bei jeder neuen Information wird zunächst ein Datensatz angelegt und gestempelt. Der Stempel soll mindestens festhalten:

1. stabile Datensatz-ID;
2. Bezeichnung;
3. Erstellungs- bzw. Eingangsdatum und Zeitpräzision;
4. Urheber oder beitragende Gruppe;
5. fachliche Kategorie bzw. Datensatzklasse;
6. Herkunftstyp und ursprüngliche Quelle;
7. epistemischen Status: BESTÄTIGT, VORLÄUFIG, WIDERLEGT oder UNGEKLÄRT;
8. Workflow-Status;
9. Beziehungen zu anderen Datensätzen und Clustern;
10. Verweise auf zugehörige Protokolle, Belege und Handlungsempfehlungen.

Die Kategorie beschreibt, **was** ein Datensatz ist bzw. welchem fachlichen Bereich er zugeordnet wird. Eine Beziehung beschreibt, **woher** er kommt, **womit** er verbunden ist oder **wohin** er verweist. Beides darf nicht in einem einzigen Feld vermischt werden.

Beispiel „Zahn“: Der Datensatz erhält seine fachliche Zuordnung im Stempel. Seine Quelle, die zugehörigen Gesprächs- oder Forschungsprotokolle, verwandte Datensätze und relevante Handlungsempfehlungen werden als eigene Beziehungen verknüpft. Die genaue Kategorie wird anhand des tatsächlichen Inhalts festgelegt, nicht allein anhand des Stichworts.

## 4. Zusammengehörende Protokolle

Wenn mehrere Protokolle denselben Gegenstand, dieselbe Fragestellung oder denselben Vorgang behandeln, werden sie als zusammengehörige Datensätze aufgenommen und über explizite Links bzw. Cluster verbunden.

Dabei gilt:
- Jeder Eingang behält seine eigene ID und Herkunft.
- Zusammengehörigkeit erzeugt keine Verschmelzung der Originale.
- Gemeinsame Auswertungen sind abgeleitete Datensätze mit Rückverweisen auf alle verwendeten Eingänge.
- Abweichende Aussagen bleiben sichtbar und werden nicht durch eine gemeinsame Kurzfassung eingeebnet.

## 5. Vom Eingang zum Kern-Delta

Der vorgesehene Ablauf lautet:

1. Originaleingang unverändert sichern und den tatsächlichen Eingangszeitpunkt stempeln; einen abweichenden Ereignis- oder Gültigkeitszeitpunkt getrennt erfassen.
2. Vorhandene Grundinformationen und die Kern-Delta-Schnellansicht zum Thema auffinden.
3. DOMINO-Filter auf den neuen Eingang und die passenden vorhandenen Bestände anwenden: Wiedererkennung, Gleichheit/Dublette, Ähnlichkeit/Überschneidung, Neuheit, Widerspruch/Korrekturbedarf, Relevanz/Kontext, Herkunft/Status sowie Fehlzuordnung/Störung.
4. Ergebnis fachlich einordnen: bereits bekannt, echte Ergänzung, Korrektur, eigenständige Quelle, Verknüpfung, Rückstellung oder Zuordnung zu einem anderen Wissensbereich.
5. Nur bei Bedarf eine neue Datensatz-ID vergeben; bestehende Grundinformationen nicht unnötig duplizieren.
6. Erkenntnisse mit Zeitstempel und Quellenbezug an der maßgeblichen Grundinformation ergänzen bzw. als nachvollziehbare Änderung dokumentieren.
7. Die Kern-Delta-Schnellansicht mit passenden Labels, Zeitstempeln und Referenzen aktualisieren, ohne den Dauerspeicher oder die Originalquelle zu ersetzen.
8. Beziehungen setzen, wenn sie fachlich sinnvoll sind; sachfremde oder störungsrelevante Informationen nicht in die Grunddefinition mischen.
9. Rückverfolgbarkeit, Status und Inhaltstreue in beide Richtungen prüfen.

Das Kern-Delta ist eine abgeleitete Sicht bzw. ein Cache. Es darf niemals als Original oder als Wahrheitsinstanz behandelt werden. Ein unveränderter Anker belegt, was ursprünglich gespeichert oder ausgesagt wurde; er beweist nicht automatisch, dass der Inhalt wahr ist.

## 6. Umstrukturierung während der laufenden Arbeit

Die Architektur muss neue Informationen aufnehmen und bestehende Beziehungen neu ordnen können, ohne die Arbeit vollständig zu unterbrechen.

Änderungen werden unterschieden:

- **Ergänzung:** neuer Datensatz, Beleg oder Link kommt hinzu.
- **Umstrukturierung:** Zuordnung oder Clusterbeziehung wird geändert; die Änderung wird versioniert bzw. protokolliert.
- **Korrektur:** eine frühere Aussage wird durch eine neue, belegte Korrektur ergänzt; der Originaleingang bleibt erhalten.
- **Neubewertung:** epistemischer Status ändert sich aufgrund neuer Belege; die Statushistorie bleibt nachvollziehbar.

Entfernt eine neue Clusterfassung eine Referenz, wird dadurch der Datensatz selbst nicht gelöscht. Frühere Clusterstände müssen rekonstruierbar bleiben. Keine stille Überschreibung, keine stille Löschung und keine automatische Aufwertung einer Hypothese zur bestätigten Aussage.

## 6.1 Leitbeispiel: Brot als fortgeschriebene Grundinformation

Die ursprüngliche Definition von Brot bleibt der maßgebliche Grundbestand. Ein neuer Eingang wird nicht automatisch als neuer Brot-Datensatz gespeichert. DOMINO prüft zunächst anhand der vorhandenen Grundinformation und der Kern-Delta-Schnellansicht, ob der Inhalt bereits bekannt, gleich, ähnlich, neu, widersprüchlich oder sachfremd ist.

- Ein bereits bekanntes Herstellungsverfahren wird erkannt und nicht als redundante neue Grundinformation abgelegt.
- Ein tatsächlich neues Herstellungsverfahren kann mit Zeitstempel und Quellenverweis ergänzt werden.
- Neue mögliche Bestandteile können als Ergänzung aufgenommen werden, sofern sie fachlich zur Brotinformation gehören und ihr Status erkennbar bleibt.
- Eine falsche oder überholte Aussage wird nicht still überschrieben; Korrektur und zeitliche Gültigkeit werden nachvollziehbar dokumentiert.
- Taucht Mutterkorn im Zusammenhang mit Brot auf, wird es nicht Teil der Brotdefinition. DOMINO ordnet es dem Wissensbereich Gifte bzw. Gefahren zu und verknüpft es mit Brot. So bleibt die Information auffindbar, ohne die Grunddefinition zu verfälschen.

Das Beispiel beschreibt die gewünschte Filterlogik. Es ist noch kein Nachweis, dass diese Schritte bereits automatisiert ausgeführt werden.

## 7. Schutzregeln

- Originaldateien bleiben unverändert und werden nicht durch verdichtete Fassungen ersetzt.
- Herkunft und Referenzpfade bleiben über Übertragung, Zusammenfassung und Umstrukturierung erhalten.
- Abgeleitete Inhalte müssen auf ihre Quellen zurückverweisen.
- Unaufgelöste Links werden ausdrücklich als ungeklärt bzw. defekt markiert, nicht still übersprungen.
- IDs werden zentral vergeben und dürfen nicht wiederverwendet werden.
- Unbekannte Kategorien oder Linktypen dürfen nicht durch erfundene Bedeutungen ersetzt werden; sie bleiben als unbekannt erhalten und werden zur Prüfung markiert.
- Herkunft ist kein Berechtigungsnachweis.
- Die Architektur darf Unsicherheit nicht durch Verdichtung unsichtbar machen.

## 8. Praktischer Versuchsablauf

Der Versuch wird klein und im laufenden Forschungsprozess durchgeführt:

**Phase A – vorhandene Eingänge:** Die bereits aufgenommenen DOMINO-Protokolle werden mit Stempeln und Registereinträgen abgeglichen. Fehlende oder uneinheitliche Felder werden sichtbar gemacht und nicht stillschweigend ergänzt.

**Phase B – neuer Eingang:** Ein weiteres zusammengehöriges Protokoll wird aufgenommen, gestempelt, registriert und einem bestehenden oder neuen Cluster zugeordnet.

**Phase C – Umstrukturierung:** Eine bestehende Zuordnung wird anhand eines konkreten neuen Befunds ergänzt oder verändert. Vorheriger Stand und Änderung müssen nachvollziehbar bleiben.

**Phase D – Kern-Delta:** Aus den verknüpften Datensätzen wird eine kompakte Ansicht erstellt. Jede verdichtete Aussage muss auf ihre Quelle(n) zurückführbar sein.

**Phase E – Rückverfolgung:** Es wird in beide Richtungen geprüft: Cluster → Datensatz → Originalquelle sowie Handlungsempfehlung → Kontext/Cluster → Datensatz → Quelle.

## 9. Prüfkriterien

Der Versuch gilt erst dann als erfolgreich, wenn folgende Punkte praktisch nachgewiesen sind:

- Originaleingänge sind unverändert erhalten.
- Jede ID ist eindeutig und jede Referenz ist auflösbar oder ausdrücklich als ungeklärt markiert.
- Kategorien und Beziehungen sind getrennt und verständlich.
- Zusammengehörende Protokolle können gemeinsam ausgewertet werden, ohne ihre Eigenständigkeit zu verlieren.
- Eine Handlungsempfehlung kann von mehreren Clustern genutzt werden, ohne mehrfach als unabhängige Kopie geführt zu werden.
- Ergänzung, Umstrukturierung, Korrektur und Neubewertung sind unterscheidbar.
- Frühere Strukturstände sind rekonstruierbar.
- Jede Aussage der Kern-Delta-Ansicht ist auf Quellen zurückführbar.
- Der Ablauf ist für verschiedene KI-Systeme anhand der Vorlagen und Erklärung verständlich.
- Der Zusatzaufwand ist geringer als der Nutzen; Schritte, Zeit und Fehler werden protokolliert.

Sicherheit, Sparsamkeit und Einfachheit sind Prüffragen, keine vorweggenommenen Eigenschaften. Insbesondere werden keine Effizienz- oder Sicherheitsversprechen aus einem einzelnen erfolgreichen Durchlauf abgeleitet.

## 10. Status und nächste Schritte

**Aktueller Status:** Versuchsaufbau dokumentiert. Die praktische Validierung steht aus.

Als nächster Schritt werden die vorhandenen Eingänge anhand dieses Ablaufs geprüft. Dabei dürfen notwendige Schemaergänzungen sichtbar werden. Änderungen am Grundstandard werden versioniert; bestehende Originale und frühere Fassungen bleiben erhalten.

**Erfolg bedeutet nicht**, dass ein schöneres Archiv entstanden ist. Erfolg bedeutet, dass Informationen von Anfang an nachvollziehbar eingeordnet, miteinander verbunden, bei Bedarf neu strukturiert und sparsam als Kern-Delta bereitgestellt werden können, ohne Quellen, Unsicherheit oder Historie zu verlieren.


## 11. Permanente Dublettenprüfung im Implementierungsversuch

Die Dublettenprüfung läuft bereits bei jedem neuen Eingang und jeder Umstrukturierung mit. Sie unterscheidet echte Dubletten von Überschneidungen, Versionen, Widersprüchen und bewusster Sicherungsredundanz. Im Trainingsraum werden Treffer zunächst logisch markiert und über kanonische Verweise bereinigt; Originale werden nicht vorschnell gelöscht.

Die Routine ist separat dokumentiert: [DOMINO-ROUTINE-001 – Dublettenprüfung](../../schemas/domino/DOMINO-ROUTINE-001-DUBLETTENPRUEFUNG.md).
