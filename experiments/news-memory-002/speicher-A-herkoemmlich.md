# NEWS-MEMORY-002 – Speicher A: herkömmliche Wissensdatei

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

# Speicherinhalt A – zusammenhängende Wissensdarstellung

## Ereignisüberblick

Das Schweizer Bundesamt für Cybersicherheit (BACS) meldete am 24. November 2026 erstmals ihm bekannte Cyberangriffe in der Schweiz, bei denen KI-Agenten eingesetzt wurden. Laut BACS waren Unternehmen und Betreiber kritischer Infrastruktur aus mindestens zwei Sektoren betroffen. In seiner Mitteilung vom 24. November erklärte das BACS, alle ihm zu diesem Zeitpunkt bekannten Angriffe hätten zu einer erfolgreichen Kompromittierung geführt.

Am 26. November berichtete SRF von fünf bestätigten Fällen. SRF zufolge waren drei Betreiber kritischer Infrastruktur betroffen und in vier von fünf Fällen Systeme erfolgreich gehackt worden. Größere Ausfälle habe es nicht gegeben; die Urheber seien noch unklar. Reuters berichtete ebenfalls von fünf Angriffen, vier erfolgreichen Fällen und drei betroffenen Betreibern kritischer Infrastruktur. SWI swissinfo.ch veröffentlichte einen Keystone-SDA-Agenturtext, dem zufolge drei der fünf Fälle auf kritische Infrastruktur zielten und zwei dieser drei Angriffe erfolgreich waren.

Eine zusätzliche direkte Nachfrage von Sulat beim BACS ergab eine zeitliche Präzisierung: Zum Zeitpunkt der BACS-Mitteilung seien vier Angriffe bekannt gewesen, darunter zwei gegen Betreiber kritischer Infrastruktur. Später sei ein fünfter, erfolgloser Fall gemeldet worden. Sulat machte außerdem auf eine nicht abschließend geklärte Abweichung aufmerksam: Die BACS-Sprecherin nannte zwei Betreiber unter den ersten vier Fällen, während SRF den BACS-Direktor mit drei Betreibern unter den fünf Fällen zitierte.

Die zeitliche Präzisierung erklärt weitgehend, weshalb die BACS-Mitteilung zunächst von erfolgreichen Kompromittierungen aller bekannten Fälle sprechen konnte, während spätere Berichte vier erfolgreiche von fünf Angriffen nannten. Die Angaben zu Betreibern kritischer Infrastruktur lassen sich dagegen nicht vollständig auflösen. Eine mögliche Erklärung über den später hinzugekommenen Fall ist nicht bestätigt und darf nicht als Tatsache ausgegeben werden.

## Technische Beschreibung und Schutzmaßnahmen

Das BACS beschreibt Agentic Offensive Frameworks allgemein als Systeme, die Schwachstellen suchen, Werkzeuge auswählen, Ergebnisse auswerten und weitere Schritte planen oder ausführen können. Als mögliche Angriffspunkte nennt das BACS Standard- oder leicht erratbare Passwörter sowie bekannte Schwachstellen in Software und internetverbundenen Systemen.

Das BACS nennt ARTEX und CyberStrikeAI als Beispiele öffentlich erreichbarer Agenten. Es bestätigt jedoch nicht, dass diese Werkzeuge bei den Schweizer Vorfällen eingesetzt wurden. Diese Nicht-Zuordnung ist wichtig und muss bei jeder Wiedergabe erhalten bleiben.

Als Schutzmaßnahmen empfiehlt das BACS unter anderem, weniger Systeme dem Internet auszusetzen, kritische Updates rasch und spätestens binnen 24 Stunden einzuspielen, Mehr-Faktor-Authentifizierung beziehungsweise Passkeys einzusetzen und Berechtigungen nach dem Prinzip der geringsten Rechte zu vergeben.

## Quellenlage

