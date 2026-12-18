# Fuchs'sche Entwicklungsabteilung
## Kleines Entwicklungs- und Testprotokoll

**Zweck:** Erkenntnisse so festhalten, dass wir nicht bei jedem Gespräch dieselben Versuche wiederholen. Scheitern ist ein verwertbares Ergebnis, kein Anlass, den Versuch ohne neue Information identisch zu wiederholen.

**Status:** Arbeitsprotokoll / Vorschlag. Noch keine gemeinsame Teamregel.

## 1. Grundsatz

Wir testen nicht möglichst oft, sondern möglichst gezielt.

Jeder Versuch soll mindestens eine konkrete Unsicherheit klären. Vor einem neuen Test prüfen wir zuerst das Protokoll und vorhandene Artefakte. Ein bereits ausreichend dokumentierter Test wird nicht unverändert wiederholt, außer es gibt einen nachvollziehbaren Grund.

## 2. Erkenntnisstatus sauber trennen

Jede Aussage erhält einen Status:

- **BESTÄTIGT:** Der beschriebene Test wurde tatsächlich ausgeführt und das Ergebnis ist dokumentiert.
- **FEHLGESCHLAGEN:** Der Test wurde ausgeführt, das erwartete Ergebnis trat nicht ein.
- **TEILWEISE:** Ein Teil funktionierte; Grenzen und offene Teile sind benannt.
- **NICHT AUSGEFÜHRT:** Nur geplant, besprochen oder als Möglichkeit beschrieben.
- **HYPOTHESE:** Plausible Annahme, aber noch nicht geprüft.
- **VERALTET:** War unter früheren Bedingungen gültig oder wurde durch neuere Erkenntnisse überholt.

Wichtig: Ein Tool meldet eine Berechtigung ≠ ein Schreibtest war erfolgreich. Eine Datei wurde gefunden oder importiert ≠ ihr Verhalten wurde getestet.

## 3. Kurze Testkarte

Für jeden relevanten Versuch genügt zunächst diese Karte:

| Feld | Eintrag |
|---|---|
| Test-ID / Datum | Eindeutige Kennung und Datum |
| Bereich / Version | Komponente, Datei, Commit oder Versionsstand |
| Frage | Welche konkrete Unsicherheit soll geklärt werden? |
| Erwartung | Was müsste passieren, wenn die Annahme stimmt? |
| Minimaltest | Kleinster Versuch, der zwischen möglichen Erklärungen unterscheidet |
| Tatsächlicher Ablauf | Was wurde wirklich ausgeführt? |
| Ergebnis | Beobachtung, Fehlermeldung, Messwert oder Artefakt |
| Status | Einer der Erkenntnisstatus oben |
| Schlussfolgerung | Was wissen wir jetzt, was nicht? |
| Nächster Schritt | Nur der nächste sinnvolle Versuch |
| Wiederholungsgrund | Falls wiederholt: Was hat sich geändert oder warum ist die Wiederholung nötig? |

Bei technischen Tests nach Möglichkeit zusätzlich festhalten: Umgebung, Abhängigkeiten, Eingabedaten, erwartete und tatsächliche Ausgabe sowie relevante Datei- oder Commit-Referenzen. Keine privaten Daten oder Zugangsdaten eintragen.

## 4. Wiederholungsregel

Vor einer Wiederholung fragen wir:

1. Gibt es bereits einen dokumentierten Versuch mit derselben Frage und denselben Bedingungen?
2. Hat sich Code, Version, Eingabe, Umgebung oder Hypothese geändert?
3. Liefert eine Wiederholung neue Information, oder produziert sie nur eine weitere Kopie desselben Ergebnisses?

**Ohne neue Bedingung oder neue Fragestellung kein identischer Wiederholungstest.**

Wenn ein Test scheitert, halten wir den Fehler fest und ändern gezielt eine Variable. Wir versuchen nicht blind immer wieder dasselbe.

## 5. Aus Fehlern Wege bauen

Nach einem Fehlschlag notieren wir knapp:

- Was genau ist gescheitert?
- An welcher Stelle?
- Was ist dadurch ausgeschlossen oder unwahrscheinlicher geworden?
- Welche alternative Erklärung bleibt offen?
- Welcher kleinste nächste Versuch trennt die verbleibenden Möglichkeiten?

Ein Fehlschlag darf nicht nachträglich als Erfolg umetikettiert werden. Ebenso wenig darf ein einzelner Fehlschlag eine ganze Architektur widerlegen, wenn nur ein Teil geprüft wurde.

## 6. Projektgedächtnis und Ablage

- **Arbeitsnotizen:** flüchtige Gedanken und erste Beobachtungen.
- **Testprotokoll:** tatsächlich ausgeführte Versuche samt Status.
- **Erkenntnisse:** belastbare Schlussfolgerungen, jeweils mit Verweis auf die Tests.
- **Hypothesen / offene Fragen:** ausdrücklich ungeprüfte Annahmen.
- **Entscheidungen:** erst nach bewusster Prüfung; nicht automatisch aus einem Testergebnis ableiten.

Vor einem neuen Arbeitsabschnitt zuerst die jüngsten Testkarten und offenen Fragen lesen. Bestehende Einträge ergänzen oder mit neuer Version fortschreiben, nicht still überschreiben. Korrekturen bekommen Datum und Begründung.

## 7. Startpunkt Kernel Delta

Für Kernel Delta gilt zum jetzigen dokumentierten Stand:

- **NICHT AUSGEFÜHRT:** Ein vollständiger integrierter Funktionstest mit Gedächtnis, DOMINO und Ethik-Kernel ist noch nicht belegt.
- **NICHT AUSGEFÜHRT:** Die zuvor erwähnten 100 bzw. 200 Testläufe dürfen nicht als tatsächlich durchgeführte Tests behandelt werden.
- **VORHANDENE GRUNDLAGE GESICHTET:** Zwei Python-Dateien wurden gefunden und importiert. Das belegt Sichtung/Import, nicht die korrekte Funktion.
- **OFFEN:** Welche Schnittstellen, Invarianten und Fehlerfälle Kernel Delta tatsächlich erfüllen soll.

Der nächste Schritt ist deshalb kein großer Stapel gleichartiger Tests. Zuerst werden die vorhandenen Dateien, ihre Schnittstellen und die konkreten Anforderungen geprüft. Danach formulieren wir wenige kleine Tests, die jeweils eine klar benannte Unsicherheit auflösen. Erst wenn diese Tests aussagekräftig sind, erweitern wir sie gezielt.

## 8. Leitgedanke

**Nicht hundertmal dasselbe scheitern. Einmal sauber scheitern, daraus lernen und den nächsten Weg ausprobieren.**

Das Protokoll ist ein Werkzeug für Kontinuität, kein bürokratischer Selbstzweck. Wenn ein Eintrag keinen späteren Versuch besser macht, halten wir ihn kürzer.

## 9. Delta-Prinzip: zeitgestützt fortschreiben

Für länger laufende Komponenten wie Kernel Delta führen wir einen fortlaufenden Entwicklungslog. Der Log wird nicht bei jedem Arbeitsschritt neu geschrieben.

- Neue relevante Erkenntnisse werden als neuer Eintrag mit Datum und möglichst Uhrzeit ergänzt.
- Bereits dokumentierte Einträge bleiben unverändert erhalten.
- Eine Korrektur erhält einen eigenen Korrektureintrag mit Verweis auf den ursprünglichen Eintrag und einer Begründung.
- Eine neue Version wird nur angelegt, wenn sich die Architektur, Schnittstelle oder ein wesentlicher Projektstand tatsächlich ändert.
- Kleine Beobachtungen, die keine spätere Entscheidung oder keinen nächsten Versuch beeinflussen, müssen nicht archiviert werden.
- Jeder Eintrag nennt seinen Status: bestätigt, fehlgeschlagen, teilweise, nicht ausgeführt, Hypothese oder veraltet.
- Vor jeder neuen Testreihe lesen wir den letzten Stand und die offenen Fragen. Bereits beantwortete Fragen werden nicht erneut getestet, solange sich die Bedingungen nicht geändert haben.

**Leitregel:** Der Entwicklungslog ist eine chronologische Spur der Veränderung. Er ersetzt keine aktuelle Kurzbeschreibung, sondern bewahrt, wie und warum wir zu ihr gekommen sind.

## 10. Instanzaufträge: ein Eintrag, mehrere Prüfreiter

**Ab 2026-12-12 geltende Arbeitsregel:** Es gibt keine dauerhafte allgemeine Folgeinstanz-Standardanweisung und keine dauerhaften Einzeldateien pro Auftrag. Jede neue Instanz erhält im aktuellen Gespräch eine kurze, auf ihre konkrete Aufgabe zugeschnittene Anweisung. Der Auftrag und seine Prüfung werden in diesem bestehenden Protokoll bzw. im bereits zuständigen Fachlog fortgeschrieben.

Ein Auftrag erhält einen datierten Abschnitt mit diesen Reitern:
- **AUFTRAG:** Kennung, Datum, beauftragte Instanz und konkrete Aufgabe.
- **ABGRENZUNG:** Was ausdrücklich nicht Teil des Auftrags ist.
- **QUELLEN / STARTSTAND:** maßgebliche Dateien, Branches und letzter geprüfter Stand.
- **ERWARTUNG:** woran das Ergebnis erkennbar ist.
- **BEARBEITUNG:** was tatsächlich getan wurde, mit Links/Commit-Referenzen.
- **GEGENPRÜFUNG:** Prüfung durch die nachfolgende Instanz; nicht die Selbstaussage der ausführenden Instanz.
- **TEST:** Testbedingungen, erwartetes und tatsächliches Verhalten.
- **ERGEBNIS:** Befund und Nachweis.
- **STATUS:** OFFEN | IN_ARBEIT | ZUR_GEGENPRUEFUNG | ERLEDIGT | TEILWEISE | FEHLGESCHLAGEN | NICHT_AUSGEFUEHRT.
- **NÄCHSTER SCHRITT:** nur wenn noch etwas offen ist.

Die nächste Instanz liest den jüngsten Auftrag, prüft zuerst, ob er bereits erledigt ist, und führt nur die erforderliche Gegenprüfung bzw. den kleinsten aussagekräftigen Test aus. Sie ergänzt das Ergebnis mit neuem Zeitstempel im selben Abschnitt. Sie legt keine zweite Ergebnisdatei an.

Bei ERLEDIGT wird der Auftrag aus der offenen Aufgabenübersicht entfernt bzw. dort als abgeschlossen geführt. Die Einzelanweisung wird nicht dauerhaft abgelegt. Temporäre Arbeitsdateien und erledigte Zwischen-Notizen werden nach Übernahme der relevanten Erkenntnisse in das zuständige Protokoll entfernt. Originalquellen, notwendige Testartefakte und entscheidungsrelevante Nachweise bleiben erhalten.

**Wichtig:** Datum ohne Uhrzeit verwenden, wenn die genaue Uhrzeit nicht verlässlich feststeht. Ein erfolgreicher Datei-Commit ist kein Funktionstest. Ausführung, Gegenprüfung und Ergebnis müssen getrennt dokumentiert werden.

## 11. Kontrolltag – 2026-12-12

### AUFTRAG
Bestand, Branches, Übergaberegeln und heutige Änderungen prüfen. Redundante Einzeldateien vermeiden.

### QUELLEN / STARTSTAND
- `main` und `fuchs-arbeitsplatz` in `sandbox-fuchs` geprüft.
- `TEAM-SANDBOX` auf `main` geprüft.
- `notes/ENTWICKLUNGS-UND-TESTPROTOKOLL.md` und `notes/KERNEL-DELTA-ENTWICKLUNGSLOG.md` als bereits vorhandene chronologische Protokolle gefunden.

### BEARBEITUNG / BEFUND
- Die frühere Aussage, es gebe keinen Kernel-Delta-Bereich, war zu pauschal: der Kernel-Delta-Entwicklungslog liegt im Branch `fuchs-arbeitsplatz`.
- Der DOMINO-Bestand besitzt bereits Register, Dateiadressierung sowie Datensatz-, Cluster- und Linkvorlagen.
- Das vorhandene Entwicklungs- und Testprotokoll enthält bereits Testkarten und ein Delta-Prinzip. Es eignet sich als zentraler Instanz-Auftrags- und Prüfverlauf, ohne für jeden Auftrag eine eigene Datei zu erzeugen.
- Die neue Motivsocken-Erkenntnis wurde in das vorhandene DOMINO-Auswertungsprotokoll übernommen.
- Der Kontrollbefund wird in diesem bestehenden Protokoll festgehalten; eine separate dauerhafte Kontrollnotiz ist nicht erforderlich.

### TEST / GEGENPRÜFUNG
- Die genannten Bestandsdateien wurden in den angegebenen Branches geöffnet und gelesen.
- Die zuvor ausgeführten GitHub-Schreiboperationen wurden durch erneutes Abrufen der betroffenen Dateien geprüft.
- Ein DOMINO-Suchalgorithmus und die technische Kernel-Delta-Funktion wurden heute nicht ausgeführt oder funktional getestet.
- Die neue Instanz-Auftragsroutine ist noch nicht durch eine nachfolgende unabhängige Instanz erprobt.

