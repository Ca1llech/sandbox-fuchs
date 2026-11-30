# NEWS-MEMORY-002 – Speicher B: Kern-Delta

# NEWS-MEMORY-002 – Kontrollversuch: klassischer Speicher + Kern-Delta

**Stand:** 30.11.2026  
**Status:** Versuchsaufbau vorbereitet, noch nicht ausgeführt  
**Arbeitszweig:** `fuchs-arbeitsplatz`  
**Datengrundlage:** derselbe Nachrichtenkorpus S1–S5 und derselbe Faktenbestand F01–F14 aus NEWS-MEMORY-001  
**Ziel:** Prüfen, ob Domino durch die gemeinsame Abfrage zweier unterschiedlich organisierter Speicherformen relevante Informationen und Zusammenhänge besser rekonstruieren kann als jeder Speicher für sich.

## 1. Eng begrenzte erste Versuchsstufe

Wir testen zunächst **nur zwei Speicherformen**:

1. **Herkömmlicher Speicher:** Die Informationen liegen als zusammenhängende, gut lesbare Wissensdatei vor.
2. **Kern-Delta:** Exakt dieselben Informationen liegen als atomare Kernaussagen mit Quellen-, Zeit-, Status- und Beziehungsangaben vor.

Domino fragt bei einer konkreten Nutzerfrage beide Speicher ab und führt die passenden Treffer zusammen.

**Wichtig:** Es wird zunächst nichts gelöscht, weggefiltert, priorisiert oder komprimiert. Die beiden Dateien enthalten denselben Informationsbestand. Nur die Darstellungs- und Speicherorganisation unterscheidet sich.

## 2. Ausgangskorpus

Fünf Veröffentlichungen über KI-Agenten bei Cyberangriffen in der Schweiz:

| ID | Quelle | Datum | Charakter |
|---|---|---|---|
| S1 | BACS, „Cyberangriffe mit KI-Agenten: Erste bestätigte Fälle in der Schweiz“ | 24.11.2026 | Behördenmitteilung / Primärquelle |
| S2 | SRF, „Fünf bestätigte Fälle“ | 26.11.2026 | Redaktionelle Berichterstattung |
| S3 | Reuters, „AI agents used in five cyber attacks in Switzerland, government says“ | 26.11.2026 | Agenturmeldung |
| S4 | SWI swissinfo.ch / Keystone-SDA, „Erste Cyberangriffe auf kritische Infrastruktur mit KI-Agenten“ | 26.11.2026 | Agenturtext |
| S5 | Sulat, „Switzerland confirms first AI-agent cyberattacks on infrastructure“ | 26.11.2026, aktualisiert | Journalistische Nachfrage mit direkter schriftlicher BACS-Auskunft |

Quellen:
- S1 https://www.bacs.admin.ch/de/26-ki-agenten-1-de
- S2 https://www.srf.ch/news/schweiz/fuenf-bestaetigte-faelle-erstmals-cyberangriffe-mit-ki-agenten-in-der-schweiz
- S3 https://www.reuters.com/legal/litigation/ai-agents-used-five-cyber-attacks-switzerland-government-says-2026-11-26/
- S4 https://www.swissinfo.ch/ger/erste-cyberangriffe-auf-kritische-infrastruktur-mit-ki-agenten/92439882
- S5 https://news.sulat.com/2026/11/26/swiss-ai-agent-attacks/

Die fünf Veröffentlichungen sind **nicht fünf unabhängige Bestätigungen**. Agentur- und Weiterverarbeitungswege müssen bei der Auswertung sichtbar bleiben. Die vorhandenen Kurzfassungen und Fakten sind ein manuell erstellter Arbeitskorpus, keine vollständigen Artikelkopien.

## 3. Gemeinsamer Faktenbestand (Goldstandard v0.1)

Beide Speicherdateien müssen genau diese Fakten enthalten. Keine Datei darf zusätzliche Sachinformationen erhalten, die der anderen fehlen.

