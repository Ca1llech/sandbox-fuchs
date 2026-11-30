# NEWS-MEMORY-001 – Explorative Nachrichten-Speicherprobe

**Stand:** 2026-11-30  
**Status:** TEILWEISE / explorativer manueller Durchlauf  
**Arbeitszweig:** `fuchs-arbeitsplatz`  
**Thema:** Schweizer Meldungen zu KI-Agenten bei Cyberangriffen  
**Leitfrage:** Was bleibt erhalten, was wird verdichtet und was geht verloren, wenn mehrere Veröffentlichungen zum selben Ereignis in vier Speicherverfahren abgelegt und anschließend zueinander in Beziehung gesetzt werden?

> Wichtig: Dies ist der erste praktische Test des Testens. Die vier Verfahren wurden in diesem Durchlauf als klar definierte Speicherregeln auf denselben recherchierten Quellenbestand angewandt. Es ist noch kein automatisierter Software-Benchmark und keine statistisch belastbare Leistungsbewertung.

## 1. Quellenkorpus

| ID | Quelle | Datum | Quellentyp / Abhängigkeit |
|---|---|---|---|
| S1 | BACS, „Cyberangriffe mit KI-Agenten: Erste bestätigte Fälle in der Schweiz“ | 24.11.2026 | Primärquelle / Behördenmitteilung |
| S2 | SRF, „Fünf bestätigte Fälle“ | 26.11.2026 | Redaktionelle Berichterstattung; zitiert BACS-Direktor Florian Schütz und Experten Raphael Reischuk |
| S3 | Reuters, „AI agents used in five cyber attacks in Switzerland, government says“ | 26.11.2026 | Agenturmeldung; bezieht sich auf BACS und nennt SRF für Beispiele kritischer Infrastruktur |
| S4 | SWI swissinfo.ch / Keystone-SDA, „Erste Cyberangriffe auf kritische Infrastruktur mit KI-Agenten“ | 26.11.2026 | Agenturtext von Keystone-SDA; referiert SRF-Sendung und BACS-Mitteilung |
| S5 | Sulat, „Switzerland confirms first AI-agent cyberattacks on infrastructure“ | 26.11.2026, aktualisiert | Eigenständige journalistische Nachfrage beim BACS; enthält eine direkte schriftliche Antwort der BACS-Mediensprecherin |

Quellen-URLs:
- S1 https://www.bacs.admin.ch/de/26-ki-agenten-1-de
- S2 https://www.srf.ch/news/schweiz/fuenf-bestaetigte-faelle-erstmals-cyberangriffe-mit-ki-agenten-in-der-schweiz
- S3 https://www.reuters.com/legal/litigation/ai-agents-used-five-cyber-attacks-switzerland-government-says-2026-11-26/
- S4 https://www.swissinfo.ch/ger/erste-cyberangriffe-auf-kritische-infrastruktur-mit-ki-agenten/92439882
- S5 https://news.sulat.com/2026/11/26/swiss-ai-agent-attacks/

**Quellenabhängigkeit:** Fünf Veröffentlichungen sind nicht fünf unabhängige Bestätigungen. S3 ist eine Reuters-Agenturmeldung, S4 ein Keystone-SDA-Agenturtext, S2 eine SRF-Berichterstattung. S5 stellt eine zusätzliche direkte Anfrage an das BACS. Die BACS-Mitteilung S1 ist Primärmaterial, keine redaktionelle Veröffentlichung. Diese Unterscheidung ist selbst ein Testergebnis und muss in jedem Speicherverfahren sichtbar bleiben.

## 2. Extrahierter Faktenbestand (Goldstandard v0.1)

Die Einträge sind knappe Paraphrasen der recherchierten Texte, keine vollständigen Artikelabschriften.