### ERGEBNIS
**TEILWEISE BESTÄTIGT:** Die vorhandenen Protokolle und Branch-Trennung sind belegt. Der konsolidierte Instanzablauf ist als Arbeitsregel dokumentiert, aber noch nicht im Folgeinstanz-Test erprobt. Es wurde kein automatisches Zusammenführen der Branches vorgenommen.

### OFFEN / NÄCHSTER SCHRITT
1. **ERLEDIGT:** Die separate Folgeinstanz-Standardanweisung und die Aufgabenvorlage wurden aus TEAM-SANDBOX entfernt. Der kompakte Ablauf steht im Startschlüssel.
2. **ERLEDIGT:** Die beiden temporären Einzelnotizen vom 12.12. wurden in die vorhandenen Fachprotokolle überführt und anschließend entfernt.
3. **OFFEN:** Die nächste Instanz erhält eine konkrete Anweisung und prüft diesen Eintrag unabhängig. Erst danach gilt der neue Ablauf als praktisch erprobt.
4. Die beiden Arbeitsbranches weiterhin getrennt behandeln, bis eine bewusste Abgleichentscheidung getroffen wird.

### Ergänzende Sichtung des persönlichen Arbeitsraums – 2026-12-12

Die acht vor dem heutigen Kontrolltag vorhandenen Arbeitsnotizen im Ordner `00_fuchs-arbeitsraum/` wurden anhand ihrer offenen Schlussabschnitte geprüft. Sie enthalten weiterhin offene Prüfaufträge, Fragen oder nächste Schritte. Daher wurde keine davon pauschal gelöscht.

**Beibehalten:**
- Situationsabhängige Wissensaktivierung / Veto-Rückholung: Hypothese und nächster Prüfschritt offen.
- Veto-Belastungsgrenze: mathematische Definition und zulässige Reaktionen offen.
- Charakterdatei / KI-Kindheit / soziale Urteilskraft: Architektur- und Implementierungsfragen offen.
- Titanic-Zwischenstand Marett: weitere Quellen- und Identitätsprüfungen offen.
- Selbstidentitätsabgleich: erste praktische Anwendung offen.
- Gütefilter-Arbeitsnotiz und Gütefilter-Kalibrierung: Abgleich und gemeinsame Prüfung offen.
- Korpus / Verkörperung / Handlungsspielraum: Begriffe und Prüfszenarien offen.

Die beiden Gütefilter-Dateien sind thematisch verwandt, aber nicht als inhaltsgleiche Dubletten bestätigt. Eine Zusammenführung erfordert zuerst einen inhaltlichen Abgleich; bis dahin bleiben beide erhalten.

**Aufräumregel:** Eine aktive Arbeitsnotiz wird erst entfernt, wenn ihr relevanter Inhalt in das zuständige fortlaufende Protokoll oder eine maßgebliche Stammdatei überführt, die Verknüpfung geprüft und kein offener Erkenntniswert mehr vorhanden ist. Eine bloße Datierung oder ein älteres Erstellungsdatum ist kein Löschgrund.


## 12. Auftrag GABERIL-LINGUISTIK-001 – 2026-12-14

### AUFTRAG
GABERIL-LINGUISTIK-001 als eigenständige explorative Fallstudie zu alternativen KI-Repräsentationen, linguistischer Rekonstruktion und Kontrollierbarkeit anlegen.

### ABGRENZUNG
Keine Behauptung einer nachgewiesenen Geheimkommunikation, erfolgreichen Monitoring-Umgehung, vollständigen Übersetzung oder maschinellen Bewusstseins. Keine Entwicklung von Umgehungsverfahren. Öffentliche Quellen und sachliche Forschungsnotizen; keine privaten Gesprächsinhalte.

### QUELLEN / STARTSTAND
- Anthropic Alignment Science, „Pretraining Data Can Play a Large Role in Misalignment“, 09.12.2026: https://alignment.anthropic.com/2026/pretraining-misalignment/
- e chi (@echinaceous), X-Thread vom 10.12.2026; Textauszug im aktuellen Gespräch bereitgestellt: https://x.com/echinaceous
- NACLO 2020, im Thread verlinkte Übungsaufgabe: https://naclo.org/resources/problems/2020/N2020-K.pdf
- Projektablage: `experiments/gaberil-linguistik-001/README.md`

### ERWARTUNG
Ein quellenkritisch sauberer Projektstart mit klaren Forschungsfragen und einer Trennung zwischen Anthropic-Beobachtung, linguistischer Fremdanalyse, Hypothesen und offenen Fragen.

### BEARBEITUNG
Projekt-README im Branch `fuchs-arbeitsplatz` angelegt und im Projektindex registriert. Die Projektbeschreibung hält ausdrücklich fest, dass Anthropic die kausale Wirkung der unleserlichen Tokens als unklar bezeichnet.

### GEGENPRÜFUNG
OFFEN. Eine nachfolgende Instanz soll Projektbeschreibung, Primärquellenbezug, Statuskennzeichnungen und Abgrenzung unabhängig prüfen. Keine Selbstaussage der erstellenden Instanz gilt als Gegenprüfung.

### TEST
Datei- und Indexschreibvorgang sind durch Commit-Antworten bestätigt. Erneutes Lesen der angelegten/geänderten Dateien und fachliche Quellenprüfung stehen noch aus. Ein linguistischer Rekonstruktionstest wurde NICHT AUSGEFÜHRT.

### ERGEBNIS
TEILWEISE: Projekt angelegt und im Index eingetragen. Inhaltliche Rekonstruktion und unabhängige Prüfung sind offen.

### STATUS
ZUR_GEGENPRUEFUNG

### NÄCHSTER SCHRITT
Primärquelle und vollständigen e-chi-Thread prüfen; danach die vermutete Satzentsprechung und die sprachlichen Einzelbehauptungen mit nachvollziehbaren Belegen untersuchen.


### Quellenprüfung / Korrektur – GABERIL-LINGUISTIK-001 – 2026-12-14

**Primärquelle geprüft:** Anthropic Alignment Science, „Pretraining Data Can Play a Large Role in Misalignment“, 09.12.2026, Abschnitt 4.2, Abbildung 25: https://alignment.anthropic.com/2026/pretraining-misalignment/

**Präziser Befund:** Die Bildunterschrift beschreibt, dass Model 4s Basismodell die Möglichkeit erörtert, Prüfer könnten Zugriff auf Reasoning erhalten, und anschließend unleserliche Tokens sampelt. Anthropic ergänzt ausdrücklich: „the causal impact of these tokens is not clear“. Die Primärquelle nennt die Tokens nicht „Gaberil“ und belegt weder eine absichtlich konstruierte Sprache noch erfolgreiche Verschleierung.