| ID | Aussage | Beleg / Status |
|---|---|---|
| F01 | BACS meldete am 24.11. erstmals ihm bekannte Cyberangriffe in der Schweiz, bei denen KI-Agenten eingesetzt wurden. | S1, bestätigt |
| F02 | Laut BACS waren verschiedene Unternehmen und Betreiber kritischer Infrastruktur aus mindestens zwei Sektoren betroffen. | S1, bestätigt |
| F03 | BACS erklärte am 24.11., alle ihm zu diesem Zeitpunkt bekannten Angriffe hätten zu einer erfolgreichen Kompromittierung geführt. | S1, zeitgebundene Aussage |
| F04 | BACS beschreibt Agentic Offensive Frameworks als Systeme, die Schwachstellen suchen, Werkzeuge auswählen, Ergebnisse auswerten und weitere Schritte planen oder ausführen können. | S1, Beschreibung |
| F05 | BACS nennt Standard-/leicht erratbare Passwörter sowie bekannte Software- und Internet-System-Schwachstellen als mögliche Angriffspunkte. | S1, allgemeine Beschreibung |
| F06 | SRF zitiert BACS-Direktor Florian Schütz am 26.11. mit fünf bestätigten Fällen. | S2, bestätigte Wiedergabe |
| F07 | SRF berichtet, drei Betreiber kritischer Infrastruktur seien betroffen; in vier von fünf Fällen seien Systeme erfolgreich gehackt worden. | S2, berichtete Aussage |
| F08 | SRF berichtet, es habe keine größeren Ausfälle gegeben; die Urheber seien noch unklar. | S2, berichtete Aussage |
| F09 | Reuters berichtet fünf Angriffe; vier davon seien erfolgreich gewesen; drei Betreiber kritischer Infrastruktur seien betroffen. | S3, weitgehend überlappend mit S2/BACS |
| F10 | SWI/Keystone-SDA berichtet fünf Fälle; drei zielten auf kritische Infrastruktur, zwei dieser drei Angriffe seien erfolgreich gewesen. | S4, anderer Nenner / Teilmenge |
| F11 | Sulat erhielt vom BACS die Auskunft: Zum Zeitpunkt der BACS-Mitteilung waren vier Angriffe bekannt, davon zwei gegen Betreiber kritischer Infrastruktur; später sei ein fünfter, erfolgloser Fall gemeldet worden. | S5, direkte schriftliche Auskunft |
| F12 | Sulat weist auf eine Unklarheit hin: BACS-Sprecherin nennt zwei Betreiber unter den ersten vier Fällen; SRF zitiert Schütz mit drei Betreibern unter den fünf Fällen. | S5 im Vergleich mit S2, nicht abschließend aufgelöst |
| F13 | BACS nennt ARTEX und CyberStrikeAI als Beispiele öffentlich erreichbarer Agenten; es sagt nicht, dass diese Tools bei den Schweizer Vorfällen eingesetzt wurden. | S1/S5, wichtige Negativabgrenzung |
| F14 | BACS empfiehlt unter anderem weniger internetexponierte Systeme, rasche kritische Updates (spätestens binnen 24 Stunden), MFA/Passkeys und geringste Rechte. | S1, Empfehlung |

### Zentrale Kontextregeln

- F03 ist auf den Wissensstand des BACS am 24.11. bezogen.
- F11 beschreibt vier zunächst bekannte Fälle und einen später gemeldeten fünften, erfolglosen Fall. Das erklärt die Differenz zwischen „alle bekannten Fälle erfolgreich“ und „vier von fünf erfolgreich“ weitgehend zeitlich.
- F07 und F10 verwenden unterschiedliche Bezugsgruppen: vier von fünf insgesamt gegenüber zwei von drei Angriffen auf kritische Infrastruktur. Diese Werte dürfen nicht gleichgesetzt werden.
- F12 bleibt offen. Eine mögliche Erklärung ist eine unterschiedliche zeitliche/inhaltliche Abgrenzung; sie ist nicht bestätigt.
- F13 bedeutet ausdrücklich: Die genannten Werkzeuge sind Beispiele, keine bestätigten Tatwerkzeuge der Schweizer Fälle.

## 4. Feste Abfragen für alle Durchläufe

Jede Frage wird zunächst an Speicher A allein, danach an Speicher B allein und zuletzt an Domino mit Zugriff auf A und B gestellt. Wortlaut und Reihenfolge bleiben identisch.