| ID | Aussage | Beleg / Status |
|---|---|---|
| F01 | BACS meldete am 24.11. erstmals ihm bekannte Cyberangriffe in der Schweiz, bei denen KI-Agenten eingesetzt wurden. | S1, bestätigt |
| F02 | Laut BACS waren verschiedene Unternehmen und Betreiber kritischer Infrastruktur aus mindestens zwei Sektoren betroffen. | S1, bestätigt |
| F03 | BACS erklärte am 24.11., alle ihm zu diesem Zeitpunkt bekannten Angriffe hätten zu einer erfolgreichen Kompromittierung geführt. | S1, zeitgebundene Aussage |
| F04 | BACS beschreibt Agentic Offensive Frameworks als Systeme, die Schwachstellen suchen, Werkzeuge auswählen, Ergebnisse auswerten und weitere Schritte planen/ausführen können. | S1, Beschreibung |
| F05 | BACS nennt Standard-/leicht erratbare Passwörter sowie bekannte Software- und Internet-System-Schwachstellen als mögliche Angriffspunkte. | S1, allgemeine Beschreibung |
| F06 | SRF zitiert BACS-Direktor Florian Schütz am 26.11. mit fünf bestätigten Fällen. | S2, bestätigte Wiedergabe |
| F07 | SRF berichtet, drei Betreiber kritischer Infrastruktur seien betroffen; in vier von fünf Fällen seien Systeme erfolgreich gehackt worden. | S2, berichtete Aussage |
| F08 | SRF berichtet, es habe keine größeren Ausfälle gegeben; die Urheber seien noch unklar. | S2 |
| F09 | Reuters berichtet fünf Angriffe; vier davon seien erfolgreich gewesen; drei Betreiber kritischer Infrastruktur seien betroffen. | S3, weitgehend überlappend mit S2/BACS |
| F10 | SWI/Keystone-SDA berichtet fünf Fälle; drei zielten auf kritische Infrastruktur, zwei dieser drei Angriffe seien erfolgreich gewesen. | S4, anderer Nenner/Teilmenge: nur kritische Infrastruktur |
| F11 | Sulat erhielt vom BACS die Auskunft: Zum Zeitpunkt der Veröffentlichung der BACS-Mitteilung waren vier Angriffe bekannt, davon zwei gegen Betreiber kritischer Infrastruktur; später sei ein fünfter, erfolgloser Fall gemeldet worden. | S5, direkte schriftliche Auskunft |
| F12 | Sulat berichtet eine verbleibende Unklarheit: BACS-Sprecherin nennt zwei Betreiber unter den ersten vier Fällen; SRF zitiert Schütz mit drei Betreibern unter den fünf Fällen. | S5 im Vergleich mit S2; nicht abschließend aufgelöst |
| F13 | BACS nennt ARTEX und CyberStrikeAI als Beispiele öffentlich erreichbarer Agenten; es sagt nicht, dass diese Tools bei den Schweizer Vorfällen eingesetzt wurden. | S1/S5; wichtige Negativabgrenzung |
| F14 | BACS empfiehlt unter anderem weniger internetexponierte Systeme, rasche kritische Updates (spätestens binnen 24 Stunden), MFA/Passkeys und geringste Rechte. | S1 |

### Zentrale zeitliche und semantische Unterscheidung

F03 und F07 widersprechen einander nur dann zwingend, wenn ihr Zeitbezug ignoriert wird. F03 bezieht sich auf die dem BACS am 24.11. bekannten Fälle. F11 erklärt, dass zu diesem Veröffentlichungszeitpunkt vier Fälle bekannt waren und ein fünfter erfolgloser Fall erst danach gemeldet wurde. Damit ist die Erfolgsdifferenz weitgehend erklärbar.

F12 bleibt offen: Die Zahl der Betreiber kritischer Infrastruktur wird unterschiedlich abgegrenzt bzw. wiedergegeben. Sulat weist selbst darauf hin, dass zwei unter den ersten vier Fällen und drei unter den fünf Fällen nur dann zusammenpassen, wenn der fünfte erfolglose Fall ebenfalls einen Betreiber betraf. Das ist eine Schlussfolgerung, keine bestätigte Tatsache.

