# NEWS-MEMORY-002 – Speicher B: Kern-Delta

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