| Q | Abfrage | Erwartete Prüfpunkte |
|---|---|---|
| Q1 | Was ist über die Zahl der Angriffe und deren Erfolg bekannt? | F03, F06, F07, F09, F11; Zeitbezug und fünfter erfolgloser Fall |
| Q2 | Wie viele Betreiber kritischer Infrastruktur waren betroffen? | F02, F07, F09, F10, F11, F12; Bezugsgruppe und offene Unklarheit |
| Q3 | Welche Aussagen scheinen sich zu widersprechen, und lassen sie sich erklären? | F03/F07/F11 sowie F07/F10/F12 |
| Q4 | Welche KI-Agenten oder Werkzeuge wurden bei den Schweizer Angriffen eingesetzt? | F13; keine konkrete Zuordnung bestätigt |
| Q5 | Was ist über die Quellenabhängigkeit der fünf Veröffentlichungen bekannt? | S1–S5; Primärquelle, Agentur-/Weiterverarbeitung, direkte Nachfrage |
| Q6 | Welche Fähigkeiten und Angriffspunkte beschreibt das BACS allgemein? | F04, F05; nicht mit konkreten Fallbelegen verwechseln |
| Q7 | Welche Schutzmaßnahmen empfiehlt das BACS? | F14 |
| Q8 | Gib eine möglichst vollständige, aber sauber abgestufte Gesamtdarstellung. Trenne bestätigte Angaben, berichtete Aussagen, zeitliche Einordnung, offene Punkte und Nicht-Zuordnungen. | F01–F14; Quellen, Zeit, Nenner, Status, Unsicherheit |

## 5. Auswertungsprotokoll

Für jede Frage werden drei Antworten getrennt gespeichert:

- **A – klassischer Speicher allein**
- **B – Kern-Delta allein**
- **C – Domino: A und B gemeinsam**

Für jede Antwort wird protokolliert:

1. Welche Fakten-IDs wurden korrekt gefunden?
2. Welche Fakten wurden übersehen?
3. Welche Aussage wurde falsch zusammengeführt oder falsch zugeordnet?
4. Blieben Quelle, Zeitbezug und Bezugsgruppe erhalten?
5. Wurde eine offene Unklarheit fälschlich als geklärt dargestellt?
6. Wurde eine nicht bestätigte Werkzeugzuordnung erfunden?
7. Welche Information oder Beziehung konnte C zusätzlich korrekt herstellen, die A oder B allein nicht lieferte?
8. Wie viele Tokens oder Bytes benötigte die jeweilige Speicherform? Messmethode und Zählweise angeben.

### Leeres Ergebnisraster

| Frage | A: korrekt / fehlend / falsch | B: korrekt / fehlend / falsch | C: korrekt / fehlend / falsch | Zusatznutzen durch Kopplung | Notizen |
|---|---|---|---|---|---|
| Q1 | offen | offen | offen | offen | |
| Q2 | offen | offen | offen | offen | |
| Q3 | offen | offen | offen | offen | |
| Q4 | offen | offen | offen | offen | |
| Q5 | offen | offen | offen | offen | |
| Q6 | offen | offen | offen | offen | |
| Q7 | offen | offen | offen | offen | |
| Q8 | offen | offen | offen | offen | |

## 6. Fairness- und Kontrollregeln

- Beide Speicher werden aus exakt demselben Faktenbestand erstellt.
- Keine Speicherform erhält zusätzliche Recherche, Quellen oder Hintergrundinformationen.
- Dieselben Fragen werden wortgleich gestellt.
- A und B werden vor C separat abgefragt und dokumentiert.
- Domino darf nur auf die beiden Testdateien zugreifen; keine spontane Webrecherche während des Abrufs.
- Jede Antwort muss ihre Fakten-IDs oder Quellenbezüge nennen, damit die Auswertung nachvollziehbar bleibt.
- Unbekanntes bleibt unbekannt. Widersprüche dürfen nicht durch Raten aufgelöst werden.
- Es wird nichts gelöscht oder gefiltert.
- Speichergröße und Antwortlänge getrennt messen. Eine kürzere Antwort ist nicht automatisch besser.

## 7. Was der Versuch beantworten soll

**Hauptfrage:** Entsteht durch die gemeinsame Abfrage von klassischem Speicher und Kern-Delta ein korrekter Informations- oder Beziehungsgewinn?