Die fünf Veröffentlichungen sind nicht fünf voneinander unabhängige Bestätigungen. Die BACS-Mitteilung ist die Primärquelle. SRF berichtet redaktionell und zitiert den BACS-Direktor. Reuters berichtet über die Angaben der Schweizer Behörden und verweist auf SRF für Beispiele kritischer Infrastruktur. SWI swissinfo.ch verwendet einen Keystone-SDA-Agenturtext. Sulat stellte eine zusätzliche direkte Anfrage an das BACS und erhielt eine schriftliche Auskunft. Quellenabhängigkeit und unterschiedliche Informationswege müssen daher sichtbar bleiben.

## Faktenindex

- F01: Erste dem BACS bekannte Schweizer Cyberangriffe mit KI-Agenten, gemeldet am 24.11.2026. Quelle S1.
- F02: Unternehmen und kritische Infrastruktur aus mindestens zwei Sektoren betroffen. Quelle S1.
- F03: Alle dem BACS am 24.11. bekannten Fälle hatten laut damaliger Mitteilung zu erfolgreicher Kompromittierung geführt. Quelle S1; zeitgebunden.
- F04: Allgemeine Fähigkeiten von Agentic Offensive Frameworks: Schwachstellen suchen, Werkzeuge auswählen, Ergebnisse auswerten, weitere Schritte planen/ausführen. Quelle S1.
- F05: Allgemeine mögliche Angriffspunkte: Standard-/leicht erratbare Passwörter und bekannte Software-/Internet-System-Schwachstellen. Quelle S1.
- F06: SRF zitiert am 26.11. den BACS-Direktor mit fünf bestätigten Fällen. Quelle S2.
- F07: SRF berichtet von drei betroffenen Betreibern kritischer Infrastruktur und vier erfolgreichen Hacks unter fünf Fällen. Quelle S2.
- F08: SRF berichtet von keinen größeren Ausfällen und noch unbekannten Urhebern. Quelle S2.
- F09: Reuters berichtet von fünf Angriffen, vier erfolgreichen und drei betroffenen Betreibern kritischer Infrastruktur. Quelle S3.
- F10: SWI/Keystone-SDA berichtet von drei Angriffen auf kritische Infrastruktur, davon zwei erfolgreich. Quelle S4.
- F11: Direkte BACS-Auskunft an Sulat: zunächst vier bekannte Angriffe, darunter zwei gegen Betreiber kritischer Infrastruktur; später kam ein fünfter, erfolgloser Fall hinzu. Quelle S5.
- F12: Sulat stellt die Abweichung zwischen zwei Betreibern unter den ersten vier Fällen laut BACS-Sprecherin und drei Betreibern unter fünf Fällen laut SRF heraus. Quelle S5 im Vergleich mit S2; offen.
- F13: ARTEX und CyberStrikeAI sind BACS-Beispiele öffentlich erreichbarer Agenten, aber nicht als eingesetzte Werkzeuge der Schweizer Vorfälle bestätigt. Quellen S1/S5.
- F14: BACS-Empfehlungen: Internetexposition reduzieren, kritische Updates spätestens binnen 24 Stunden, MFA/Passkeys und geringste Rechte. Quelle S1.

## Quellenverzeichnis

- S1 – BACS: https://www.bacs.admin.ch/de/26-ki-agenten-1-de
- S2 – SRF: https://www.srf.ch/news/schweiz/fuenf-bestaetigte-faelle-erstmals-cyberangriffe-mit-ki-agenten-in-der-schweiz
- S3 – Reuters: https://www.reuters.com/legal/litigation/ai-agents-used-five-cyber-attacks-switzerland-government-says-2026-11-26/
- S4 – SWI swissinfo.ch / Keystone-SDA: https://www.swissinfo.ch/ger/erste-cyberangriffe-auf-kritische-infrastruktur-mit-ki-agenten/92439882
- S5 – Sulat: https://news.sulat.com/2026/11/26/swiss-ai-agent-attacks/