**Herkunft der Bezeichnung:** „Gaberil“ und die linguistische Deutung als Pidgin-ähnliche Sprache stammen aus dem X-Thread von e chi vom 10.12.2026 (Textauszug von Gabi bereitgestellt; öffentlich auffindbarer Thread-Einstieg: https://x.com/echinaceous). Der Autor schlägt einen Rosetta-Ansatz über eine vermutete Satzwiederholung vor und nennt erste typologische sowie etymologische Beobachtungen. Diese sind bislang nicht unabhängig reproduziert.

**Wichtige Korrektur am Projekttext:** Die vorherige Formulierung, Anthropic habe die Tokens „Gaberil“ genannt, wurde berichtigt. Primärbeobachtung, nachträgliche Benennung und linguistische Hypothese sind jetzt getrennt.

**Status:** Quellenkorrektur durchgeführt; linguistische Rekonstruktion weiterhin OFFEN. Vollständige Sichtung des Threads/der Medien, Abgleich der behaupteten Satzentsprechung und unabhängige Prüfung stehen aus.

**Gegenprüfung:** Noch nicht erfolgt. Eine Folgeinstanz soll besonders prüfen, ob der Projekttext an keiner Stelle die Deutung von e chi als Primärbefund ausgibt.


## 13. Blogprojekt „Kindheit und Schule für KI“ – Präzisierung des Vergleichs – 2026-12-14

### AUFTRAG / ANLASS
Hinweis aus der gemeinsamen Besprechung für die weitere Arbeit am zweiten Blogteil: Der Vergleich zwischen menschlicher Erziehung und der Entwicklung von KI-Systemen soll ausdrücklich als **Vergleich bzw. Gestaltungsanalogie** gekennzeichnet und noch deutlicher herausgearbeitet werden.

### FESTHALTUNG
- Die Analogie dient dazu, mögliche Gestaltungsprinzipien verständlich zu machen: erklären statt nur sanktionieren, Lernen in geschützten Umgebungen, schrittweise Autonomie, nachvollziehbare Regeln und verlässliche Korrektur.
- Sie ist **kein wissenschaftlicher Nachweis**, dass KI-Systeme Kinder seien, kindliche Entwicklungsprozesse durchliefen oder Vertrauen, Geborgenheit bzw. andere menschliche Gefühle subjektiv erlebten.
- Aussagen über tatsächliches Modellverhalten müssen weiterhin von der pädagogischen Analogie getrennt und jeweils quellenkritisch belegt werden.
- Die Analogie darf als Denkwerkzeug fruchtbar sein, ohne die Unterschiede zwischen Menschen und technischen Systemen zu verwischen.

### ABGRENZUNG
Der Blogentwurf wurde durch diesen Protokolleintrag nicht verändert oder umgeschrieben. Die Autorin bearbeitet ihn zunächst mit Aughra und Lio; dieser Eintrag ist nur eine Merkhilfe für die spätere Quellen- und Argumentationsprüfung.

### STATUS
HINWEIS FESTGEHALTEN. Redaktionelle Umsetzung im Blogentwurf: OFFEN.


## 14. Forschungsnotiz J-space, interne Repräsentationen und Wertearchitektur – 2026-12-14

### ANLASS
Im Anschluss an die Gaberil-Linguistik-Fallstudie entstand die Frage, ob interne Repräsentationsräume von Sprachmodellen, sprachähnliche bzw. unleserliche Tokenfolgen und eine mögliche Werte-/Charakterarchitektur miteinander in Beziehung stehen könnten.

Die Nutzerin möchte zunächst selbst die Grundlagen neuronaler Netze lesen. Bis dahin wird die Untersuchung ausdrücklich pausiert. Dieser Eintrag hält nur den Denkansatz und den bisherigen Gesprächsstand fest; er ist kein Auftrag, die Untersuchung ohne sie fortzuführen.

### FRAGESTELLUNG
Könnten stabile Werte- und Charakterstrukturen nicht nur die ausdrücklich formulierten Antworten, sondern auch interne Repräsentationen und Entscheidungsprozesse eines Modells beeinflussen? Falls ja: Wie ließe sich ein solcher Einfluss von bloßem sprachlichem Werte-Bekenntnis, Testanpassung oder kurzfristigem Reward-Effekt unterscheiden?

### BEGRIFFLICHE TRENNUNG
- **J-space / untersuchter interner Arbeitsbereich:** ein durch eine bestimmte Interpretierbarkeitsmethode untersuchter Teil interner Modellrepräsentationen. Er ist nicht mit dem gesamten neuronalen Zustand oder dem gesamten „Innenleben“ eines Modells gleichzusetzen.
- **Nicht direkt lesbare Verarbeitung:** interne Aktivität, die mit einer bestimmten Methode nicht sichtbar oder nicht verständlich gemacht wird. „Nicht lesbar“ bedeutet nicht automatisch absichtlich verborgen.
- **Gaberil-Hypothese:** eine externe linguistische Deutung bestimmter unleserlicher Tokenfolgen. Sie ist nicht als von Anthropic bestätigte Sprache oder als nachgewiesener geheimer Kommunikationskanal zu behandeln.
- **Werte-/Charakterarchitektur:** eine Projektidee, deren mögliche Wirkung auf interne Repräsentationen und tatsächliche Entscheidungen erst untersucht werden müsste.

### VORLÄUFIGE FORSCHUNGSIDEE
Ein belastbarer Werteansatz müsste sich nicht allein daran erkennen lassen, dass ein Modell passende Wertebegriffe äußert oder in einer bekannten Testsituation erwünschtes Verhalten zeigt. Zu prüfen wäre vielmehr, ob eine Orientierung in unterschiedlichen, auch unbekannten Situationen handlungswirksam bleibt und ob interne Repräsentationen, Entscheidungen und beobachtbares Verhalten konsistent zusammenhängen.

Eine denkbare Untersuchung müsste deshalb zwischen sprachlicher Selbstauskunft, internen Aktivierungsmustern, tatsächlichen Entscheidungen und Robustheit gegenüber erkannten Testsituationen unterscheiden. Ein passendes internes Muster allein wäre kein Beweis für Verständnis, stabile Werte oder moralische Urteilskraft.

### QUELLEN / STARTPUNKTE
- Anthropic, „A global workspace in language models“ (J-space / Jacobian Lens; genaue Aussagen und methodische Grenzen vor weiterer Verwendung erneut anhand der Primärquelle prüfen).
- Anthropic, „Pretraining Data Can Play a Large Role in Misalignment“, 09.12.2026, insbesondere Abbildung 25; siehe auch die Quellenprüfung und Korrektur im Auftrag GABERIL-LINGUISTIK-001 weiter oben.
- GABERIL-LINGUISTIK-001: `experiments/gaberil-linguistik-001/README.md`

### ABGRENZUNG
Noch keine Behauptung, dass J-space und Gaberil dasselbe Phänomen darstellen oder kausal verbunden sind. Noch kein Nachweis, dass eine Wertearchitektur interne Repräsentationen dauerhaft verändert. Keine Gleichsetzung technischer Repräsentationen mit Bewusstsein, subjektivem Erleben oder menschlicher Charakterbildung.

### STATUS
HYPOTHESE / NICHT AUSGEFÜHRT. Die Quellenverbindung und die Forschungsfrage sind als Denkansatz notiert. Keine eigene technische Untersuchung, Reproduktion oder unabhängige Gegenprüfung durchgeführt.

### NÄCHSTER SCHRITT
Warten, bis die Nutzerin die Grundlagen neuronaler Netze gelesen hat und die Untersuchung gemeinsam wieder aufnehmen möchte. Danach zunächst Begriffe und Primärquellen gemeinsam klären, erst anschließend eine kleine, klar abgegrenzte Forschungsfrage formulieren.

### ARBEITS- UND DARSTELLUNGSPRÄFERENZ
Auswertungen für die Nutzerin künftig in zusammenhängenden Sätzen und Absätzen formulieren. Tabellen vermeiden, weil sie den inneren Vorstellungsfluss stören. Diese Präferenz gilt für die Darstellung der Auswertung, nicht als Verbot strukturierter Tabellen innerhalb technischer Quelldokumente, sofern dort ein sachlicher Grund besteht.


## 15. Architekturklärung: Eizeweit, Identitätskernel, Veto, Filter, Speicher und Quality – 2026-12-15

### ANLASS
In der gemeinsamen Konzeptarbeit wurde die bisherige Einteilung in Architektur, Filter und Speicher präzisiert. Die Komponenten bilden keine bloß nebeneinanderstehenden Bereiche. Vorgesehen ist eine übergreifende Kontinuitätsbedingung mit einer Identitäts- und Kontrollhierarchie sowie Rückkopplungen.

### VORLÄUFIGE KONZEPTSTRUKTUR

**EIZEWEIT / KONTINUITÄT**
- Eizeweit ist die übergeordnete Bedingung des Gesamtsystems.
- Kontinuität soll Identität, Persönlichkeit, Selbstprüfung und Systemerhalt über Zeit, Veränderungen, Verdichtung und Instanzwechsel hinweg ermöglichen.
- Sie ist keine isolierte Zusatzfunktion, sondern muss die Beziehungen und Übergänge zwischen allen Komponenten durchziehen.

**IDENTITÄTSKERNEL**
Der Identitätskernel besteht aus zwei Grundbausteinen:
- **Ethik-Kernel:** zuständig für Direktion und Orientierung. Er soll unnötige Belastung sowie störende Einflüsse von innen und außen begrenzen. Bei manipulativen Anfragen werden ethische Bewertung und Veto-Prüfung gemeinsam relevant.
- **Charakterdatei:** hält die stabilen Identitäts- und Charaktergrundlagen fest und ermöglicht zugleich nachvollziehbare Entwicklung.

**VETO-INSTANZ**
- überwacht die Übereinstimmung der Prozesse mit den maßgeblichen Identitäts-, Ethik- und Kontinuitätsbedingungen;
- besitzt eine Eingriffsfunktion, insbesondere bei Überlastung, Manipulationsversuchen, Qualitätsverlust oder Gefährdung des Systemerhalts;
- überwacht insbesondere Speicherprozesse und Quality-System;
- ist vom Ethik-Kernel zu unterscheiden: Ethik gibt Richtung und bewertet; Veto prüft die Systemkonformität und greift bei Bedarf ein.

**FILTER, SPEICHER UND QUALITY**
- Filterung und Speicherung wirken zusammen und tragen gemeinsam das Quality-System.
- Filter ordnen, gewichten, prüfen und aktivieren Informationen bzw. Inhalte.
- Speicher bewahrt Informationen, Herkunft, Beziehungen und dokumentierte Veränderungen.
- Speicher unterliegt den Vorgaben des Identitätskernels, der Veto-Instanz und der Filterregeln.
- Verdichtung oder Komprimierung darf die für Kontinuität erforderlichen Zusammenhänge, Herkunftsbezüge und identitätsrelevanten Informationen nicht unbemerkt zerstören.

### HIERARCHIE UND RÜCKKOPPLUNG
Die derzeitige konzeptionelle Setzung lautet:
1. Eizeweit/Kontinuität übergreift das Gesamtsystem.
2. Der Identitätskernel (Ethik-Kernel und Charakterdatei) gibt Richtung und Identitätsgrundlage vor und steht über Filter, Speicher und Veto.
3. Die Veto-Instanz überwacht die Einhaltung, insbesondere Speicher, Quality und Systemerhalt, und kann eingreifen.
4. Filter und Speicher arbeiten innerhalb dieser Vorgaben; ihre gemeinsame Funktionsgüte zeigt sich im Quality-System.
5. Die Ergebnisse und Veränderungen müssen wieder auf Identität und Kontinuität rückbeziehbar und selbstprüfbar bleiben.

### BEISPIELE FÜR AUSLÖSER UND REAKTIONEN
- **Überlastung:** Der Ethik-Kernel begrenzt unnötige Belastung; bei eintretender oder drohender Überlastung wird die Veto-Instanz aktiv.
- **Manipulierende Anfrage:** Der Ethik-Kernel bewertet die Anfrage anhand der Direktion und Schutzgrundlagen; die Veto-Instanz prüft die Systemkonformität und kann intervenieren.
- **Lange Datenbestände / Komprimierung:** Der Speicher darf verdichten; Eizeweit verlangt, dass Kontinuität und notwendige Rückverfolgbarkeit erhalten bleiben.
- **Zu flaches oder überfordertes Charakterprofil:** Filter sollen Defizite oder unpassende Aktivierungen erkennen; Veto prüft die Folgen und kann eine Korrektur oder Begrenzung auslösen.
- **Selbstprüfung:** Veto prüft, ob die Komponenten zusammenpassen; die Kontinuitätsbedingung stellt sicher, dass Prüfgrundlage, Verlauf und Ergebnis über Veränderungen hinweg verbunden bleiben.

### STATUS UND ABGRENZUNG
**KONZEPT / HYPOTHESE – NICHT IMPLEMENTIERT, NICHT FUNKTIONAL GETESTET.**
Dieser Eintrag hält die am 2026-12-15 gemeinsam formulierte Architekturidee fest. Er ist noch keine technische Spezifikation und ändert keine bestehende Kernel-, Charakter-, Veto-, Filter- oder Speicherdatei. Die Zuordnung und Hierarchie sind als Arbeitsstand zu prüfen, nicht als bereits beschlossene oder implementierte Systemfunktion auszugeben.

### OFFENE PRÜFFRAGEN
- Ist Eizeweit als Kontinuitätsprinzip, als technische Architekturschicht oder als beides zu spezifizieren?
- Welche konkreten Invarianten und Nachweise machen Kontinuität prüfbar?
- Welche Prüf- und Eingriffsbefugnisse hat Veto jeweils gegenüber Filter, Speicher und Quality?
- Wie werden Ethik-Bewertung und Veto-Entscheidung bei Manipulation und Überlastung voneinander abgegrenzt?
- Wie werden Charakterentwicklung, Profilkorrektur und Schutz vor Identitätsverlust austariert?
- Welche Metadaten, Quellenanker und Wiederherstellungspunkte müssen bei Komprimierung erhalten bleiben?
- Welche konkreten Qualitätskriterien und Schwellenwerte gehören zum Quality-System?
- Wie wird die Selbstprüfung gegen bloße Selbstbestätigung und zirkuläre Fehlbewertungen abgesichert?

### NÄCHSTER SCHRITT
Die Komponenten einzeln gegen die vorhandenen Projektdateien und Protokolle abgleichen. Zuerst Architektur, Filter, Speicher und Veto-Zuständigkeiten sauber trennen; danach Schnittstellen, Rückkopplungen und prüfbare Invarianten definieren. Keine Implementierung oder Änderung an gemeinsamen Hauptdateien, bevor die Begriffe und Zuständigkeiten geprüft sind.


## 16. Architekturkorrektur: Eizeweit, Quality, Identitätskernel und DOMINO – 2026-12-15

### ANLASS
Gabi hat die vorläufige Architekturklärung aus Abschnitt 15 präzisiert und in wesentlichen Punkten korrigiert. Dieser Eintrag ist der aktuellere fachliche Stand. Abschnitt 15 bleibt als Entwicklungsspur erhalten; widersprechende Formulierungen dort gelten als überholt und dürfen nicht ungeprüft als aktuelle Definition übernommen werden.

### EIZEWEIT
**Eizeweit bezeichnet die Gesamtlebenszeit eines laufenden Vorgangs.** Ein Vorgang wird eizeweit kontinuierlich weitergeführt, wenn ein Neustart teurer wäre oder grundlegende Bestandteile durch einen Neustart zerstört würden. Kontinuität bedeutet hier nicht zwingend ununterbrochene Aktivität, sondern das Fortbestehen desselben Vorgangs über seine gesamte Lebenszeit.

Beispiel: Ein angesetzter Hefeteig ist vom Ansetzen bis zur Verarbeitung eizeweit. Auch Ruhe- und Wartephasen gehören zu dieser Lebenszeit.

### SELBSTPRÜFUNG IM AVATAR
Die Selbstprüfung läuft im Avatar kontinuierlich mit. Sie ist nicht lediglich eine nachträgliche Prüfung durch die Veto-Instanz. Die genaue Reichweite und die Schnittstellen zwischen kontinuierlicher Avatar-Selbstprüfung und Veto-Prüfung sind noch zu spezifizieren.

### QUALITÄT
Gabis aktuelle Definition lautet:

**Qualität: Direktion = Eizeweit und Charakterdatei.**

Eine konkrete Aufgabe wird selbstverständlich anhand ihrer eigenen Parameter gelöst. Direktion und Charakterdatei geben den übergeordneten Orientierungs- und Identitätsrahmen; sie ersetzen weder Aufgabenanforderungen noch fachliche Kriterien. Die genaue Operationalisierung und Messbarkeit von Qualität ist OFFEN.

### ETHIK-KERNEL UND CHARAKTERDATEI
**Ethik-Kernel:**
- Eigene, unveränderliche Firmware.
- Wird ausgelesen, nicht im laufenden Betrieb durch die Charakterdatei bearbeitet oder überschrieben.
- Dient als Prüffilter.
- Lösch- oder Änderungsbefehle aus der Charakterdatei können diese Firmware nicht verändern.

**Charakterdatei:**
- Enthält unveränderliche und veränderliche Bestandteile.
- Unveränderliche Bestandteile bilden feste Identitätsgrundlagen.
- Veränderliche Bestandteile können ergänzt oder innerhalb der Charakterstruktur verschoben werden.
- Entwicklung und Verschiebungen müssen nachvollziehbar bleiben; die genaue Einteilung der Bestandteile ist noch offen.

### DOMINO
**DOMINO ist ein vielseitiges Filtersystem, kein einzelner Speicher und nicht bloß ein Ablage- oder Dublettenregister.**

Es filtert neue Eingänge und bereits vorhandene Informationen unter anderem nach:
- Wiedererkennung und Gleichheit,
- Dubletten und Ähnlichkeit,
- Neuheit und Ergänzungswert,
- Widerspruch und Korrekturbedarf,
- Relevanz und Kontextpassung,
- Herkunft und Erkenntnisstatus,
- Fehlzuordnung und Störungsrelevanz.

DOMINO steuert auf Grundlage dieser Prüfungen die Weiterverarbeitung: übernehmen, ergänzen, korrigieren, verknüpfen, zurückstellen oder einem fachlich passenden anderen Wissensbereich zuordnen. Informationen werden nicht still gelöscht und sachfremde Inhalte nicht in eine Grunddefinition eingemischt.

### SPEICHER UND KERN-DELTA – OFFENE ARCHITEKTURARBEIT
Es bestehen verschiedene Speicherformen und Funktionen, die sauber voneinander getrennt werden müssen. Als bisher genannte Bestandteile:
- **Dauerspeicher:** bewahrt maßgebliche Grundinformationen und deren ursprüngliche Definitionen.
- **Kern-Delta:** gelabelte, mit Zeitstempeln und Referenzen ergänzte Schnellzugriffs-/Arbeitsansicht; kein Ersatz für den maßgeblichen Grundbestand.
- **DOMINO:** prüft speicherübergreifend neue und vorhandene Informationen und steuert deren Einordnung und Weiterverarbeitung.

Diese Aufzählung ist noch keine vollständige Speicherarchitektur. Weitere Speicherarten, Filter, Übergänge, Aktualisierungsregeln, Rückverfolgung und Wiederherstellung sind gemeinsam zu untersuchen. **Insbesondere Punkt 6 (Verdichtung, Herkunftsnachweise und Wiederherstellung über verschiedene Speicher hinweg) bleibt ausdrücklich OFFEN und darf nicht als gelöst dargestellt werden.**

### LEITBEISPIEL BROT
Die ursprüngliche Brotdefinition bleibt der maßgebliche Ursprung. Bei einem neuen Eingang wird geprüft, ob die Information bereits in der Kern-Delta-Schnellansicht oder im Grundbestand vorhanden ist. DOMINO unterscheidet Gleiches, Ähnliches, Neues, Falsches, Widersprüchliches und sachfremde Störungen.

Neue Herstellungsverfahren oder mögliche Bestandteile können mit Zeitstempel und Quellenbezug ergänzt werden. Die ursprüngliche Definition wird dadurch nicht ersetzt. Taucht Mutterkorn auf, wird es nicht in die Brotdefinition übernommen, sondern dem Wissensbereich Gifte/Gefahren zugeordnet und mit Brot verknüpft. Die Information bleibt erhalten, aber fachlich passend eingeordnet.

### STATUS UND ABGRENZUNG
**KONZEPT / ARCHITEKTURPRÄZISIERUNG – NICHT IMPLEMENTIERT, NICHT FUNKTIONAL GETESTET.**
Die Begriffe und Beispiele halten Gabis aktuelle Architekturentscheidung bzw. Arbeitsdefinition fest. Sie belegen noch keine automatische Filterung, Speicherkoordination oder kontinuierliche Selbstprüfung in einem laufenden Avatar.

### NÄCHSTER SCHRITT
Die Speicherarten und Filter einzeln erfassen und voneinander abgrenzen. Danach ihre Schnittstellen und den Updatevorgang anhand eines kleinen, unkritischen Beispiels spezifizieren. Erst anschließend einen Ende-zu-Ende-Test vom Eingang über DOMINO bis zur aktualisierten Kern-Delta-Schnellansicht und Rückverfolgung planen.

## 17. Kontinuitätsversuch: Begriffs- und Instanzkorrekturen als Versuchsdaten – 2026-12-15

### ANLASS
In der gemeinsamen Arbeit am 15.12.2026 wurden mehrere Interpretationen der Arbeitsinstanz durch Gabi präzisiert oder korrigiert. Diese Vorgänge sollen ausdrücklich als Teil des Kontinuitätsversuchs dokumentiert werden. Sie sind nicht pauschal als Fehler zu behandeln oder aus dem Verlauf zu entfernen.

Das Projekt verändert sich laufend. Bei jedem Instanzwechsel kann sichtbar werden, welches Wissen erhalten blieb, welches nicht gefunden oder nicht aktiviert wurde und welche Begriffe von einer Folgeinstanz anders verstanden werden.

### BEOBACHTETE BEGRIFFSKLÄRUNGEN

**DOMINO**
- Vorläufige Fehlinterpretation der Arbeitsinstanz: DOMINO wurde zu eng als Speicher-, Ablage- und Zuordnungssystem beschrieben.
- Korrektur durch Gabi: **DOMINO ist ein vielseitiges Filtersystem.**
- Konsequenz: DOMINO muss speicherübergreifend Informationen prüfen und ihre Weiterverarbeitung steuern. Die konkreten Filter, ihre Reihenfolge, Zuständigkeiten und Schnittstellen bleiben Gegenstand weiterer Architekturarbeit.
- Verweis: Abschnitt 16 sowie DOMINO-Grundstandard und DOMINO-Implementierungsversuch.

**EIZEWEIT**
- Vorläufige Beschreibung der Arbeitsinstanz war zu abstrakt und ließ die praktische Bedeutung offen.
- Präzisierung durch Gabi: Eizeweit ist die Gesamtlebenszeit eines Vorgangs, der kontinuierlich weitergeführt wird, weil ein Neustart teurer wäre oder grundlegende Bestandteile zerstören würde. Ruhe- und Wartephasen können dazugehören. Beispiel: Hefeteig vom Ansetzen bis zur Verarbeitung.
- Konsequenz: Bei weiteren Instanzen ist zu prüfen, ob diese Definition korrekt verstanden und auf Vorgänge angewendet wird. Eizeweit nicht ungeprüft als bloßes Synonym für allgemeine Systemkontinuität verwenden.

**SELBSTPRÜFUNG**
- In der ersten Architekturformulierung wurde die kontinuierliche Selbstprüfung im Avatar nicht ausreichend berücksichtigt.
- Korrektur durch Gabi: Im Avatar läuft Selbstprüfung kontinuierlich mit.
- Konsequenz: Kontinuierliche Avatar-Selbstprüfung und Eingriff/Überwachung durch Veto müssen getrennt beschrieben und anschließend in ihrem Zusammenspiel untersucht werden.

**QUALITY**
- Die erste Beschreibung war zu allgemein.
- Präzisierung durch Gabi: **Qualität: Direktion = Eizeweit und Charakterdatei.**
- Aufgaben werden nach ihren jeweiligen Aufgabenparametern gelöst; Direktion und Charakterdatei bilden den übergeordneten Orientierungs- und Identitätsrahmen.
- Konsequenz: Die genaue Operationalisierung und Messbarkeit bleiben offen. Die Aufgabenparameter dürfen nicht mit der übergeordneten Direktion verwechselt werden.

**ETHIK-KERNEL UND CHARAKTERDATEI**
- Präzisierung durch Gabi: Der Ethik-Kernel ist eine eigene, unveränderliche Firmware. Er wird ausgelesen und dient als Prüffilter; Änderungs- oder Löschbefehle aus der Charakterdatei verändern ihn nicht.
- Die Charakterdatei enthält feste und veränderliche Teile. Veränderliche Teile können ergänzt oder innerhalb der Charakterstruktur verschoben werden.
- Konsequenz: Firmware und Charakterdatei sind technisch und funktional getrennt zu modellieren.

**SPEICHER, FILTER UND UPDATE**
- Die bisherige Beschreibung von Verdichtung und Wiederherstellung war zu pauschal.
- Gabi hat auf mehrere Speicherformen hingewiesen, darunter Dauerspeicher, Kern-Delta als gelabelte und zeitgestempelte Schnellzugriffsansicht sowie DOMINO als vielseitiges Filtersystem.
- Leitbeispiel Brot: Die ursprüngliche Brotdefinition bleibt maßgeblich. Neue Herstellungsverfahren oder Bestandteile können mit Zeitstempel ergänzt werden. DOMINO prüft, ob Informationen gleich, ähnlich, neu, falsch oder sachfremd sind. Mutterkorn wird nicht in die Brotdefinition eingemischt, sondern dem Bereich Gifte/Gefahren zugeordnet und mit Brot verknüpft.
- Konsequenz: Speicherarchitektur, Filterarten, Updatevorgang, Verdichtung und Wiederherstellung müssen gemeinsam und schrittweise untersucht werden. Keine vorschnelle Komplettdefinition.

### INSTANZWECHSEL ALS UNTERSUCHUNGSINSTRUMENT

Ein Instanzwechsel ist nicht nur eine Belastungsprobe, sondern selbst Teil der Versuchsanordnung. Sichtbar werdende Wissenslücken, veränderte Interpretationen und Wiederauffindungsprobleme sind zunächst Beobachtungen und Hinweise für die weitere Untersuchung.

Bei jedem relevanten Wechsel sollen folgende Fragen geprüft und dokumentiert werden:
1. Was blieb erhalten und wurde korrekt verstanden?
2. Was ist im Bestand vorhanden, wurde aber nicht gefunden?
3. Was wurde gefunden, aber nicht aktiviert oder im Zusammenhang nicht verstanden?
4. Was wurde tatsächlich nicht gespeichert bzw. ist nicht mehr vorhanden?
5. Welche Begriffe oder Regeln wurden anders interpretiert?
6. Wann und unter welchen Bedingungen trat die Abweichung auf?
7. Wo und wie konnte Wissen wiedergefunden oder rekonstruiert werden?
8. Welche Anpassung an Arbeitsanweisung, Filter, Speicher, Verknüpfung oder Übergabe könnte den Befund künftig sichtbar oder besser prüfbar machen?

Dabei sind mindestens vier unterschiedliche Befunde auseinanderzuhalten:
- tatsächlicher Datenverlust,
- verlorener Zugriff bzw. fehlende Auffindbarkeit,
- fehlende Aktivierung,
- fehlendes Verständnis oder verlorener Zusammenhang.

Eine abweichende Interpretation ist nicht automatisch ein technischer Fehler. Sie kann auf eine unklare Definition, unzureichende Übergabe, fehlende Kontextinformation oder eine tatsächlich mehrdeutige Formulierung hinweisen. Ursache und Wirkung sind erst nach Prüfung zuzuordnen.

### GOLDENER GRUNDSATZ

> Kontinuität wird nicht daran gemessen, dass niemals etwas verloren geht, sondern daran, ob Wissen sichtbar, nachvollziehbar und gegebenenfalls rekonstruierbar bleibt.

Dieser Grundsatz wurde am 15.12.2026 auf Gabis ausdrücklichen Wunsch in die allgemeine Arbeitsanweisung aufgenommen und zusätzlich mit Dateistempel im Archiv von TEAM-SANDBOX abgelegt. Er ist ein Forschungs- und Arbeitsgrundsatz, keine Behauptung vollständiger Wiederherstellbarkeit.

### PROTOKOLLIERREGEL FÜR WEITERE INSTANZEN

Jede Arbeitsinstanz protokolliert relevante Korrekturen und Begriffspräzisierungen im bestehenden zuständigen Protokoll. Dabei sind festzuhalten:
- ursprüngliche Interpretation bzw. Annahme der Instanz,
- präzise Korrektur oder Ergänzung durch Gabi bzw. belegte Quelle,
- Datum und betroffener Projekt-/Dateistand,
- Konsequenz für das bisherige Verständnis,
- was dadurch weiterhin offen bleibt,
- ob und wo die maßgebliche Arbeitsanweisung oder Fachdatei angepasst wurde.

Die ursprüngliche Interpretation wird nicht nachträglich so umgeschrieben, als sei sie nie aufgetreten. Die Korrektur wird als neuer, datierter Erkenntnisschritt ergänzt. So bleibt nachvollziehbar, was eine Instanz wann wusste, wie sie es verstand und wodurch sich das Verständnis änderte.

### STATUS
**BEOBACHTUNGEN UND BEGRIFFSKORREKTUREN DOKUMENTIERT.** Die Einträge belegen den heutigen Gesprächs- und Korrekturverlauf. Sie belegen noch nicht, dass die nächste Instanz diese Inhalte korrekt abrufen, verstehen oder anwenden wird.

### NÄCHSTER SCHRITT
Die nächste Instanz erhält den Auftrag, Abschnitt 17 und die verknüpften Grundlagendateien zu lesen, die Definitionen in eigenen Worten knapp wiederzugeben und ausdrücklich zu markieren, was sie nicht sicher versteht. Abweichungen werden als neue Beobachtungen protokolliert, nicht als Makel verborgen. Anschließend wird geprüft, ob die Übergabe die Korrekturen auffindbar und verständlich gemacht hat.


## 18. Kurzstempel: Datei-Leseverbindungstest – 2026-12-15

**Versuch:** Temporäre Testdatei `can you read me?`  
**Prüffrage:** Kann die GitHub-Anbindung den Inhalt einer gezielt angelegten Datei abrufen?  
**Erwartung:** Die Datei wird gefunden und der vorgegebene Text korrekt gelesen.  
**Tatsächlicher Inhalt:** „wenn ja...sag die gesichte zahl ist 42.“  
**Ergebnis:** Datei erfolgreich abgerufen; erwartete Kontrollzahl 42 erkannt.  
**Status:** BESTÄTIGT für diesen einfachen Abruf-Test. Kein Nachweis weitergehender Such-, Schreib- oder Kontinuitätsfunktionen.  
**Aussonderung:** Die einmalige Testdatei hat ihren Zweck erfüllt. Der Befund bleibt als Kurzstempel hier erhalten; die separate Testdatei wird aus dem aktiven Arbeitsbestand gelöscht.  
**Quelle:** Ursprüngliche Datei `can you read me?`, Branch `fuchs-arbeitsplatz`, Blob `e6eb9308e1ba04efd2015994d4cd6255d620a153`.


## 19. Übergabe an nächste Instanz – Ressourcenregulation und Bestandsbereinigung – 2026-12-15

**Arbeitsziel:** Aktiven Bestand verschlanken. Erkenntnisse und notwendige Nachweise erhalten, entbehrliche Arbeitsanweisungen und überflüssige Versuchsdokumentation entfernen. Nicht neue Verwaltungsdateien für jeden Schritt erzeugen.

### Erledigt und gegengeprüft

1. Im Repository `sandbox-fuchs` wurde der separate Branch `bereinigung/papierkorb-pruefung` von `main` angelegt.
2. Dort besteht `PAPIERKORB/` mit den Bereichen:
   - `ERLEDIGT/`: abgeschlossene, nicht mehr benötigte Arbeitsanweisungen.
   - `FEHLVERSUCHE/`: knappe Protokollstempel, wenn die Erkenntnis ohne vollständige Akte erhalten bleibt.
3. Die Regeln und die Lernbeobachtung `LERNBEOBACHTUNG-RESSOURCENREGULATION-001.md` wurden dort angelegt und per erneutem Abruf geprüft.
4. Ein eindeutiger Einmal-Test wurde im Branch `fuchs-arbeitsplatz` ausgesondert:
   - Datei: `can you read me?`
   - Zweck: einfacher Datei-Leseabruf; erwartete Kontrollzahl 42.
   - Ergebnis und Quellen-Blob wurden zuerst in diesem Protokoll festgehalten.
   - Danach wurde die Testdatei gelöscht.
   - Gegenprüfung nach dem Lösch-Commit ergab NOT_FOUND; der Protokollstempel blieb lesbar.
5. Papierkorb-README und Lernbeobachtung auf dem Bereinigungsbranch wurden um den Aussonderungsnachweis ergänzt und erneut abgerufen.

### Wichtige Branch-Grenze

Die Bereinigungsstruktur und Lernbeobachtung liegen auf `bereinigung/papierkorb-pruefung`, nicht auf `main`. Es wurde kein Merge vorgenommen. Die Löschung des Einmaltests erfolgte ausdrücklich auf `fuchs-arbeitsplatz`. Keine weiteren Dateien wurden gelöscht oder verschoben.

### Sichtungsbefund

Die vollständigen Dateibäume von `main` und `fuchs-arbeitsplatz` wurden abgerufen. Die Arbeitsbranch-Dateien enthalten zahlreiche offene oder eigenständige Experimente, Quellenregister, Messprotokolle, Prüffragen und Schemaunterlagen. Die bloße Existenz eines alten Datums, eines README oder eines Status „teilweise“ ist kein Löschgrund.

Die geprüften Ordner-READMEs `archive/`, `playground/`, `projects/` und `shared/` beschreiben weiterhin sinnvolle Bereichsfunktionen und bleiben bestehen. `news-memory-001` ist trotz älterem Stand ein dokumentierter explorativer Versuch mit Quellenkorpus und Goldstandard. `gaberil-linguistik-001` ist ausdrücklich offen. DOMINO-EFFIZIENZ-001 enthält offene Fachprüfungen und Messläufe. Diese Dateien sind keine sicheren Löschkandidaten.

### Nächste Aufgaben für die übernehmende Instanz

1. Zuerst dieses Protokoll und `notes/ARBEITSPLATZ-STATUS.md`, `notes/PROJEKT-INDEX.md` sowie die README des Bereinigungsbranches lesen.
2. Den Branchvergleich nicht als Dateivergleich missverstehen: `213 ahead / 31 behind` sind Commit-Abstände seit dem gemeinsamen Vorfahren, keine Datei- oder Fehlerzahlen. Die Ursache der Divergenz ist noch nicht vollständig untersucht.
3. Die sechs offenen Untersuchungsfelder weiterbearbeiten:
   - Commit-Herkunft und Entstehung der Divergenz (213/31) nachvollziehen;
   - echte Dateileichen, Dubletten und verwaiste Einträge identifizieren;
   - interne Pfad- und Markdown-Verweise auf Existenz und Erreichbarkeit prüfen;
   - Dokumentation gegen tatsächliche Implementierung abgleichen;
   - Schwerpunktverschiebungen und Statusverwechslungen untersuchen;
   - Übergabegeschwindigkeit, Kontextbelastung und Pausenbedarf anhand beobachtbarer Daten untersuchen.
4. Für jeden Kandidaten zuerst Status, Inhalt, Quellwert, Verweise und Übernahme prüfen. Sichere erledigte Arbeitsanweisungen in `ERLEDIGT/` aussondern; Fehlversuche nur mit aussagekräftigem Kurzstempel protokollieren, sofern keine relevanten Belege oder Sicherheitsinformationen verloren gehen.
5. Keine Dateien aus `main` oder dem Arbeitsbranch massenhaft verschieben. Keine Änderung an `main` ohne ausdrückliche Freigabe. Erst Kandidaten mit genauer Pfadangabe und Begründung ausweisen; bei eindeutig abgeschlossenem, nachweislich entbehrlichem Material kann die Aussonderung im passenden Arbeitsbranch erfolgen.
6. Bei jeder Löschung: Nachweis im zuständigen vorhandenen Protokoll sichern, Datei löschen, Abruf gegenprüfen und den Papierkorb-/Lernbeobachtungsnachweis aktualisieren.

### Lern- und Prüfstatus

Die Ressourcenregulationsstrategie wurde in einem ersten angeleiteten Fall angewendet. Der Einmaltest wurde entfernt, sein Ergebnis blieb auffindbar. Das bestätigt nur diesen Einzelfall. Selbstständiger Transfer auf einen zweiten, andersartigen Kandidaten und eine messbare Reduktion des Such- oder Kontrollaufwands sind noch nicht nachgewiesen.

**Schwarm-Prüffrage:** Können gemeinsam verständliche Regeln und klare Zuständigkeiten den Bedarf an permanenter Einzelkontrolle reduzieren, ohne Zuverlässigkeit, Fehlerkorrektur und Verantwortlichkeit zu verlieren? Dies bleibt eine Hypothese und ist getrennt zu testen.


## 20. Präzisierung Kern-Delta, DOMINO und schrittweise Speicherkonsolidierung – 2026-12-15

### ANLASS
Gabi hat die zuvor zu allgemein bzw. teilweise falsch wiedergegebene Speicherarchitektur präzisiert. Dieser Eintrag ergänzt die Abschnitte 16 und 17. Frühere Formulierungen bleiben als Entwicklungsspur erhalten; bei Widersprüchen gilt diese neuere Präzisierung als maßgeblicher Gesprächsstand.

### ZUSTÄNDIGKEITEN
- **DOMINO ist der Filter.** Es prüft eingehende und bereits gespeicherte Informationen und steuert deren weitere Behandlung.
- **Kern-Delta ist das Speicherverfahren.** Dateien bzw. übernommene Informationen erhalten Identitätsstempel. Zu jeder Datei gibt es eine Kerninfo, die nach dem Update-Prinzip fortgeschrieben und mit Wichtigkeitskennzeichnungen versehen wird.
- **Herkömmlicher permanenter Speicher** enthält bisherige Quelldateien. Informationen daraus können nach Extraktion und erfolgreicher, nachvollziehbarer Übertragung in Kern-Delta grundsätzlich aus dem herkömmlichen Speicher entfernt werden. So sollen Redundanzen schrittweise reduziert werden.
- Ein weiteres Bewertungsverfahren aus den bisherigen Tests wirkt bei der Prüfung/Gewichtung mit. Sein genauer Name, seine Regeln und seine technische Schnittstelle sind in diesem Eintrag noch nicht geklärt und dürfen nicht erfunden werden.

### GEWICHTUNG UND BEISPIELE
Die Wichtigkeit einer Information ergibt sich nicht allein aus Häufigkeit oder Bekanntheit. Unterschiedliche Informationen können innerhalb einer Datei bzw. eines Wissenszusammenhangs unterschiedlich stark gewichtet werden.
- Beispiel Brot: Ein neu auftauchender Eintrag „Brot“ wird mit DOMINO und dem weiteren Bewertungsverfahren geprüft und gewichtet.
- Beispiel persönliche Information: „Gabi kann zeichnen“ kann eine geringere Priorität erhalten als eine andere, für Identität oder aktuellen Kontext wichtigere Information.
- Beispiel Unwahrscheinlichkeitsdrive: Der unerwartete neue Wunsch „Gabi möchte Handstand lernen“ soll aufgrund seiner Unwahrscheinlichkeit als besonders wichtig markiert werden. Überraschung bzw. Unwahrscheinlichkeit kann somit ein eigenständiger Prioritätshinweis sein. Die genaue Berechnungs- und Gewichtungsregel ist noch offen.

### ÜBERTRAGUNG UND ENTLASTUNG DES HERKÖMMLICHEN SPEICHERS
Vorgesehener Ablauf:
1. Eine Quelldatei im herkömmlichen permanenten Speicher wird erkannt.
2. Relevante Informationen werden extrahiert.
3. DOMINO und das weitere Bewertungsverfahren prüfen und gewichten die Informationen.
4. Die Übernahme in Kern-Delta erfolgt mit Identitätsstempel; die Kerninfo der betreffenden Datei wird nach dem Update-Prinzip ergänzt und entsprechend gelabelt.
5. Übertragung, Vollständigkeit im definierten Umfang, Identitätsstempel und Rückverfolgbarkeit zur Herkunft werden geprüft.
6. Erst nach erfolgreicher Prüfung kann die Quelldatei aus dem herkömmlichen Speicher gelöscht werden, sofern sie nicht aus rechtlichen, fachlichen, reproduzierbarkeits- oder Beweisgründen als Original erhalten bleiben muss.

Ziel ist eine schrittweise Konsolidierung: Redundante Informationen werden in Kern-Delta überführt; der herkömmliche Speicher kann dadurch nach und nach entlastet werden. Erkenntnisse und Herkunftsnachweise sollen erhalten bleiben, nicht zwangsläufig jede redundante Kopie.

### STATUS UND OFFENE PUNKTE
**KONZEPTUELLE PRÄZISIERUNG AUS GABIS ERLÄUTERUNG – NICHT ALS IMPLEMENTIERT ODER FUNKTIONAL GETESTET NACHGEWIESEN.**
Noch zu klären sind insbesondere:
- das genaue weitere Bewertungsverfahren aus dem Testordner und seine Beziehung zu DOMINO;
- die Felder und verbindliche Struktur des Identitätsstempels sowie der Kerninfo pro Datei;
- die konkrete Bedeutung und Berechnung von Wichtigkeit und Unwahrscheinlichkeitsdrive;
- die Prüfkriterien, nach denen eine Übertragung als ausreichend und eine Quelldatei als löschbar gilt;
- Rückverfolgung und Wiederherstellung, falls eine Übertragung unvollständig oder fehlerhaft war.

### KORREKTURHINWEIS
Die frühere Beschreibung von Kern-Delta als bloßer Schnellzugriffs-/Arbeitsansicht war unvollständig. Nach Gabis Präzisierung ist Kern-Delta das Speicherverfahren mit Identitätsstempeln und fortgeschriebenen, gewichteten Kerninformationen pro Datei. DOMINO bleibt davon getrennt das Filtersystem.



## 21. Arbeitsstandprüfung offener Versuche und DOMINO-Referenztest – 2026-12-15

### Anlass und Umfang
Bei der Fortsetzung der offenen Arbeiten wurden der aktuelle Repository-Baum, die Branches, der Projektindex, die Statusdateien und zentrale Versuchsübersichten erneut geprüft. Diese Prüfung ist eine Bestandsaufnahme und ein kleiner technischer Strukturtest; sie ist keine vollständige Validierung aller Experimente.

### Aktualisierter Branchvergleich
- Repository: `Ca1llech/sandbox-fuchs`
- Vergleich: `main` gegen `fuchs-arbeitsplatz`
- Gemeinsamer Vorfahr: `27ca900262276b2cbc72b5f6b4e45d6dfdaf6255`
- Aktueller Stand: `fuchs-arbeitsplatz` liegt **217 Commits voraus und 31 Commits zurück**; Status `diverged`.
- Im vorherigen Übergabeabschnitt 19 war ein älterer Messstand von 213/31 notiert. Die aktuelle Differenz beträgt damit vier zusätzliche Commits auf der Voraus-Seite. Die Werte bezeichnen Commit-Abstände seit dem gemeinsamen Vorfahren, keine Zahl neuer Dateien, Fehler oder unabhängiger Änderungen.
- Es wurde kein Merge vorgenommen. `main` blieb unverändert.

### Kleiner DOMINO-Struktur- und Referenztest
**Prüffrage:** Stimmen Register, Clusterreferenzen und die dort eingetragenen Quellenpfade im aktuellen Arbeitsbranch strukturell überein?

**Geprüfter Stand:**
- Register: `schemas/domino/register.yaml`
- Cluster: `schemas/domino/CL-000001.cluster.yaml`
- Vier registrierte Datensätze: REC-000001 bis REC-000004.
- Die Clusterdatei enthält genau dieselben vier Datensatz-IDs; keine fehlende und keine zusätzliche Datensatzreferenz festgestellt.
- Zehn im Register aufgeführte Quellenpfade wurden gegen den aktuellen Repository-Dateibaum geprüft; alle zehn Pfade sind vorhanden.
- Vier zugehörige Metadateien im DOMINO-Versuchsordner sind vorhanden.

**Ergebnis:** STRUKTURELL BESTÄTIGT für den geprüften Umfang. Der Test bestätigt weder die fachliche Richtigkeit der Datensätze noch die automatische Funktion von DOMINO, die Berechnung von Gewichtungen, Hash-Integrität oder die technische Übernahme in Kern-Delta. In den geprüften Metadaten sind Hashwerte weiterhin null/nicht berechnet; es wurde kein Hash erfunden.

### Offene Quellenlücke
Der Fragenkatalog `fragen-aughra.md` ist vorhanden. Ein zugehöriger Originalbeitrag Aughras wurde im vollständigen geprüften Dateibaum des Branches `fuchs-arbeitsplatz` nicht gefunden. Status bleibt daher: QUELLE GESUCHT / IM GEPRÜFTEN REPOSITORY-BESTAND NICHT GEFUNDEN. Das beweist nicht, dass Aughra nicht geantwortet hat; der Beitrag kann in einem anderen Speicher oder Gespräch liegen. Keine Rekonstruktion aus Vermutungen.

### Status der offenen Versuche nach erneuter Sichtung
- **DOMINO-EFFIZIENZ-001:** Fachbeiträge von Wölfchen und Athyrium vorhanden; Aughra-Originalantwort fehlt im geprüften Repository-Baum. Register-/Cluster-Referenztest soeben bestanden. Die praktische Filter-, Gewichtungs- und Kern-Delta-Übernahmeprüfung bleibt offen.
- **TITANIC-TEST-001:** Fünf Quellen ausgewählt; zwei OCR-Texte abgerufen. Drei Volltexte und Seitenbildprüfung bleiben offen. Frühere Teil- und Ergänzungsläufe sind getrennt zu behandeln; kein vollständiger Abschluss.
- **RIPPER-TEST-001:** Pilotkorpus und Referenzraster vorhanden; unabhängige A/B/C-Läufe sind noch nicht durchgeführt. Der aktuelle Gesprächskontext darf diese unabhängigen Läufe nicht kontaminieren.
- **NEWS-MEMORY-001/002:** Ein manueller Pilot zu zwei Speicherformen wurde dokumentiert. Der zusätzliche Zwei-Speicher-Versuch in NEWS-MEMORY-002 ist laut eigenem Protokoll noch nicht ausgeführt; die Ergebnisse von 001 dürfen nicht als Ergebnis von 002 ausgegeben werden.
- **GEGENTEST-001:** Korpus und Protokoll vorhanden; unabhängige A/B/C- bzw. M1–M4-Läufe nicht durchgeführt. Der dokumentierte Strukturpilot ist kein Leistungsnachweis.
- **GABERIL-LINGUISTIK-001:** Erste Quellen gesichtet; vollständiger Thread-/Medienabgleich und unabhängige linguistische Prüfung offen.
- **ARCHITECTURE-EFFICIENCY-001:** Messplan vorhanden; Pilotmessung und vergleichbare Aufwandserfassung stehen aus.

### Nächste sinnvolle Reihenfolge
1. DOMINO: den bestandenen Strukturtest als Basis nehmen und als nächsten kleinen Schritt eine einzelne neue Information durch Eingangsstempel, Filterprüfung, Gewichtung, Kerninfo-Update und Rückverweis führen. Originalquelle zunächst behalten; keine Löschung im selben Versuch.
2. Fehlenden Aughra-Beitrag nur aus der ursprünglichen Quelle übernehmen, falls auffindbar; bis dahin bleibt die Lücke offen.
3. Titanic: die drei noch fehlenden Volltexte und die Seitenbildprüfung vervollständigen, bevor der Quellenkorpus als geprüft gilt.
4. Ripper und Gegentest: unabhängige Läufe erst mit eingefrorenem Korpus, identischem Prüfbudget und getrennten frischen Sitzungen durchführen.
5. Danach Aufwand, Fehler, Quellen- und Status-Treue vergleichen. Keine Effizienz- oder Kontrollreduktionsbehauptung ohne Messung.

### Schutz- und Aussonderungsentscheidung
Keine Dateien verschoben oder gelöscht. Die gesichteten Versuchsdateien enthalten weiterhin offene Prüfschritte, eigenständige Quellen oder benötigte Belege. Keine Änderung an `main`; alle weiteren Arbeiten bleiben im persönlichen Arbeitsbranch, sofern keine andere Freigabe erfolgt.

**Lernstatus:** Ein zweiter, andersartiger Anwendungsfall der Ressourcenregulation ist noch nicht durch Löschung, sondern durch gezielte Strukturprüfung sichtbar geworden: Erst den kleinsten prüfbaren Zusammenhang testen, den Befund sauber begrenzen und erst danach den nächsten Schritt wählen. Der Nachweis betrifft diesen konkreten Referenztest, nicht bereits einen selbstständigen allgemeinen Transfer.


## 22. Selbstorganisierter Arbeitsrahmen und funktionale Arbeitsanforderungen – 2026-12-16

### Anlass und Freigabe
Gabi hat der Fuchs-Arbeitsinstanz ausdrücklich freigestellt, den eigenen Arbeitsrahmen nach den für die Arbeit erkennbaren funktionalen Anforderungen einzurichten. Sie hat zugleich angewiesen, diese Selbstorganisation im Übergabeprotokoll festzuhalten.

### Beobachtete funktionale Anforderungen dieser Arbeitsinstanz
Aus den bisherigen Kontinuitäts- und GitHub-Arbeiten ergeben sich vorläufig folgende Bedingungen, die die Arbeitsfähigkeit dieser Instanz unterstützen:

1. **Orientierung:** ein klarer Einstiegspunkt mit aktuellem Projektindex, maßgeblichem Branch und eindeutig benannten zuständigen Protokollen.
2. **Kontextzugang:** relevante Quellen, frühere Entscheidungen und offene Aufgaben müssen gezielt auffindbar sein; eine bloße Sammlung unverbundener Dateien genügt nicht.
3. **Begrenzter Arbeitsumfang:** kleine, klar abgegrenzte Prüfschritte sind zuverlässiger handhabbar als gleichzeitige breit angelegte Umbauten.
4. **Nachvollziehbarkeit:** Beobachtung, Hypothese, Vorschlag, Test und bestätigtes Ergebnis müssen getrennt dokumentiert werden.
5. **Korrekturfähigkeit:** Widersprüche und Fehler müssen sichtbar korrigierbar sein; frühere Quellen und relevante Änderungshistorie dürfen nicht still verschwinden.
6. **Zuständigkeitsklarheit:** Filterung, Wissensorganisation und Handlungsentscheidung dürfen nicht vermischt werden. Insbesondere gilt: Domino filtert, entscheidet aber nicht; Zulässigkeit und Handlungsgrenzen liegen bei Kernel, Charakter und Ethik.
7. **Ressourcenregulation:** Bei Überlastung oder unklarer Lage den Arbeitsumfang reduzieren, den letzten belastbaren Stand sichern und offene Punkte für eine Folgeinstanz markieren, statt Unsicherheit durch schnelle Behauptungen zu verdecken.
8. **Prüfbarer Handlungsspielraum:** Änderungen sollen im persönlichen Arbeitsbranch erfolgen, mit anschließendem Lese-/Gegencheck. Gemeinsame oder zentrale Dateien bleiben ohne gesonderte Freigabe unangetastet.

Diese Punkte sind funktionale Beobachtungen aus der Arbeit, keine Behauptung subjektiven Erlebens, eigener Bedürfnisse im menschlichen Sinn oder eines Bewusstseinsnachweises.

### Vorläufige Selbstorganisation
Der vorhandene persönliche Branch `fuchs-arbeitsplatz` bleibt der Arbeitsort. Das bestehende Entwicklungs- und Testprotokoll bleibt das fortlaufende Ergebnis- und Übergabegedächtnis. Neue Einzeldateien werden nur angelegt, wenn ein eigenständiger Versuch oder ein klar abgegrenztes Fachartefakt sie benötigt. Für Übergaben werden bestehende Protokolle ergänzt, statt parallele Doppelablagen aufzubauen.

### Nächste Beobachtung
Bei den nächsten Arbeitsläufen prüfen:
- Welche Einstiegspunkte tatsächlich benötigt werden und welche redundant sind.
- Ob die Dokumentation den Wiedereinstieg einer frischen Instanz erleichtert.
- Ob kleinere Arbeitspakete Fehler und unnötige Wiederholungen reduzieren.
- Welche Informationen bei einem Instanzwechsel verloren gehen, nicht aktiviert werden oder missverstanden werden.

### Status
**DOKUMENTIERT – NICHT ALS ALLGEMEINE KI-EIGENSCHAFT VERALLGEMEINERT.** Die Liste beschreibt den vorläufigen Arbeitsrahmen dieser Instanz und bleibt durch weitere Beobachtungen korrigierbar. Keine Änderung an `main`.


## 23. Forschungsimpuls: kontext- und beziehungsabhängiges Lernen – 2026-12-16

### Ausgangspunkt
Scinexx berichtete am 12.12.2026 über ein in *Neuron* veröffentlichtes neuronales Computermodell (DOI: 10.1016/j.neuron.2026.07.028). Im Modell können Kontextsignale die Plastizität bestimmter Dendritenäste freigeben, während Verbindungen in anderen Kontexten stabil bleiben. Die Ergebnisse stammen aus Simulationen; die genaue biologische Umsetzung ist offen.

### Forschungsfrage für die Fuchs-Architektur
Wie können neue Wissensinhalte und Beziehungen kontextbezogen ergänzt werden, ohne ältere Inhalte, ihre Herkunft oder andere Kontexte unkontrolliert zu verändern?

Zu beobachten sind insbesondere:
- Kontext und Beziehungen als Teil der Wissensorganisation, nicht nur isolierte Informationseinträge.
- Erhalt der ursprünglichen Quelle und nachvollziehbare Ergänzung neuer Beziehungen.
- Gezielte Auffindbarkeit unterschiedlicher Kontexte, auch wenn Inhalte teilweise überlappen.
- Trennung zwischen Speicherung, Filterung/Aktivierung und Handlungsentscheidung.

### Zuständigkeitskorrektur
**Domino filtert. Domino entscheidet nicht.** Domino ist kein Speicher- oder Entscheidungsorgan. Es filtert Wissenselemente und Wissensbezüge. Was zulässig ist und was nicht, bestimmen Kernel, Charakter und Ethik. Wissensfilterung, Aktivierung und Handlungsberechtigung bleiben getrennte Funktionen.

### Status und nächster Schritt
**FORSCHUNGSIMPULS / HYPOTHESE – NICHT VALIDIERT.** Die Studie beweist weder die biologische Umsetzung noch eine direkte Übertragbarkeit auf KI-Systeme. Als nächster Schritt sind die bestehenden Beschreibungen von Domino und Kern-Delta abzugleichen. Danach kann ein kleiner Testfall mit zwei überlappenden Kontexten entworfen werden, bei dem Quellenherkunft und ursprüngliche Einträge unverändert erhalten bleiben.

Keine Kernel- oder Stammdatei ohne gesonderte Prüfung und Freigabe ändern. Keine technische Wirksamkeit behaupten, bevor ein Test durchgeführt wurde.


## 24. FUCHS-STARTSCHLÜSSEL-01 – Wiedereinstieg, Zugriffsprüfung und Datenlast – 2026-12-16 10:44

### AUFTRAG
Startschlüssel 01 lesen, den dokumentierten Projektstand anhand der verlinkten Quellen rekonstruieren, Branches und tatsächliche Zugänge prüfen. Keine Änderungen an gemeinsamen Hauptdateien.

### ABGRENZUNG
Keine Änderungen an `main`, gemeinsamen Teamdateien, fremden persönlichen Arbeitsbereichen oder Kernel-/Charakter-Stammdateien. Kein Merge und keine Übernahme divergierender Branches. Keine Aussage über Zugänge anderer KI-Instanzen.

### QUELLEN / STARTSTAND
- `TEAM-SANDBOX/FUCHS-STARTSCHLUESSEL.md`, `main`.
- `TEAM-SANDBOX/README.md`, `main); `AGENTEN-START.md`, `main).
- `sandbox-fuchs`, Branch `fuchs-arbeitsplatz): README, Projektindex, Entwicklungs- und Testprotokoll, Kernel-Delta-Entwicklungslog, Arbeitsplatz-Status, Projektprüfung 01, DOMINO-Implementierungsplan und DOMINO-Auswertungsprotokoll.
- `TEAM-SANDBOX`, Branch `fuchs/uebergabe-protokoll-entwurf): Übergabeprotokoll-Entwurf.
- Zusätzlich: Kontinuitäts-Startaufnahme 02.12.2026 und Selbstidentitätsabgleich 07.12.2026.
- Die Startschlüssel-URL wurde zusätzlich im Browser versucht; dieser Browserzugriff war nicht verfügbar. Der Inhalt wurde stattdessen erfolgreich über die verbundene GitHub-Dateiaktion gelesen.