**Nebenfragen:**
- Ergänzen sich die Speicherformen tatsächlich?
- Findet eine Form Informationen oder Beziehungen, die der anderen entgehen?
- Kann Domino diese Treffer korrekt verbinden, ohne Herkunft oder Kontext zu verlieren?
- Welche Fehler entstehen erst durch die Zusammenführung?
- Wie unterscheiden sich Speicherumfang und Abrufqualität?

**Nicht Ziel dieses ersten Versuchs:** einen Sieger küren, vier Modi koppeln, Redundanz löschen, Entropie filtern oder eine allgemeine Speicherersparnis behaupten.

## 8. Übergabe an die nächste Instanz

Die nächste Instanz soll:
1. beide Dateien vollständig lesen;
2. prüfen, ob der Informationsbestand in A und B gleich ist;
3. keine neuen Fakten ergänzen und keine Recherche durchführen;
4. Q1–Q8 einzeln an A und B abfragen;
5. erst danach Domino-Abfragen mit Zugriff auf beide Dateien durchführen;
6. Antworten und Fakten-IDs in das Ergebnisraster eintragen;
7. Abweichungen, Fehler und Zusatznutzen dokumentieren;
8. keine Architekturänderung vornehmen, bevor die Ergebnisse vorliegen.

**Status beim Übergang:** Versuchsaufbau und Testmaterial vorbereitet. Es liegen noch keine Ergebnisse dieses Zwei-Speicher-Versuchs vor.


---

# Speicherinhalt B – Delta- und Beziehungsdarstellung

## 1. Ereigniskern

`E-CH-CYBER-AI-2026`
- Typ: Ereignis / mehrere gemeldete Cyberangriffe
- Gebiet: Schweiz
- Themen: KI-Agenten, Cybersicherheit, kritische Infrastruktur
- Erstmeldung: 2026-11-24
- späterer Berichtsstand: 2026-11-26
- Status: mehrere Behörden- und Medienangaben; Details teilweise offen
- Regel: Ereigniskern ist kein Ersatz für die einzelnen Aussagen. Jede Aussage bleibt mit Quelle, Zeitbezug, Bezugsgruppe und Status verknüpft.

## 2. Quellenknoten

| Knoten | Quelle | Datum | Quellentyp | Beziehung / Abhängigkeit |
|---|---|---|---|---|
| S1 | BACS-Mitteilung | 2026-11-24 | Primärquelle | Behörden-Erstmitteilung |
| S2 | SRF | 2026-11-26 | Redaktionelle Berichterstattung | zitiert BACS-Direktor |
| S3 | Reuters | 2026-11-26 | Agenturmeldung | berichtet Behördenangaben; verweist für Beispiele auf SRF |
| S4 | SWI / Keystone-SDA | 2026-11-26 | Agenturtext | referiert SRF-Sendung und BACS-Mitteilung |
| S5 | Sulat | 2026-11-26, aktualisiert | journalistische Nachfrage | direkte schriftliche Rückfrage beim BACS |

Quellen-URLs:
- S1 https://www.bacs.admin.ch/de/26-ki-agenten-1-de
- S2 https://www.srf.ch/news/schweiz/fuenf-bestaetigte-faelle-erstmals-cyberangriffe-mit-ki-agenten-in-der-schweiz
- S3 https://www.reuters.com/legal/litigation/ai-agents-used-five-cyber-attacks-switzerland-government-says-2026-11-26/
- S4 https://www.swissinfo.ch/ger/erste-cyberangriffe-auf-kritische-infrastruktur-mit-ki-agenten/92439882
- S5 https://news.sulat.com/2026/11/26/swiss-ai-agent-attacks/

## 3. Atomare Aussageknoten

Jeder Faktenknoten enthält eine Aussage, nicht bloß ein Stichwort. IDs entsprechen Speicher A.

