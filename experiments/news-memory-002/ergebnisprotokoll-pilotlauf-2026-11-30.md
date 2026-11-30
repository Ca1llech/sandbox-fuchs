# NEWS-MEMORY-002 – Ergebnisprotokoll des ersten manuellen Abrufs

**Datum:** 30.11.2026  
**Status:** ERSTER MANUELLER PILOTLAUF / kein unabhängiger Benchmark  
**Datengrundlage:** Speicher A und Speicher B aus diesem Ordner  
**Fragen:** Q1–Q8 aus `versuchsprotokoll.md`

## 1. Methodische Einordnung

Beide bereinigten Speicherdateien wurden vollständig eingelesen und inhaltlich getrennt ausgewertet. Anschließend wurden ihre Darstellungen gemeinsam verglichen.

**Wichtige Einschränkung:** Das war ein manueller Durchlauf durch dieselbe Modellinstanz in einem gemeinsamen Gesprächskontext. Es waren keine voneinander isolierten Modellinstanzen und keine automatisierte Retrieval-Pipeline. Weil beide Dateien im selben Kontext sichtbar waren, ist dies kein verblindeter A/B-Test und kein Nachweis eines unabhängigen Instanzgewinns. Die Ergebnisse sind eine erste qualitative Prüfung des Materials und der Abruffragen.

## 2. Integritätsprüfung

- Speicher A enthält eine zusammenhängende Ereignisdarstellung, einen Faktenindex und Quellenverzeichnis.
- Speicher B enthält Ereigniskern, Quellenknoten, atomare Aussageknoten, explizite Beziehungskanten, Erhaltungsregeln und Abrufpfade.
- Das gemeinsame Testprotokoll wurde aus beiden Speicherdateien entfernt und in `versuchsprotokoll.md` ausgelagert.
- Beide Speicherdarstellungen decken dieselben Fakten F01–F14 und Quellen S1–S5 ab.
- Es wurde nichts gelöscht oder gefiltert.

**Formaler Hinweis:** Die Zeichenlänge beträgt nach Bereinigung 6.131 Zeichen für A und 8.672 Zeichen für B. B ist damit in dieser Markdown-Fassung 2.541 Zeichen bzw. rund 41,4 % länger. Das ist nur ein Zeichenvergleich der konkreten Dateien, keine Token-, Byte-, Laufzeit- oder Datenbankmessung. Der Mehrumfang entsteht vor allem durch explizite Beziehungskanten und Status-/Kontextfelder.

## 3. Ergebnisse der acht Abfragen

Legende: ✓ korrekt auffindbar; △ auffindbar, aber weniger explizit oder stärker aus Fließtext zu erschließen; – nicht gefunden; ✗ falsch dargestellt.

| Frage | Speicher A: klassisch | Speicher B: Kern-Delta | Gemeinsamer Abgleich / Domino |
|---|---|---|---|
| Q1 Angriffszahl und Erfolg | ✓ F03, F06, F07, F09, F11; zeitliche Erklärung im Fließtext | ✓ dieselben Fakten; Zeitkante F11 → F03 explizit | ✓ fünf gemeldete Fälle, vier erfolgreich; fünfter später gemeldet und erfolglos; F03 zeitlich begrenzt |
| Q2 Betreiber kritischer Infrastruktur | ✓ F02, F07, F09, F10, F11, F12; Unklarheit im Fließtext | ✓ dieselben Fakten; Bezugsgruppen und offene Abweichung explizit verknüpft | ✓ keine pauschale eindeutige Zahl; zwei unter den ersten vier laut BACS-Auskunft, drei unter fünf laut SRF, Abweichung offen |
| Q3 scheinbare Widersprüche | ✓ zeitliche Erklärung und offene Betreiberzahl beschrieben | ✓ Relationen für Präzisierung und offene Abweichung direkt abrufbar | ✓ F03/F07 weitgehend zeitlich erklärbar; F12 bleibt offen |
| Q4 eingesetzte Werkzeuge | ✓ F13; Nicht-Zuordnung ausdrücklich im Text | ✓ F13; negative Abgrenzung als eigener Knoten | ✓ keine konkrete Zuordnung von ARTEX oder CyberStrikeAI bestätigt |
| Q5 Quellenabhängigkeit | ✓ Quellenlage im Fließtext | ✓ Quellenknoten und Abhängigkeitsbeziehungen explizit | ✓ fünf Veröffentlichungen, aber keine fünf unabhängigen Bestätigungen |
| Q6 Fähigkeiten und Angriffspunkte | ✓ F04/F05 im technischen Abschnitt | ✓ F04/F05 als allgemeine Beschreibungen markiert | ✓ allgemeine Fähigkeiten und mögliche Angriffspunkte, nicht als Beleg für konkrete Tatmittel |
| Q7 Schutzmaßnahmen | ✓ F14 im Fließtext | ✓ F14 als Empfehlungsknoten | ✓ Internetexposition reduzieren, kritische Updates binnen 24 Stunden, MFA/Passkeys, geringste Rechte |
| Q8 Gesamtdarstellung | ✓ alle Fakten und Einschränkungen in lesbarer Gesamterzählung | ✓ alle Fakten, Status und Beziehungen strukturiert | ✓ vollständige Zusammenführung mit Trennung von Behördenangaben, Medienberichten, zeitlicher Einordnung, offenen Punkten und Nicht-Zuordnungen |