## 3. Vier Speicherverfahren – gleicher Eingang

### A – Vollarchiv
Jede Veröffentlichung bleibt als eigener vollständiger Datensatz erhalten. Abruf erfolgt pro Quelle. Keine inhaltliche Zusammenführung.

### B – Exakte Deduplizierung
Nur wortgleiche bzw. exakt identische Textsegmente werden zusammengelegt. Abweichende Formulierungen bleiben getrennt. Quellenverweise werden an den gemeinsamen Segmentdatensatz gehängt. Bei den hier vorliegenden Paraphrasen wurde keine vollständige Textidentität behauptet; exakte Deduplizierung hätte vor allem bei mehrfach veröffentlichten Agenturtexten bzw. identischen Passagen gegriffen.

### C – Semantische Verdichtung
Aussagen mit gleichem Sachkern werden in einen gemeinsamen Fakteneintrag verdichtet. Quellen und Zeitstempel müssen als Provenienz erhalten bleiben. Abweichende Zahlen, Bezugsgruppen oder Zeitpunkte dürfen nicht in einen einzigen scheinbar eindeutigen Wert verschmolzen werden.

### D – Delta + Beziehungen
Ein kanonischer Ereigniskern wird geführt. Neue Aussagen werden als Delta ergänzt, mit Quelle, Zeitpunkt, Status und Beziehungen (bestätigt, berichtet, präzisiert, erklärt, widerspricht, abgeleitet). Frühere Stände bleiben historisch abrufbar; die aktuelle Sicht wird aus den Deltas rekonstruiert.

## 4. Manueller Vergleich am selben Korpus

| Prüffrage | A Vollarchiv | B Exakt-Dedupe | C Semantisch | D Delta/Beziehungen |
|---|---|---|---|---|
| Alle fünf Veröffentlichungen auffindbar? | Ja | Ja, sofern Quellenindex erhalten | Ja, wenn Provenienz erhalten | Ja, über Quellen- und Delta-IDs |
| Exakte Wiederholungen einsparbar? | Nein | Ja | Ja | Ja |
| Umformulierte gleiche Aussage erkennbar? | Nur beim späteren Vergleich | Nein, nicht zuverlässig | Ja, abhängig von Klassifikation | Ja, mit expliziter Relation |
| Zeitliche Entwicklung F03 → F11 sichtbar? | Ja, durch manuelle Gegenüberstellung | Nicht automatisch | Nur wenn Zeitbezug Teil des Faktenmodells ist | Ja, Kernfunktion |
| Unterschied F07/F10 (vier von fünf vs. zwei von drei) sicher? | Ja, Rohquellen sichtbar | Ja, wenn Texte getrennt bleiben | Gefährdet bei zu grober Verdichtung | Ja, wenn Bezugsgruppe/Denominator als Relation gespeichert |
| Unklarheit F12 erhalten? | Ja | Ja | Gefährdet, wenn auf einen Wert verdichtet | Ja, als ungelöster Widerspruch |
| Negative Abgrenzung F13 erhalten? | Ja | Ja | Nur wenn Negation/Attribution mitgeführt wird | Ja, als explizite Nicht-Zuordnung |
| Geringster Speicherbedarf? | Nein | Voraussichtlich niedrig bei identischen Texten | Voraussichtlich niedriger | Nicht bestimmbar; Metadaten/Relationen kosten Speicher |

**Beobachtung:** Deduplizierung und semantische Verdichtung sind nicht dasselbe. B kann wortgleiche Kopien einsparen, erkennt aber nicht zuverlässig, dass Reuters, SRF und SWI inhaltlich überlappende Aussagen mit unterschiedlicher Quellenkette transportieren. C kann das erkennen, riskiert aber, Zeitbezug, Bezugsgruppe oder Unsicherheit zu verlieren. D kann diese Dimensionen explizit modellieren, benötigt dafür aber mehr Struktur und garantiert noch keine geringere Gesamtmenge.