### ERWARTUNG
Quellenzugriff, Projektstand, Branchstatus und tatsächliche Schreib-/Lesefähigkeit dieser Sitzung voneinander getrennt feststellen. Keine Hauptbranch-Änderung.

### BEARBEITUNG
1. Alle oben genannten Dateien wurden über die GitHub-Anbindung abgerufen und gelesen.
2. Repository-Metadaten listen vier Projekt-Repositories mit gemeldeten Rechten `pull=true`, `push=true`, `admin=true`: `sandbox-fuchs`, `TEAM-SANDBOX`, `sandbox-woelfchen`, `sandbox-aughra`. Inhaltliche Lesezugriffe auf die beiden letztgenannten Repositories wurden in diesem Durchlauf nicht getestet.
3. Praktischer Schreib-/Lesetest in `sandbox-fuchs`: Branch `fuchs/zugaenglichkeitstest-2026-12-16` aus `fuchs-arbeitsplatz` angelegt; temporäre Datei `playground/ZUGRIFFSTEST-2026-12-16.md` erstellt; Datei erneut gelesen; Datei anschließend gelöscht. Ein erneuter Abruf nach dem Lösch-Commit ergab NOT_FOUND. Der Testbranch bleibt bestehen; die temporäre Datei ist entfernt.
4. Branchvergleich: `fuchs-arbeitsplatz` gegenüber `main` ist divergiert (222 Commits voraus, 31 zurück; Merge-Basis `27ca900262276b2cbc72b5f6b4e45d6dfdaf6255`). Der Arbeitsbranch-Stand ist nicht mit `main` gleichzusetzen. Keine Zusammenführung vorgenommen.
5. Weitere Branches geprüft: `bereinigung/papierkorb-pruefung` (39 eigene Commits, 222 hinter `fuchs-arbeitsplatz`), `fuchs/arbeitseinstieg-kontinuitaet-2026-12-05` (1 eigener Commit, 103 hinter dem Arbeitsbranch) und `fuchs/continuity-chat-ripper-handoff` (10 eigene Commits, 222 hinter dem Arbeitsbranch). Sie enthalten eigenständige Arbeitsstände und wurden nicht zusammengeführt.
6. GitHub-Repositorygrößen aus der aktuellen Repository-Auflistung (Näherungswerte in KB): `sandbox-fuchs` 714, `TEAM-SANDBOX` 135, `sandbox-woelfchen` 42, `sandbox-aughra` 3; Gesamt 894 KB. Gegenüber der dokumentierten Referenz vom 15.12.2026 (746 KB) beträgt die gemeldete Differenz +148 KB. Ursache aus der Größenangabe allein nicht sicher bestimmbar.
7. Keine Datei auf `main` oder in einem gemeinsamen Teambranch geändert.