### Kurzbewertung

- In diesem Durchlauf konnten beide Darstellungen alle acht Abfragen inhaltlich beantworten.
- Es wurde bei keiner der acht Fragen ein Faktenverlust oder eine falsche Werkzeugzuordnung festgestellt.
- Speicher A ist für eine zusammenhängende, gut lesbare Gesamterzählung geeignet.
- Speicher B macht Bezugsgruppen, Status, Quellenabhängigkeit und offene Relationen expliziter und dadurch gezielter prüfbar.
- Der gemeinsame Abgleich bestätigt und kontrolliert diese Beziehungen. Er erzeugt aus diesem identischen Faktenbestand jedoch keine neue unabhängige Tatsache.

## 4. Was wir vorläufig gelernt haben

1. **Gleicher Faktenbestand bedeutet nicht gleiche Abrufstruktur.** A bewahrt den Zusammenhang erzählerisch; B legt Beziehungen und Einschränkungen ausdrücklich als Kanten ab.
2. **Kern-Delta macht bestimmte Prüfungen leichter sichtbar.** Besonders Bezugsgruppen, zeitliche Präzisierung, Quellenabhängigkeit und offene Widersprüche sind explizit adressierbar.
3. **Der klassische Speicher bleibt nützlich.** Er liefert eine lesbare, zusammenhängende Darstellung und verhindert, dass die Informationen nur als isolierte Knoten erscheinen.
4. **Kopplung ist hier zunächst gegenseitige Kontrolle und Ergänzung.** Sie verbessert die Nachvollziehbarkeit der Antwort, hat in diesem Test aber keine neue Tatsache erzeugt, die nicht bereits im gemeinsamen Faktenbestand enthalten war.
5. **Mehr Struktur kostet Platz.** In den konkreten Markdown-Dateien ist B rund 41,4 % länger. Ob sich das in einem echten Speicher durch Referenzen, Indizes oder kompaktere Kodierung relativiert, ist noch offen.

## 5. Was noch nicht getestet wurde

- Abruf durch zwei voneinander isolierte Modellinstanzen
- Automatisierter Such-/Retrieval-Mechanismus
- Blindtest ohne gemeinsamen Gesprächskontext
- Reproduzierbarkeit über mehrere Durchläufe und Modelle
- Token-, Byte-, Laufzeit- und Energieverbrauch in einer technischen Implementierung
- Skalierung auf größere Korpora
- Ob Domino bei partiell fehlenden oder widersprüchlichen Daten zusätzliche korrekte Beziehungen rekonstruiert

## 6. Nächster sinnvoller Schritt

Der nächste Durchlauf sollte die Isolation herstellen:

1. Instanz A erhält ausschließlich Speicher A und die acht Fragen.
2. Instanz B erhält ausschließlich Speicher B und dieselben acht Fragen.
3. Beide Antworten werden unverändert gesichert, bevor sie einander sehen.
4. Erst eine dritte Auswertungsinstanz erhält beide Antworten und beide Speicher und führt den Domino-Abgleich aus.
5. Bewertet werden Faktenabdeckung, korrekte Beziehungen, Kontexttreue, Fehler und zusätzlicher Erkenntnisgewinn.

Dabei sollte die dritte Instanz ausdrücklich markieren, ob ein Zusammenhang **neu erschlossen**, nur **explizit in B gespeichert** oder bereits **im Fließtext von A enthalten** war.

**Vorläufiges Fazit:** Der erste manuelle Pilotlauf zeigt eine funktionale Ergänzung: Der klassische Speicher bietet den erzählerischen Gesamtzusammenhang; Kern-Delta macht Beziehungen und Geltungsgrenzen explizit. Ein zusätzlicher Erkenntnisgewinn durch echte, voneinander unabhängige Instanzen ist damit noch nicht bewiesen.
