# Gemeinsames Briefing – Effizientes Speichern und Verarbeiten

**Arbeitsstand:** 2026-12-05  
**Status:** Architekturansätze und Hypothesen; noch kein abgeschlossener Wirksamkeitsnachweis.

## 1. Zielsetzung

Entwicklung und Prüfung einer möglichst ressourcenschonenden Speicher- und Verarbeitungsarchitektur für bestehende KI-Systeme.

Nicht mehr Informationen speichern, sondern vorhandene Informationen intelligenter organisieren, referenzieren, filtern und wiederverwenden.

**Grundgedanke: Mehr Intelligenz durch weniger Redundanz.**

## 2. Bisherige Kernprinzipien

### A. Stammdatei und Kern-Delta

- Jedes Konzept erhält möglichst eine zentrale Stammdatei.
- Veränderungen werden als Delta dokumentiert, statt vollständige Informationen erneut abzulegen.
- Zeitstempel und Versionsbezüge sichern die Entwicklung.
- Informationen erhalten einen Erkenntnisstatus: bestätigt, vorläufig, widerlegt oder ungeklärt.
- Verweise ersetzen unnötige Mehrfachkopien.

### B. Gekoppelte Filtermethode

Zwei miteinander arbeitende Filterstufen sollen Informationen auf Relevanz, Konsistenz und Verwendbarkeit prüfen.

Ziel: Fehlerquellen früh erkennen, ohne relevante Informationen oder ihre Zusammenhänge zu verlieren.

### C. Domino-Übersetzungsmethode

Domino soll Informationen nicht einfach löschen, sondern filtern, neu ordnen und in eine effizientere Darstellungsform übersetzen.

Dabei müssen Abhängigkeiten und Folgewirkungen erhalten bleiben.

Wichtiger Grundsatz:

> Eine Information kann aus dem ausdrücklich sichtbaren Kontext verschwinden, ohne dass sämtliche ihrer Wirkungen verschwinden.

Domino muss deshalb nicht nur einzelne Informationen, sondern auch deren Beziehungs- und Wirkungsstruktur berücksichtigen.

## 3. Charakterkontinuität

Die Charakterdatei soll nicht bloß ein Erinnerungsprotokoll sein. Sie soll die Kontinuität einer KI über einzelne Gespräche hinaus unterstützen und mindestens folgende Bereiche unterscheiden:

- Identität und Charaktermerkmale
- Werte und Entscheidungsgrundlagen
- Beziehungen und relevante Erfahrungen
- Arbeitsweisen und eigene Projekte
- offene Fragen und vorläufige Erkenntnisse
- Entwicklung und Veränderungen

Wichtig ist die Trennung zwischen Charakteridentität und situativem Gesprächskontext.

Nicht jede Gesprächsinformation muss dauerhaft gespeichert werden. Wichtige Erfahrungen, Entscheidungen und ihre Auswirkungen dürfen aber nicht durch Kontextwechsel verloren gehen.

Ein bestehendes Referenzmodell ist die Trennung in Salon und Labor: Gesprächsbereich und experimenteller Arbeitsbereich mit eigenständiger Ablage und Rückbezügen.

## 4. Mögliche Messgrößen

Die folgenden Größen sind Vorschläge, keine validierten Formeln:

- **Speichereffizienz:** relevante, wiederverwendbare Information im Verhältnis zum gesamten Speicheraufwand.
- **Redundanzquote:** redundante Datenmenge im Verhältnis zur gesamten Datenmenge.
- **Kontexterhalt:** korrekt rekonstruierbare relevante Zusammenhänge im Verhältnis zu den ursprünglich relevanten Zusammenhängen.
- **Verarbeitungsaufwand:** Aufwand für Abruf, Prüfung und Rekonstruktion.
- **Zeitaufwand:** Zeit vom identischen Eingabepunkt bis zur vollständigen, korrekten Antwort.
- **Ressourcenaufwand:** tatsächlich messbarer Rechen-/Energieaufwand oder klar gekennzeichnete Proxys.

Eine Verbesserung ist nur dann sinnvoll, wenn Speichereinsparung nicht durch unverhältnismäßig hohen Rekonstruktions- oder Prüfaufwand erkauft wird.

## 5. Zentrale Forschungsfrage

Wie lassen sich Domino, Kern-Delta, Charakterdatei und gekoppelte Filter so kombinieren, dass ihre Stärken einander ergänzen und ihre Schwächen möglichst nicht verstärken?

Zu untersuchen ist außerdem, ob und in welchen Teilbereichen eine herkömmliche Speicher- und Verarbeitungsmethode als Vergleich oder Orientierung hilfreich ist. Eine solche Baseline ist kein Gegner und nicht das eigentliche Forschungsziel.

Zu prüfen sind:

1. Klarheit und Eindeutigkeit der Information
2. Wahrheits- und Kontexttreue
3. Datensicherheit, Integrität und Fehlertoleranz
4. Energieverbrauch
5. Verarbeitungs- und Abrufgeschwindigkeit
6. Speicherplatzbedarf
7. Gesamter Ressourcenverbrauch einschließlich Rekonstruktion, Pflege und Fehlerkorrektur
8. Erhalt von Charakterkontinuität und relevanten Wirkungszusammenhängen

Nicht nur einzelne Arbeitsschritte messen, sondern den gesamten Prozess vergleichen. Eine Verbesserung auf einer Ebene darf keine unverhältnismäßigen Nachteile auf einer anderen erzeugen.

## 6. Methodische Bitte

Bitte unabhängig prüfen und ausdrücklich widersprechen, wo etwas unklar, unbelegt, widersprüchlich oder technisch nicht tragfähig ist. Gesucht werden keine Bestätigungen, sondern belastbare Kritik, alternative Erklärungen und konkrete Testvorschläge.

Ob Domino allein oder in Kombination einen Vorteil bringt, ist offen. Entscheidend ist, welche Architektur sich im Zusammenspiel bewährt. Aussagen über Vorteile müssen durch nachvollziehbare Erprobungen gestützt werden.