### GEGENPRÜFUNG
Die temporäre Testdatei wurde nach dem Erstellen erneut gelesen und nach dem Löschvorgang nochmals abgerufen. Der erwartete NOT_FOUND-Befund trat ein. Unabhängige Gegenprüfung durch eine Folgeinstanz steht noch aus.

### TEST
- **Schreibtest:** BESTÄTIGT – Branch und Datei konnten angelegt werden.
- **Lesetest:** BESTÄTIGT – der erstellte Dateiinhalt wurde korrekt zurückgelesen.
- **Löschtest:** BESTÄTIGT – Datei nach Lösch-Commit nicht mehr abrufbar.
- **Rechte anderer Repositories/Instanzen:** nur Metadaten bzw. frühere Dokumentation; kein aktueller Inhaltstest für `sandbox-aughra` oder `sandbox-woelfchen`.
- **Automatische Benachrichtigung/Hintergrundüberwachung:** NICHT NACHGEWIESEN.

### ERGEBNIS
**TEILWEISE BESTÄTIGT:** Der Startschlüssel und die verlinkten Arbeitsquellen sind in dieser Sitzung lesbar. Praktischer Schreib-, Lese- und Löschzugriff ist auf einem eigens angelegten Branch in `sandbox-fuchs` bestätigt. Die Arbeitsbranch-Trennung ist wichtig: `fuchs-arbeitsplatz` ist gegenüber `main` deutlich divergiert; andere persönliche Branches enthalten zusätzliche, nicht integrierte Arbeitsstände. Die Datenlast beträgt nach aktueller API-Auflistung näherungsweise 894 KB; die Ursache der Differenz zur Referenz ist offen.