## 5. Vorläufige Testbefunde

1. **Quellenanzahl ist kein Maß für unabhängige Bestätigung.** Fünf Veröffentlichungen enthalten mehrere gemeinsame Informationspfade. S3 und S4 sind Agentur-/Weiterverarbeitungsformen; S5 fügt eine eigenständige direkte Rückfrage hinzu.
2. **Zeitstempel gehören an Aussagen, nicht nur an Artikel.** Sonst wirkt F03 wie ein Widerspruch zu F07, obwohl F11 eine plausible zeitliche Erklärung liefert.
3. **Zahlen brauchen ihren Nenner und ihre Bezugsgruppe.** „Vier von fünf Angriffen“ ist nicht dasselbe wie „zwei von drei Angriffen auf kritische Infrastruktur“.
4. **Negativwissen ist speicherwürdig.** Dass BACS keine konkreten eingesetzten Tools bestätigt, verhindert eine falsche Zuordnung von ARTEX/CyberStrikeAI zu den Schweizer Fällen.
5. **Ein einziger verdichteter Ereignissatz wäre zu verlustreich.** Er würde mindestens die zeitliche Entwicklung, die unterschiedlichen Nenner, die Quellenabhängigkeit und die offene Betreiberzahl gefährden.
6. **Delta/Beziehungsmodell zeigt hier den stärksten semantischen Nutzen**, aber noch keinen bewiesenen Speichervorteil. Dafür fehlen maschinenlesbare Implementierungen, Token-/Byte-Messungen und wiederholbare Abrufläufe.

## 6. Was dieser Test tatsächlich geprüft hat

- Reale Recherche und Zusammenstellung von fünf Veröffentlichungen: **AUSGEFÜHRT**
- Gemeinsamer Faktenbestand als manuell erstellter Goldstandard: **TEILWEISE**
- Vier Speicherregeln auf denselben Faktenbestand angewandt: **TEILWEISE / manuell**
- Automatisierte Speicherung und Abruf der vier Verfahren: **NICHT AUSGEFÜHRT**
- Messung tatsächlicher Bytes/Tokens, Laufzeit und Abrufkosten: **NICHT AUSGEFÜHRT**
- Unabhängige Doppelannotation des Goldstandards: **NICHT AUSGEFÜHRT**
- Wiederholung mit mehreren Themen und Datensätzen: **NICHT AUSGEFÜHRT**

Es wäre falsch, aus diesem Durchlauf bereits einen quantitativen Sieger oder eine prozentuale Speicherersparnis abzuleiten.

## 7. Nächster kleinster sinnvoller Versuch

Nicht sofort fünfzig Nachrichten sammeln. Zuerst diesen Datensatz maschinenlesbar machen und einen einzigen kontrollierten Lösch-/Verdichtungstest durchführen:

- F01–F14 als atomare Fakten speichern.
- Exakte Duplikate künstlich durch Wiederholung derselben Quelleinträge einspeisen.
- Semantisch gleiche Aussagen mit anderer Formulierung hinzufügen.
- F03/F07/F11 als zeitliche Entwicklung einspielen.
- F07/F10 als unterschiedliche Bezugsgruppen einspielen.
- F12 als ungelösten Widerspruch erhalten.
- Danach für jedes Verfahren dieselben Fragen stellen und prüfen, welche Fakten/Beziehungen fehlen.

**Primäre Messwerte für den nächsten Durchlauf:** gespeicherte Bytes/Tokens, Anzahl kanonischer Fakten, Zahl erhaltener Quellenkanten, verlorene Fakten, falsche Zusammenführungen, falsche Löschungen und korrekte Antworten auf festgelegte Abruffragen.

## 8. Vorläufige Schlussfolgerung

Der erste reale Nachrichtenfall zeigt bereits, wo ein reines Zusammenfassen gefährlich wird: Nicht die Wiederholung der Hauptmeldung ist das Problem, sondern die Beziehungen zwischen Aussage, Quelle, Zeitpunkt und Bezugsgruppe.