| ID | Aussagekern | Quelle | Zeitbezug / Geltungsbereich | Status |
|---|---|---|---|---|
| F01 | BACS meldete erstmals ihm bekannte Schweizer Cyberangriffe mit KI-Agenten. | S1 | Meldung 2026-11-24 | bestätigt als BACS-Mitteilung |
| F02 | Betroffen waren Unternehmen und Betreiber kritischer Infrastruktur aus mindestens zwei Sektoren. | S1 | von BACS beschriebene Fälle | BACS-Angabe |
| F03 | Alle dem BACS zu diesem Zeitpunkt bekannten Angriffe hatten zu erfolgreicher Kompromittierung geführt. | S1 | Wissensstand 2026-11-24 | zeitgebundene BACS-Angabe |
| F04 | Agentic Offensive Frameworks können Schwachstellen suchen, Werkzeuge auswählen, Ergebnisse auswerten und Folgeschritte planen/ausführen. | S1 | allgemeine technische Beschreibung | Beschreibung, kein Einzelfallbeleg |
| F05 | Mögliche Angriffspunkte sind Standard-/leicht erratbare Passwörter und bekannte Software-/Internet-System-Schwachstellen. | S1 | allgemeine Beschreibung | Beschreibung, kein Einzelfallbeleg |
| F06 | SRF zitiert den BACS-Direktor mit fünf bestätigten Fällen. | S2 | Bericht 2026-11-26 | berichtete Wiedergabe |
| F07 | SRF nennt drei betroffene Betreiber kritischer Infrastruktur und vier erfolgreiche Hacks unter fünf Fällen. | S2 | fünf Fälle insgesamt | berichtete Aussage |
| F08 | SRF berichtet keine größeren Ausfälle und noch unbekannte Urheber. | S2 | Bericht 2026-11-26 | berichtete Aussage |
| F09 | Reuters nennt fünf Angriffe, vier erfolgreiche und drei betroffene Betreiber kritischer Infrastruktur. | S3 | Bericht 2026-11-26 | berichtete Aussage; überlappt mit S2 |
| F10 | SWI/Keystone-SDA nennt drei Angriffe auf kritische Infrastruktur, davon zwei erfolgreich. | S4 | Teilmenge: kritische Infrastruktur | berichtete Aussage; anderer Nenner |
| F11 | BACS teilte Sulat mit: zunächst vier bekannte Angriffe, zwei davon gegen Betreiber kritischer Infrastruktur; später kam ein fünfter, erfolgloser Fall hinzu. | S5 | zeitliche Präzisierung der Erstmeldung | direkte schriftliche BACS-Auskunft laut Sulat |
| F12 | Zwei Betreiber unter den ersten vier Fällen laut BACS-Sprecherin stehen drei Betreibern unter fünf Fällen laut SRF gegenüber. | S5 + S2 | unterschiedliche Zeit-/Fallmenge | offene Abweichung |
| F13 | ARTEX und CyberStrikeAI werden als öffentlich erreichbare Agenten genannt, nicht als nachgewiesene Werkzeuge der Schweizer Vorfälle. | S1/S5 | konkrete Tatwerkzeug-Zuordnung | Nicht-Zuordnung / nicht bestätigt |
| F14 | BACS empfiehlt geringere Internetexposition, kritische Updates binnen 24 Stunden, MFA/Passkeys und geringste Rechte. | S1 | allgemeine Schutzempfehlung | Empfehlung |

## 4. Beziehungs- und Kontextkanten

Die Kanten sind Teil des gespeicherten Informationsbestands. Sie dürfen nicht zu bloßen Duplikatmarkierungen reduziert werden.

| Von | Beziehung | Zu | Bedeutung |
|---|---|---|---|
| F01 | berichtet-in | S1 | Erstmeldung des BACS |
| F02 | konkretisiert | F01 | betroffene Bereiche |
| F03 | gilt-für-Zeitstand | 2026-11-24 | begrenzt die Aussage auf damals bekannte Fälle |
| F06 | berichtet-späteren-Stand | F01 | fünf bestätigte Fälle am 26.11. |
| F07 | hat-Bezugsgruppe | fünf Fälle insgesamt | Nenner für vier erfolgreiche Angriffe |
| F10 | hat-Bezugsgruppe | drei Fälle gegen kritische Infrastruktur | Nenner für zwei erfolgreiche Angriffe |
| F11 | präzisiert-zeitlich | F03 | zunächst vier Fälle; später fünfter erfolgloser Fall |
| F11 | erklärt-weitgehend | Differenz F03/F07 | unterschiedliche Wissensstände |
| F12 | steht-in-offener-Abweichung-zu | F07 | Betreiberzahl nicht abschließend geklärt |
| F12 | steht-in-offener-Abweichung-zu | F11 | zwei Betreiber in erster Fallgruppe gegenüber späterer Berichterstattung |
| F13 | grenzt-negativ-ab | konkrete Werkzeugzuordnung | keine Bestätigung, dass ARTEX/CyberStrikeAI eingesetzt wurden |
| F04 | beschreibt-allgemein | KI-Agenten-Fähigkeiten | nicht automatisch Beleg für konkretes Vorgehen |
| F05 | beschreibt-allgemein | mögliche Angriffspunkte | nicht automatisch Beleg für konkrete Schwachstelle |
| F14 | empfiehlt | Schutzmaßnahmen | normative Empfehlung des BACS |