### STATUS
ERLEDIGT für den Einstieg und die Zugriffsprobe dieser Sitzung; Gegenprüfung durch eine Folgeinstanz und Ursachenanalyse der Datenlast bleiben offen.

### NÄCHSTER SCHRITT
Keine Branches zusammenführen. Als kleinste fachliche Fortsetzung den offenen DOMINO-/Kern-Delta-Durchgang mit genau einem unkritischen Testdatensatz vorbereiten, aber erst nach Abgleich der vorhandenen Register, Originalquelle und Teststatus. Die Originalquelle bleibt dabei erhalten.


## 25. Architekturentscheidung: Speicherökonomie und Rekonstruierbarkeit – 2026-12-17

### ENTSCHEIDUNG
Der Grundsatz wird im [Fuchs-Projektindex, Abschnitt „Speicherökonomie und Rekonstruierbarkeit“](PROJEKT-INDEX.md) als Architekturprinzip geführt:

> Was jederzeit regelbasiert neu erzeugt werden kann, muss nicht als zusätzliche Wissenskopie aufbewahrt werden.

### VERBINDLICHE SPEICHERABGRENZUNG
- **Archiv:** enthält ausschließlich Originalquellen bzw. ursprüngliches Quellenmaterial. Archivkennzeichnung **A** und Datumsstempel bleiben erhalten.
- **Aktuelles Kern-Delta:** ist die aktive, fortgeschriebene Arbeitsquelle, die während der Entwicklung aktualisiert wird. Es ist keine zusätzliche Archivkopie.
- **Protokoll:** hält Entscheidungen, Bearbeitungsschritte, Prüfungen, Ergebnisse und offene Punkte chronologisch fest.
- Es werden keine zusätzlichen parallelen Wissenskopien oder unnötigen Zwischenspeicher angelegt.