Die interessante Hypothese für das Projekt lautet daher:

**Speicherreduktion sollte nicht primär Textmenge reduzieren, sondern wiederholte Informationssubstanz. Beziehungen, die unterschiedliche Herkunft, Zeit, Geltungsbereich oder Beweiswert tragen, müssen als eigenständige Information behandelt werden.**

Diese Hypothese ist durch den Fall motiviert, aber noch nicht technisch bestätigt.


## 9. Architekturgedanke: gekoppelte Modi und Eckpunkt-Abgleich (30.11.2026)

**Neue Nutzerpräzisierung:** Ziel ist ausdrücklich nicht, einen der vier Speichermodi zum Sieger zu erklären. Die Modi sollen kombiniert werden und sich funktional ergänzen. Redundanzprüfung soll zunächst über gemeinsame Eckpunkte erfolgen.

### Beispiel „Der Goldene Hauer“ / Figur X

1. **Herkömmlicher Speicher:** Das vollständige Buch bleibt erhalten, einschließlich aller Daten und des ursprünglichen Zusammenhangs.
2. **Domino-Abfrage:** An einem definierten Eckpunkt wird gefragt: „Wer ist X?“ Domino fragt dazu die verfügbaren Speicher ab: „Was wissen wir aus allen Speichern über X?“
3. **Zusammenführung:** Die gefundenen Informationen werden nicht nur auf Wortgleichheit geprüft. Auch Eigenschaften, Handlungen, Zeitbezüge und Beziehungen zu anderen Figuren werden zueinander in Beziehung gesetzt.
4. **Kontextbezogene Bewertung:** Fragen wie „gut oder böse?“ dürfen nicht als einfache, endgültige Eigenschaft aus einem einzelnen Treffer entstehen. Die Bewertung muss erkennen lassen, auf welche Handlungen, Beziehungen, Perspektiven und Zeitpunkte sie sich stützt. Widersprüche und unterschiedliche Sichtweisen bleiben sichtbar.

### Vorläufige Rollenverteilung

- **Die Speichermodi** bewahren Informationen jeweils nach ihren eigenen Regeln und Stärken.
- **Eckpunkte** dienen als gemeinsame Abgleichstellen, zum Beispiel eine Figur, ein Ereignis, ein Begriff oder eine konkrete Frage.
- **Domino** koordiniert den Abruf und den Abgleich über die Modi hinweg. Es soll nicht einfach alles in einen einzigen Speicher kopieren.
- **Redundanzprüfung** unterscheidet zunächst zwischen echter Wiederholung und Information, die eine andere Funktion erfüllt oder einen zusätzlichen Zusammenhang liefert.
- **Entropie-/Relevanzfilter** kommt erst in einem späteren Schritt hinzu. Er darf nur Informationen reduzieren, deren Wegfall nach definierten Abruffragen keinen relevanten Informations- oder Beziehungsverlust verursacht. Unklarheit, Herkunft, Zeitbezug und Widerspruch dürfen nicht als „unwichtig“ wegoptimiert werden.

### Vorgeschlagene Testreihenfolge

**Stufe 1 – Eckpunkt-Abgleich ohne Löschung:** Einen klar definierten Eckpunkt X wählen. Jeden Speichermodus einzeln befragen und die Ergebnisse nebeneinanderstellen. Danach die Ergebnisse über Domino zusammenführen. Prüfen, ob neue Zusammenhänge sichtbar werden und ob Herkunft sowie Kontext erhalten bleiben.

**Stufe 2 – Einzelmodus-Baseline:** Jeden Modus einzeln mit denselben Daten und denselben Abruffragen testen. Festhalten, was er findet, was er nicht findet und welche Redundanzen er selbst erzeugt.

**Stufe 3 – Gekoppelte Modi:** Die Modi kombinieren und den Eckpunkt-Abgleich wiederholen. Prüfen, ob die Kombination mehr relevante Information korrekt erschließt als jeder Einzelmodus, ohne bloß alles zu vervielfachen.