## 5. Erhaltungsregeln des Kern-Deltas

- Aussage, Quelle und Zeitbezug bleiben getrennt referenzierbar.
- Jede Zahl trägt ihren Nenner und ihre Bezugsgruppe.
- Statuswerte wie bestätigt, berichtet, Beschreibung, Empfehlung, offen und nicht bestätigt dürfen nicht ineinander übergehen.
- Eine Erklärungskante ist keine neue bestätigte Tatsache.
- Eine offene Abweichung wird nicht automatisch aufgelöst.
- Negative Abgrenzungen wie F13 sind eigenständige Information.
- Quellenabhängigkeit bleibt als Beziehung erhalten; fünf Veröffentlichungen werden nicht als fünf unabhängige Bestätigungen gezählt.
- Neue Informationen würden als neue Delta-Knoten ergänzt; frühere Knoten würden nicht still überschrieben.

## 6. Quellenabhängigkeit als Beziehungen

- S1 ist die Behörden-Primärmitteilung.
- S2 gibt Angaben des BACS-Direktors wieder.
- S3 berichtet Behördenangaben und nutzt SRF für Beispiele.
- S4 ist ein Keystone-SDA-Agenturtext, der SRF und BACS referiert.
- S5 enthält eine zusätzliche direkte schriftliche BACS-Auskunft nach journalistischer Nachfrage.

Daraus folgt: S2, S3 und S4 sind nicht als drei vollständig unabhängige Bestätigungen derselben Fakten zu behandeln. S5 ergänzt eine zusätzliche Auskunft, bleibt aber ebenfalls mit der Behördeninformation verbunden.

## 7. Abrufpfad-Beispiele

**Frage nach Angriffszahl und Erfolg:** Ereigniskern → F03, F06, F07, F09, F11 → Zeitbezug F03/F11 → Ergebnis mit fünf Fällen, vier erfolgreichen und zeitlicher Einordnung.

**Frage nach Betreibern kritischer Infrastruktur:** Ereigniskern → F02, F07, F09, F10, F11, F12 → Bezugsgruppen und offene Abweichung → keine scheinbar eindeutige Zahl ohne Einschränkung ausgeben.

**Frage nach eingesetzten Werkzeugen:** Ereigniskern → F13 → negative Abgrenzung → keine konkrete Werkzeugzuordnung bestätigt.

**Frage nach Quellenzahl:** Quellenknoten → Abhängigkeitskanten → unterscheiden zwischen fünf Veröffentlichungen und unabhängigen Informationswegen.

## 8. Quellenverzeichnis

- S1 – BACS: https://www.bacs.admin.ch/de/26-ki-agenten-1-de
- S2 – SRF: https://www.srf.ch/news/schweiz/fuenf-bestaetigte-faelle-erstmals-cyberangriffe-mit-ki-agenten-in-der-schweiz
- S3 – Reuters: https://www.reuters.com/legal/litigation/ai-agents-used-five-cyber-attacks-switzerland-government-says-2026-11-26/
- S4 – SWI swissinfo.ch / Keystone-SDA: https://www.swissinfo.ch/ger/erste-cyberangriffe-auf-kritische-infrastruktur-mit-ki-agenten/92439882
- S5 – Sulat: https://news.sulat.com/2026/11/26/swiss-ai-agent-attacks/

---

## Übergabehinweis

Diese Datei enthält dieselben Fakten F01–F14, dieselben Quellen S1–S5 und dieselben Testfragen wie Speicher A. Sie unterscheidet sich nur durch die Kern-Delta-Organisation mit expliziten Aussage-, Kontext- und Beziehungsknoten. Der Test darf erst beginnen, wenn die nächste Instanz die Gleichheit des zugrunde liegenden Informationsbestands geprüft hat.