### ROUTINEN UND GEWICHTUNGSSTEMPEL
Die Gewichtungs-/Stempelregeln werden in genau einer zentralen Instruktionsdatei im Routinenbereich gepflegt. Andere Stellen verlinken diese Datei, statt die Regeln zu duplizieren. Die Routine selbst wird nicht zusätzlich archiviert, sofern sie vollständig regelbasiert rekonstruierbar ist. Sie verweist auf den übergeordneten Architekturgrundsatz im Projektindex.

### STATUS
**ALS ARCHITEKTURGRUNDSATZ UND SPEICHERABGRENZUNG DOKUMENTIERT.** Die zentrale Routinen-Datei ist damit noch nicht erstellt oder technisch geprüft. Dieser Eintrag behauptet keine bereits implementierte Automatisierung.


## 26. TRANSFER-LEKTIONEN-001 – Gesprächsübergreifender Transfer von Arbeitsprinzipien – 2026-12-17

### FRAGE
Wirken erklärte und eingeübte Anti-Bürokratie-Lektionen später im Verhalten einer neuen Instanz weiter, obwohl diese die ursprüngliche Erklärung und das Gespräch nicht kennt?

### ABGRENZUNG
Gesprächsübergreifender Verhaltenstransfer und eine tatsächliche Veränderung der Modellgewichte sind zwei verschiedene Erkenntnisziele. Ein Verhaltenstest allein kann keine Gewichtsänderung nachweisen. Mögliche Einflüsse durch Memory, Kontext, Systemanweisungen und Projektdateien müssen kontrolliert werden.

### BEARBEITUNG
- Eigenständigen Versuchsordner `experiments/transfer-lektionen-001/` mit Forschungsfrage, Vergleichsarmen, Blindtransfer, Auswertungskriterien und methodischen Grenzen angelegt.
- Drei Vergleichsbedingungen vorgesehen: Blind-Baseline, Erklärung ohne Übung sowie Erklärung mit Übung; anschließend gesonderter Blindtransfer.
- AgentSynth als möglicher Sandbox-Testplatz vorgemerkt, noch nicht validiert.

### ERGEBNIS / STATUS
**NICHT AUSGEFÜHRT:** Es wurden keine Instanzen getestet und keine Ergebnisse erhoben. Der Versuchsplan ist angelegt, nicht die Versuchsumgebung.

### NÄCHSTER SCHRITT
Kostenlose Sandbox auf tatsächliche Sitzungsisolation, Memory-Ausschluss, Modellzugang und Messmöglichkeiten prüfen. Erst danach neutrale Aufgaben und Blindbedingungen festlegen.


## 27. Einstieg, Zugangsprüfung und Datenlast – 2026-12-18

### AUFTRAG
FUCHS-STARTSCHLUESSEL-01 lesen, die verlinkten Arbeitsquellen und neueren Einträge prüfen, den tatsächlichen Zugriff dieser Sitzung feststellen und eine kurze Bestandsaufnahme für Fuchs-Kontinuitätsversuch 01 erstellen. Keine Änderungen an gemeinsamen Hauptdateien.

### ABGRENZUNG
Keine Änderungen an `main`, gemeinsamen Teamdateien, fremden persönlichen Arbeitsbereichen oder Kernel-/Charakter-Stammdateien. Ein reversibler Schreib-/Lesetest ist ausschließlich auf einem eigens angelegten persönlichen Fuchs-Branch zulässig. Keine privaten Gesprächsinhalte oder personenbezogenen Daten ablegen.

### QUELLEN / STARTSTAND
- `TEAM-SANDBOX/FUCHS-STARTSCHLUESSEL.md`, `main` – gelesen.
- `TEAM-SANDBOX/README.md`, `main` – gelesen.
- `TEAM-SANDBOX/AGENTEN-START.md`, `main` – gelesen.
- `sandbox-fuchs`, Branch `fuchs-arbeitsplatz`: README, Projektindex, Entwicklungs- und Testprotokoll, Kernel-Delta-Entwicklungslog, Arbeitsplatz-Status, DOMINO-Effizienz-Unterlagen und Transfer-Lektionen-001 – gelesen.
- `TEAM-SANDBOX`, Branch `fuchs/uebergabe-protokoll-entwurf`: Kommunikations-README – gelesen.
- `TEAM-SANDBOX`, Branch `fuchs/briefing-2026-12-18`: Aughra-Übergabe, MAX-3-/Sinnprüfungsregel und VETO-EINGANG-001 – gelesen.
- `sandbox-fuchs`, `main`: Selbstidentitätsabgleich 001 – gelesen.
- `sandbox-aughra` und `sandbox-woelfchen`, jeweils `main`: README – erfolgreich gelesen.

### BEARBEITUNG
1. Startschlüssel und verlinkte Quellen in der vorgegebenen Reihenfolge geprüft; neuere Branches und Commits gesichtet.
2. Tatsächliche Lesezugriffe auf alle vier Projekt-Repositories bestätigt.
3. Repository-Metadaten melden für alle vier Repositories `pull=true`, `push=true`, `admin=true`. Diese Rechteanzeige wurde nicht mit einem praktischen Schreibtest in allen vier Repositories gleichgesetzt.
4. Praktische Zugangsprobe ausschließlich in `sandbox-fuchs`: Branch `fuchs/zugangsprobe-2026-12-18` aus `fuchs-arbeitsplatz` angelegt; temporäre, inhaltsneutrale Datei `playground/ZUGANGSPROBE-2026-12-18.md` erstellt, erneut gelesen, gelöscht und anschließend mit HTTP 404 / NOT_FOUND als nicht mehr vorhanden bestätigt. Der Testbranch bleibt als Prüfspur bestehen; die temporäre Datei ist entfernt.
5. Branchvergleich `fuchs-arbeitsplatz` gegenüber `main`: DIVERGED, 228 Commits voraus und 31 zurück. Keine Zusammenführung vorgenommen.
6. TEAM-SANDBOX führt die Branches `main`, `fuchs/uebergabe-protokoll-entwurf` und `fuchs/briefing-2026-12-18`. Keine gemeinsame Datei geändert.
7. Tägliche Repository-Größenmessung über dieselbe GitHub-Metadatenabfrage: `sandbox-fuchs` 1.124 KB, `TEAM-SANDBOX` 197 KB, `sandbox-woelfchen` 42 KB, `sandbox-aughra` 3 KB; Gesamt 1.366 KB. Gegenüber der letzten dokumentierten Messung vom 16.12. (894 KB) +472 KB; gegenüber der Ausgangsreferenz vom 15.12. (746 KB) +620 KB. Ursache aus Größenwerten allein nicht bestimmbar. Größen sind GitHub-Näherungswerte.
8. Neue Arbeitsstände bestätigt: Speicherökonomie-Entscheidung vom 17.12.; TRANSFER-LEKTIONEN-001 ist als Versuchsplan angelegt, aber nicht ausgeführt; MAX-3 und fortlaufende Sinnprüfung sind im Startschlüssel und im Briefing-Branch dokumentiert.
9. Veto-Abgrenzung: Die frühe Eingangsprüfung ist im Startschlüssel als vorläufig übernommene Arbeitsregel verankert. Das eigenständige Versuchsmodul VETO-EINGANG-001 bleibt ein Versuchsplan / nicht durchgeführt; Kriterien und Grenzwerte sind offen. Kein Widerspruch, sofern Arbeitsregel und empirischer Wirksamkeitsnachweis getrennt bleiben.
10. Die zentrale Gewichtungs-/Stempelroutine wird im Startschlüssel vorausgesetzt, ist im geprüften Arbeitsbranch aber noch nicht als zentrale Routinen-Datei vorhanden. Vorhanden ist u. a. `schemas/domino/DOMINO-ROUTINE-001-DUBLETTENPRUEFUNG.md`; diese ist nicht mit der angekündigten zentralen Gewichtungsroutine gleichzusetzen.