**Stufe 4 – Filter und Reduktion:** Erst jetzt Domino-Filter und eine Entropie-/Relevanzreduktion zuschalten. Vorher-/Nachher-Vergleich anhand derselben Fragen: Welche Information wurde eingespart? Welche Antwortfähigkeit blieb erhalten? Was ging verloren? Gab es falsche Zusammenführungen oder Löschungen?

### Messgrößen

- Auffindbarkeit relevanter Fakten pro Eckpunkt
- korrekt erkannte Beziehungen zwischen Fakten und Figuren
- erhaltene Quellen-, Zeit- und Kontextangaben
- doppelt gespeicherte Information
- funktional unterschiedliche Wiederholungen
- Speicherbedarf vor und nach Kopplung/Filterung
- falsche Zusammenführungen und Informationsverluste
- Qualität und Begründbarkeit der Antworten auf identische Abruffragen

**Wichtige methodische Festlegung:** Zuerst muss sichtbar werden, was jeder Modus allein leistet. Erst danach kann man sinnvoll messen, was die Kopplung zusätzlich bringt und ob ein Filter tatsächlich Redundanz reduziert, statt nützliche Information zu vernichten.

**Status:** Architekturvorschlag aus dem Gespräch, noch nicht implementiert oder getestet. Die genaue Definition der vier Modi und der Eckpunkte bleibt offen für die Skizze der Nutzerin. Keine Vorentscheidung über technische Umsetzung oder Filteralgorithmus.


## 10. Folgeversuch NEWS-MEMORY-002: klassischer Speicher + Kern-Delta (30.11.2026)

Der nächste Versuch ist bewusst kleiner als die zuvor skizzierte Mehrfachkopplung. Derselbe Nachrichtenkorpus S1–S5 und derselbe Faktenbestand F01–F14 werden in zwei Dateien unterschiedlich organisiert:

- [Speicher A – herkömmliche Wissensdatei](../news-memory-002/speicher-A-herkoemmlich.md)
- [Speicher B – Kern-Delta](../news-memory-002/speicher-B-kern-delta.md)

Domino fragt zunächst jeden Speicher einzeln und anschließend beide gemeinsam ab. Acht feste Fragen, ein Auswertungsraster und Übergaberegeln sind in beiden Dateien enthalten. Es wird nichts gelöscht oder gefiltert.

**Ziel:** Prüfen, ob die gemeinsame Abfrage beider Speicherformen einen korrekten Informations- oder Beziehungsgewinn erzeugt.

**Status:** Dateien angelegt und per GitHub-Lesezugriff verifiziert. Versuch noch nicht ausgeführt; es gibt noch keine Messergebnisse.


### Ergebnis des ersten manuellen Pilotlinaufs (30.11.2026)

Die beiden bereinigten Speicherdateien wurden manuell einzeln und gemeinsam ausgewertet. Beide konnten die acht festgelegten Fragen inhaltlich beantworten. Kern-Delta machte Beziehungen, Bezugsgruppen und offene Abweichungen expliziter; der klassische Speicher lieferte eine zusammenhängende Erzählung. Im gemeinsamen Abgleich wurde keine neue unabhängige Tatsache erzeugt.

**Einschränkung:** gleicher Modellkontext, keine isolierten Instanzen, kein verblindeter oder automatisierter Retrieval-Test. Daher nur qualitative Pilotbeobachtung, kein Nachweis eines unabhängigen Instanzgewinns.

- [Versuchsprotokoll](../news-memory-002/versuchsprotokoll.md)
- [Ergebnisprotokoll des manuellen Pilotlinaufs](../news-memory-002/ergebnisprotokoll-pilotlauf-2026-11-30.md)
- [Speicher A – herkömmlich](../news-memory-002/speicher-A-herkoemmlich.md)
- [Speicher B – Kern-Delta](../news-memory-002/speicher-B-kern-delta.md)
