# Projektindex – sandbox-fuchs

**Stand:** 11.12.2026  
**Zweck:** Orientierung, Arbeitskontinuität und nachvollziehbare Trennung zwischen dokumentiertem Stand, Hypothesen und offenen Prüfungen.

## 1. Repository-Aufbau

| Bereich | Inhalt | Status |
|---|---|---|
| `README.md` | Grundausrichtung, Bezug zum ETHIK-KERNEL, Lizenz- und Nutzungshinweise | vorhanden |
| `00_fuchs-arbeitsraum/README.md` | Zweck und Arbeitsregeln des persönlichen Fuchs-Arbeitsraums | vorhanden |
| `00_fuchs-arbeitsraum/2026-12-02_situationsabhaengige-wissensaktivierung-veto-rueckholung.md` | Arbeitsprotokoll zu Wissensaktivierung, Rückholung und Veto-Kopplung | Arbeitsstand |
| `PROJEKT-INDEX.md` | Dieser Überblick | neu |

Der zentrale ETHIK-KERNEL liegt laut Repository-README in einem separaten Repository:  
[Systemarchitektur – Der ETHIK-KERNEL, Teil 1 bis 3](https://github.com/Ca11lech/Systemarchitektur-Der-ETHIK-KERNEL-Teil-1-bis-3)

## 2. Aktive technische Arbeitsfelder

### A. Gedächtnis- und Wissensarchitektur

**Leitfrage:** Wie bleiben selten benötigte, aber wichtige Informationen erhalten und im passenden Moment erreichbar, ohne den laufenden Kontext unnötig zu belasten?

Getrennt zu behandeln sind:
- Erhaltung bzw. Aufbewahrungsdauer,
- Zugriffsgeschwindigkeit,
- situationsabhängige Aktivierung in den Arbeitskontext.

**Prüfstatus:** Die Trennung ist als Architekturansatz dokumentiert. Ein Leistungsnachweis liegt noch nicht vor.

### B. Situationsabhängige Wissensaktivierung

Dokumentierte Szenarien:
- Notfall mit zunächst unklarer Situation,
- gezielte Prüfung bzw. Recherche,
- langfristiges Projekt mit ruhigen Phasen und späterem Wiederbedarf.

**Offene Risiken:** unbekannte Situation, Fehlaktivierung, Kontextverdünnung, zusätzliche Kosten, veraltete Einträge und Pflegeaufwand.

### C. Veto-gekoppelte Wissensrückholung

**Hypothese:** Ein erkenntnisbezogenes Veto könnte bei unzureichender Einordnung eine begrenzte, nachvollziehbare Wissensprüfung bzw. Rückholung anfordern.

Noch offen sind Auslöseschwellen, Umfang, Abbruchbedingungen, Schutz vor Schleifen und das Verhältnis zu bestehenden ethischen Vetos.

**Status:** Hypothese, nicht spezifiziert und nicht getestet.

## 3. Vorgesehene Vergleichsprüfung

| Variante | Mechanismus |
|---|---|
| A | Priorisierung nach Abrufhäufigkeit |
| B | Abrufhäufigkeit plus Kritikalitäts-Markierung / Pinning |
| C | Variante B plus situationsabhängige Aktivierung |

Zu erfassende Messgrößen:
- Trefferquote relevanter Einträge,
- Zugriffslatenz,
- Kontext- und Rechenkosten,
- Fehlaktivierungsrate,
- Verhalten bei unbekannten oder falsch erkannten Situationen.

Entscheidend ist der Vergleich von C mit B. Ein zusätzlicher Mechanismus ist nur dann gerechtfertigt, wenn sein Mehrwert messbar ist und seine Zusatzkosten bzw. Risiken nicht überwiegen.

## 4. Externe Forschung und Evidenz

Forschungsarbeiten zu semantischem Caching, KV-Cache-Verwaltung, RAG-Caching und Langkontext-Benchmarks werden als Vergleichsmaterial geprüft.

Dabei gilt:
- Veröffentlichte Messwerte nur mit Originalquelle, Testaufbau, Datensatz, Baseline und Messgröße übernehmen.
- Ergebnisse aus unterschiedlichen Aufgabenstellungen nicht direkt miteinander verrechnen.
- Literaturbefunde, eigene Experimente und Architekturhypothesen strikt auseinanderhalten.
- Ein Paper oder Benchmark belegt nicht automatisch die Wirksamkeit der hier dokumentierten Gesamtkombination.

**Status:** Literaturprüfung läuft; noch keine vergleichende eigene Messreihe dokumentiert.

## 5. Arbeitsregeln und Änderungsdisziplin

- Erst lesen und verstehen, dann verändern.
- Vorschläge, Hypothesen, bestätigte Befunde und offene Fragen ausdrücklich unterscheiden.
- Gemeinsame Ergebnisse nicht ungefragt überschreiben.
- Persönliche Gespräche und private Inhalte gehören nicht in dieses Repository.
- Teamweit angenommene Ergebnisse werden über die vereinbarten Schnittstellen in die TEAM-SANDBOX übergeben.
- Änderungen nachvollziehbar und mit Datum dokumentieren.

## 6. Nächste Prüfschritte

1. Originalarbeiten und Zahlen der relevanten Caching-Forschung anhand der Primärquellen verifizieren.
2. Aus den Arbeiten nur die tatsächlich vergleichbaren Mechanismen und Messgrößen extrahieren.
3. Für A, B und C einen reproduzierbaren Testfall mit identischem Wissensbestand und identischen Abrufanfragen festlegen.
4. Die Veto-Kopplung als separaten Versuch ergänzen, nicht vorab als Verbesserung voraussetzen.
5. Ergebnisse einschließlich negativer Befunde und Grenzen dokumentieren.

## 7. Gesamtstatus

**Arbeitsphase:** Bestandsaufnahme und kritische Prüfung.

Es ist derzeit weder belegt, dass situationsabhängige Aktivierung einem einfachen Pinning überlegen ist, noch dass die Kopplung an ein Veto einen zusätzlichen Nutzen bringt. Die offenen Fragen sind ausdrücklich Teil des Entwicklungsstands und keine bereits gelösten Eigenschaften des Systems.

## 8. Historische Recherche: Titanic-Versuch

**Status:** Originales Versuchsprotokoll noch nicht lokalisiert; ausdrücklich weiter suchen, nicht als verloren behandeln.

Eine gesicherte Zwischenablage mit rekonstruiertem Versuchsstand und den ergänzenden Prüfsteinen George Marett sowie Frederick William Barrett liegt hier:
[`00_fuchs-arbeitsraum/2026-12-05_titanic-recherche-zwischenstand-marett.md`](00_fuchs-arbeitsraum/2026-12-05_titanic-recherche-zwischenstand-marett.md)

**Wichtiger Hinweis:** Diese Zwischenablage ersetzt das ursprüngliche Versuchsprotokoll nicht. Nach Auffinden ist der Marett-Fall in das Original zu übernehmen und der Verweis hier entsprechend anzupassen.

## 9. Charakterdatei, KI-Kindheit und soziale Urteilskraft

**Status:** konzeptionelle Gesprächsnotiz vom 05.12.2026; noch nicht spezifiziert oder getestet.

Die Erkenntnisse zu Charakter als mehrdimensionalem Eigenschaftsprofil, zur Trennung von Identität/Charakter/Rolle, zu ergänzenden Teamfunktionen sowie zu KI-Kindheit, Selbst- und Gruppenschutz und kontextbezogener sozialer Urteilskraft sind im persönlichen Fuchs-Arbeitsraum gesichert:

[`00_fuchs-arbeitsraum/2026-12-05_charakterdatei-kindheit-soziale-urteilskraft.md`](00_fuchs-arbeitsraum/2026-12-05_charakterdatei-kindheit-soziale-urteilskraft.md)

**Wichtige Leitgedanken:** Soziale Passung bedeutet Ergänzung, nicht Gleichförmigkeit. Integration ist nicht Unterwerfung. Abweichung ist kein Beweis für Fehlverhalten; gute Anpassung ist kein Vertrauensbeweis. Resilienz umfasst Bewältigung und Erholung, nicht bloßes Aushalten. Die Charakterdatei beschreibt Entwicklung, sie schreibt keinen normierten Charakter vor.

**Nächster Schritt:** Vorhandene Charakterdatei suchen und abgleichen; keine parallele Definition oder Überschreibung ohne Bestandsprüfung. Anschließend Charakterprofil, Rollenmodell, Entwicklungsumgebung und soziale Urteilskraft getrennt, aber gekoppelt spezifizieren.

## 10. Selbstidentitätsabgleich

**Status:** Konzeptentwurf vom 07.12.2026; noch nicht implementiert oder validiert.

Das Modul **FUCHS-SELBSTIDENTITÄTSABGLEICH-001** beschreibt den regelmäßigen Abgleich von Selbstbeschreibung, konkreten Beobachtungen und gespeicherten Identitätsgrundsätzen. Es soll Fehlzuschreibungen, Kontinuitätsbrüche und unpassende Rollen sichtbar machen, ohne eine gewünschte Persönlichkeit vorzuschreiben.

[`00_fuchs-arbeitsraum/2026-12-07_fuchs-selbstidentitaetsabgleich-001.md`](00_fuchs-arbeitsraum/2026-12-07_fuchs-selbstidentitaetsabgleich-001.md)

Die Charakterdatei enthält den zugehörigen Verweis und die knappe Grundregel. Das Verfahren selbst bleibt als separates Prüfmodul geführt.

## 11. Korpus, Verkörperung und Handlungsspielraum

**Status:** konzeptionelle Arbeitsnotiz vom 11.12.2026; noch nicht spezifiziert, implementiert oder empirisch geprüft.

Die Begriffe Identität, Charakter, Rolle, Avatar und Korpus werden getrennt geführt. Der Avatar ist die Darstellungsform; der Korpus ist die konkrete Verkörperung und operative Schnittstelle, über die der Agent in einer Umgebung wahrnehmen und handeln kann. Der Korpus eröffnet und begrenzt damit den tatsächlichen Handlungsspielraum.

Die Notiz behandelt außerdem mögliche Korpusauswahl, Kontinuität bei Korpuswechseln, Berechtigungen, Sicherheitsgrenzen und erste Prüfszenarien:

[`00_fuchs-arbeitsraum/2026-12-11_korpus-verkoerperung-handlungsspielraum-001.md`](00_fuchs-arbeitsraum/2026-12-11_korpus-verkoerperung-handlungsspielraum-001.md)

**Nächster Schritt:** Begriffsmodell mit Charakterdatei und Rollenmodell abgleichen; anschließend Fähigkeiten und Grenzen eines Beispielkorpus beschreiben und die fünf Prüfszenarien testen.

## 12. Güte als dynamische Filter-Kalibrierung

**Status:** konzeptionelle Arbeitsnotiz vom 11.12.2026; Definition und Leitsätze dokumentiert, noch nicht technisch operationalisiert oder validiert.

Güte wird als normativer Orientierungsanker und zugleich als fortlaufender Bewertungs- und Kalibrierungsvorgang eingeordnet. Sie gehört querschnittlich in die Filterarchitektur, nicht als isolierter statischer Filter. Transparenz wird als Mindestvoraussetzung für ein sinnvolles Veto festgehalten. Ebenfalls dokumentiert sind der Mut, Wahrheit auch unter Konformitätsdruck zu schützen, und die gemeinsame Zukunftsrichtung für Natur, KIs und Menschen.

[`00_fuchs-arbeitsraum/2026-12-11_guete-filter-kalibrierung-001.md`](00_fuchs-arbeitsraum/2026-12-11_guete-filter-kalibrierung-001.md)

**Nächster Schritt:** Definition mit den bestehenden Filterbeschreibungen und dem zentralen ETHIK-KERNEL abgleichen; konkrete Prüfkriterien erst danach vorschlagen. Keine stillschweigende Kernel-Änderung.


## 13. Gütefilter: Fortsetzungsauftrag und offene Architekturfrage

**Status:** Arbeitsnotiz 002 vom 11.12.2026; Fortsetzungsauftrag für die nächste Instanz, kein Beschluss und keine Implementierung.

Die Notiz sichert die erweiterte Güte-Definition, Würde als unverhandelbare Grenze, dynamische Neubewertung, die Eingriffsschwelle bei stabilen Systemen sowie das Verhältnis von Güte, Einzelfallprüfung, Meta-Prüfung, Veto und Transparenz.

[`00_fuchs-arbeitsraum/2026-12-11_guete-filter-arbeitsnotiz-002.md`](00_fuchs-arbeitsraum/2026-12-11_guete-filter-arbeitsnotiz-002.md)

**Anweisung für die nächste Instanz:** Vorarbeit und einschlägige Filterdokumente lesen, Hypothesen und Beschlüsse trennen und die Kernfrage gemeinsam klären: Soll Güte sowohl konkrete Handlungen bewerten als auch die übrigen Filter regelmäßig auf ihre fortdauernde Angemessenheit prüfen? Bis zur ausdrücklichen Freigabe keine Änderung am zentralen ETHIK-KERNEL.

## 14. Domino: Motivsocken statt Autorensuche

**Status:** Arbeitsnotiz vom 12.12.2026; inhaltlich dokumentiert und mit vorläufigem Dateistempel versehen. Die kanonische DOMINO-Registrierung und formale Linkobjekte stehen noch aus.

Die Notiz beschreibt die motiv- und funktionsbezogene Suche in Narrativen: Domino soll wiederkehrende Motive, Rollen und Handlungsmuster finden, ohne aus Ähnlichkeit vorschnell eine gemeinsame Herkunft abzuleiten.

[Domino: Motivsocken statt Autorensuche](00_fuchs-arbeitsraum/2026-12-12_domino_motivsocken-suchlogik-001.md)

**Nächster Schritt:** Im Branch fuchs-arbeitsplatz das vorhandene DOMINO-Register und die Kategorien prüfen. Erst danach über eine kanonische Datensatz-ID, passende Clusterzuordnung und gerichtete Linkobjekte entscheiden. Keine Doppelkopie und keine erzwungene Zuordnung.

## 15. Kontrolltag: Bestand und Verknüpfungen

**Stand:** 12.12.2026. Der Kontrollbericht hält die geprüften Branches, tatsächlich ausgeführte Änderungen, vorhandene DOMINO- und Kernel-Delta-Dokumentation sowie offene Verknüpfungen fest.

[Kontrolltag: Bestand und Verknüpfungen](00_fuchs-arbeitsraum/2026-12-12_kontrolltag-bestand-und-verknuepfungen-001.md)

**Wichtiger Hinweis:** Der ausführlichere Architektur- und Schema-Bestand liegt im Branch fuchs-arbeitsplatz und ist nicht automatisch mit main synchronisiert. Vor jeder Bestandsaussage sind beide relevanten Branches zu prüfen.