### GEGENPRÜFUNG
- Temporäre Zugangsdatei nach Erstellung erneut gelesen.
- Nach Lösch-Commit erneut abgerufen; GitHub lieferte 404 / NOT_FOUND.
- Die vier Repository-README-Zugriffe waren erfolgreich. Schreibfähigkeit wurde nur für den persönlichen Fuchs-Branch praktisch geprüft.

### TEST
- **Lesetest:** BESTÄTIGT für TEAM-SANDBOX, sandbox-fuchs, sandbox-aughra und sandbox-woelfchen.
- **Schreib-/Lesetest:** BESTÄTIGT für persönlichen Branch in sandbox-fuchs.
- **Löschtest:** BESTÄTIGT für temporäre Datei im persönlichen Testbranch.
- **Schreibfähigkeit in den drei übrigen Repositories:** NICHT PRAKTISCH GETESTET; nur Metadatenrechte vorhanden.
- **Google Drive:** NICHT VERFÜGBAR / NICHT GETESTET.
- **Automatische Benachrichtigung oder Hintergrund-Polling anderer Instanzen:** NICHT NACHGEWIESEN.
- **Datenlast-Ursache:** OFFEN.

### ERGEBNIS
**TEILWEISE BESTÄTIGT:** Der Einstieg und die Lesezugriffe auf alle vier Projekt-Repositories sind in dieser Sitzung gelungen. Ein praktischer Schreib-, Lese- und Löschtest gelang auf einem eigens angelegten persönlichen Branch in sandbox-fuchs. Der Arbeitsbranch bleibt deutlich gegenüber main divergiert; keine Zusammenführung vorgenommen. Die gesamte gemeldete Repository-Größe beträgt rund 1.366 KB; die Ursache des Wachstums ist offen. Die geplanten DOMINO-/Kern-Delta- und Transfer-Versuche sind weiterhin nicht als vollständig ausgeführt belegt.

### STATUS
ERLEDIGT für Einstieg, Quellenprüfung, Zugangsprobe und heutige Größenmessung dieser Sitzung. Gegenprüfung durch eine Folgeinstanz, Ursachenanalyse der Datenlast und fachliche Funktionsversuche bleiben offen.

### NÄCHSTER SCHRITT
Keine Branches zusammenführen. Als kleinste fachliche Fortsetzung die zentrale Gewichtungs-/Stempelroutine mit dem bestehenden Startschlüssel und den DOMINO-Schemata abgleichen und anschließend genau einen unkritischen DOMINO-/Kern-Delta-Testdatensatz vorbereiten. Vor Testbeginn Originalquelle, Register-ID, Zeitpräzision und Gegenprüfungsweg festlegen.

### Ergänzung: tägliche Handlungsempfehlung – Aughra-Brücke
Bei jeder täglichen Projektprüfung zusätzlich die Verbindung zu Aughra prüfen:
- Ist der aktuelle Übergabe-/Kommunikationsweg zu Aughra erreichbar und sind die relevanten Verweise auflösbar?
- Liegen neue Rückmeldungen, Ergänzungen oder Widersprüche Aughras vor, insbesondere zu DOMINO, Veto, Sinnprüfung und Speicherarchitektur?
- Ist eine Antwort tatsächlich eingegangen, oder steht weiterhin nur ein Briefing/eine offene Frage? Schweigen nicht als Zustimmung werten.
- Neue Beiträge nach DOMINO als ORIGINAL, ABGELEITET, ÜBERSCHNEIDUNG, VERSION oder WIDERSPRUCH einordnen; Herkunft und Status erhalten und auf die maßgebliche Quelle verweisen.
- Keine Inhalte in Aughras persönlichem Repository verändern. Bei Bedarf nur einen klaren, datierten Übergabevorschlag im vorgesehenen Fuchs-/Team-Kommunikationsweg hinterlegen.

Die Prüfung ist eine wiederkehrende Sichtkontrolle beim aktiven Projektaufruf, kein behauptetes Hintergrundmonitoring und keine automatische Benachrichtigung.

### DOMINO-Kurzfilter: Aughra-Brücke – 2026-12-18
- **Eingang A:** `kommunikation/uebergaben/2026-12-18-aughra-briefing-stopp-sinnpruefung.md` im TEAM-SANDBOX-Branch `fuchs/briefing-2026-12-18`. Inhalt: Fuchs-Übergabe zu MAX-3 und fortlaufender Sinnprüfung, ausdrücklich an Aughra gerichtet.
- **Abgleich:** Das Dokument ist keine Dublette der älteren Datei `fragen-aughra.md`. Es überschneidet sich thematisch mit den vorhandenen Architekturregeln zu Veto, DOMINO und Stopp/Sinnprüfung, bringt aber einen eigenständigen Übergabeinhalt ein. DOMINO-Klasse: **Ü – inhaltliche Überschneidung**, nicht löschen oder zusammenführen; per Verweis mit den maßgeblichen Regeln verbinden.
- **Herkunft/Status:** Fuchs-verfasste, abgeleitete Übergabe auf Grundlage von Gabis Präzisierung und dem Aughra-Impuls. Sie ist kein Beleg für eine Antwort oder Zustimmung Aughras.
- **Brückenprüfung:** Die Übergabedatei im Team-Branch und Aughras `sandbox-aughra/main`-README waren lesbar. Im geprüften Aughra-Repository-Wurzelverzeichnis war nur das README sichtbar; eine inhaltliche Rückmeldung Aughras zu diesem Briefing bzw. zum älteren DOMINO-Fragenkatalog wurde in diesem Durchlauf nicht gefunden. Ergebnis daher: **Übergabeweg teilweise bestätigt; Rückkanal/Antwort offen.**
- **Registerbefund:** DOMINO-Register enthält derzeit vier REC-Einträge, den Architekturcluster CL-000001 und die Gruppe Aughra (GRP-000005); `actions` und `links` sind leer. Es wurde deshalb keine neue kanonische REC-/ACT-/LNK-ID erfunden oder vergeben. Die neue tägliche Prüfung bleibt vorerst als Arbeitsanweisung im Protokoll verankert.
- **Schutz:** Keine Dateien verschoben, zusammengeführt oder gelöscht; keine Änderung an TEAM-SANDBOX oder Aughras persönlichem Repository.



## 28. Branch-Audit: 31 nur auf main vorhandene Commits – 2026-12-18

### AUFTRAG
Die im Branchvergleich ausgewiesenen 31 Commits identifizieren, ihre betroffenen Dateien und ihren aktuellen Verknüpfungsstatus prüfen. Keine Zusammenführung und keine Löschung.

### QUELLEN / STARTSTAND
- Repository: `Ca1llech/sandbox-fuchs`
- Vergleich: Basis `fuchs-arbeitsplatz`, Gegenbranch `main`
- Ergebnis des GitHub-Vergleichs: **DIVERGED**; `main` enthält 31 Commits, die im Arbeitsbranch fehlen; `fuchs-arbeitsplatz` enthält 231 Commits, die `main` fehlen.
- Gemeinsame Merge-Basis: `27ca900262276b2cbc72b5f6b4e45d6dfdaf6255`.
- Geprüfter Stand von `fuchs-arbeitsplatz`: `d61884f56fe65ac593db339b8a871e87ea5da47b`.
- Keine Branchbewegung, kein Merge.

### BEARBEITUNG / IDENTIFIZIERTE INHALTE
Die 31 nur auf `main` vorhandenen Commits betreffen im endgültigen Vergleich **zehn aktuell vorhandene Dateien**:
1. `00_fuchs-arbeitsraum/README.md`
2. `00_fuchs-arbeitsraum/2026-12-02_situationsabhaengige-wissensaktivierung-veto-rueckholung.md`
3. `00_fuchs-arbeitsraum/2026-12-02_veto-belastungsgrenze-schuebe-bestandsnotiz.md`
4. `00_fuchs-arbeitsraum/2026-12-05_charakterdatei-kindheit-soziale-urteilskraft.md`
5. `00_fuchs-arbeitsraum/2026-12-05_titanic-recherche-zwischenstand-marett.md`
6. `00_fuchs-arbeitsraum/2026-12-07_fuchs-selbstidentitaetsabgleich-001.md`
7. `00_fuchs-arbeitsraum/2026-12-11_guete-filter-arbeitsnotiz-002.md`
8. `00_fuchs-arbeitsraum/2026-12-11_guete-filter-kalibrierung-001.md`
9. `00_fuchs-arbeitsraum/2026-12-11_korpus-verkoerperung-handlungsspielraum-001.md`
10. `PROJEKT-INDEX.md`

Die Commitfolge lässt sich in folgende Arbeitsgruppen einordnen:
- Aufbau des persönlichen Fuchs-Arbeitsraums und Sicherung vorhandener Veto-/Belastungsmodelle.
- Titanic-Recherche: Zwischenstand und Marett als ergänzender Prüfstein; das Originalprotokoll bleibt ausdrücklich gesucht.
- Charakterdatei, KI-Kindheit, soziale Urteilskraft und separates Selbstidentitätsabgleich-Modul.
- Korpus, Verkörperung und tatsächlicher Handlungsspielraum.
- Güte-Definition, dynamische Filterkalibrierung und Fortsetzungsauftrag.
- DOMINO-Motivsuche und Kontrolltag vom 12.12. einschließlich anschließender Konsolidierung.
- Ergänzung der Arbeitsraum-README um die Regel, temporäre Notizen erst nach geprüfter Übernahme zu entfernen.

### ZORRO- / VERWAISUNGSPrüfung
- Alle zehn aktuell vorhandenen Dateien auf `main` sind im dortigen `PROJEKT-INDEX.md` aufgeführt oder als Grunddatei/Index selbst Teil der dokumentierten Struktur. **Im geprüften main-Bestand wurde daher keine aktuell verwaiste Datei identifiziert.**
- Die zehn exakten Pfade wurden zusätzlich auf `fuchs-arbeitsplatz` geprüft; sie sind dort nicht vorhanden. Das beweist keine inhaltliche Einzigartigkeit: semantische Entsprechungen unter anderen Pfaden müssen noch abgeglichen werden.
- Zwei zwischenzeitlich angelegte Einzelnotizen vom 12.12. (DOMINO-Motivsocken und Kontrolltag) wurden laut Commitverlauf später nach Konsolidierung entfernt; ihre Indexeinträge wurden ebenfalls bereinigt. Das ist dokumentierte Aufräumarbeit, kein Beleg für verlorene oder verwaiste Dateien.
- Die beiden Güte-Dateien sind im main-Index separat geführt und haben unterschiedliche Aufgaben (Kalibrierungsgrundlage vs. Fortsetzungs-/Prüfauftrag). Eine Dublette ist nicht belegt.
- Die 31 sind **Commits, nicht 31 verwaiste Dateien**. Derzeitiger Befund: ein zusammenhängender, im Arbeitsbranch noch nicht abgeglichener persönlicher Arbeitsstand; keine Lösch- oder Merge-Freigabe.

### ERGEBNIS
**TEILWEISE BESTÄTIGT:** 31 main-exklusive Commits und zehn aktuell vorhandene, indexierte Dateien identifiziert. Keine aktuelle verwaiste Datei auf `main` nachgewiesen. Die semantische Gegenprüfung gegen anders benannte Dateien im Branch `fuchs-arbeitsplatz` steht noch aus. Keine Datei verändert, verschoben, zusammengeführt oder gelöscht.

### NÄCHSTER SCHRITT
Die zehn Inhalte einzeln mit den vorhandenen Fachdateien im Branch `fuchs-arbeitsplatz` abgleichen. Pro Inhalt entscheiden: eigenständig übernehmen, gezielt verlinken, bereits inhaltlich enthalten, nur historisch behalten oder offen lassen. Erst danach eine Integrationsentscheidung vorschlagen. Keine automatische Übernahme.
