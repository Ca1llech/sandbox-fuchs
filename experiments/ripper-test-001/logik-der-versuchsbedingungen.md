# Warum die Pilotbedingungen logisch notwendig sind

**Bezug:** RIPPER-TEST-001, Pilotversion 1.2  
**Zweck:** Erklären, welche Bedingungen für welche Aussage notwendig sind. Nicht jede Bedingung ist für jede Art von Erkenntnis gleich notwendig.

## 1. Kontextisolation

**Notwendig für:** einen fairen Vergleich, ob A, B oder C eine Information aus dem vorgegebenen Material selbstständig findet.

Wenn Arm B bereits die Antwort von A kennt, ist B nicht mehr derselbe Versuch. Der vorherige Lauf verändert den Kontext, aus dem das Modell antwortet. Das gilt auch dann, wenn die nächste Anweisung „ignoriere die vorige Antwort“ lautet: Die Information wurde bereits in den Gesprächsverlauf eingebracht.

**Logische Bedingung:** Jeder Arm muss mit demselben Ausgangswissen starten und darf keine Ergebnisse eines anderen Arms erhalten.

**Muss es ein neuer Chat sein?** Nicht zwingend. Ein neuer Chat ist in der ChatGPT-Oberfläche der praktikable Weg. Ein technischer Harness mit getrennten, frisch initialisierten Sitzungen wäre ebenso geeignet. Entscheidend ist die Isolation, nicht die Chat-Oberfläche.

## 2. Identisches Quellenmaterial und identische Fragen

**Notwendig für:** die Zuschreibung eines Ergebnisunterschieds zur Bearbeitungsweise.

Wenn C ein Faksimile erhält, A aber nur eine Transkription, testet der Versuch nicht die Architektur, sondern den unterschiedlichen Quellenzugang. Wenn eine Variante mehr Fragen beantwortet, ist auch der Aufgabenunterschied ein Störfaktor.

**Logische Bedingung:** Alle Arme erhalten dieselben Quellenrepräsentationen, denselben Kontext, dieselben Fragen und dieselbe Ausgabeanforderung.

## 3. Prüfbudget-Kontrolle B

**Notwendig für:** die Unterscheidung zwischen „Rollenaufteilung hilft“ und „mehr Prüfarbeit hilft“.

Wenn C fünf Rollen und drei Prüfrunden bekommt, A aber nur eine kurze Antwort, kann ein Vorteil von C durch den Zusatzaufwand entstehen. Das wäre kein Nachweis eines Organisationsgewinns.

B erhält deshalb dieselbe Zahl sichtbarer Prüfdurchgänge wie C, aber keine benannten Rollen. Der Vergleich B gegen C ist der entscheidende Test für den Zusatznutzen der funktionalen Kopplung.

**Grenze:** Gleiche Zahl sichtbarer Durchgänge ist noch keine exakt gleiche Rechen- oder Tokenmenge. Dafür wären gemessene Tokens, identische Modellversion und ein kontrollierter API-Harness nötig. Im ChatGPT-Pilot sprechen wir daher nur von gleichem sichtbarem Prüfbudget.

## 4. Referenzstandard und unabhängige Bewertung

**Notwendig für:** eine belastbare Aussage über Richtigkeit.

Wenn das Modell seine eigene Antwort nach denselben Überlegungen bewertet, kann es denselben Fehler zweimal reproduzieren. Ein Bewertungsraster muss vor den Läufen feststehen und sich auf die Quellen stützen. Idealerweise bewertet eine Person die anonymisierten Antworten, ohne zu wissen, welcher Arm sie erzeugt hat.

**Grenze:** Bei historischen Quellen kann auch der Referenzstandard unvollständig sein. Deshalb muss er den Status „vorläufig“ oder „nicht entscheidbar“ zulassen.

## 5. Wiederholungen und mehrere Fälle

**Notwendig für:** Aussagen über Stabilität und Übertragbarkeit.

Ein einzelner Pilot kann zeigen, dass eine bestimmte Methode bei einem bestimmten Quellenproblem nützlich war. Er kann nicht zeigen, dass sie generell besser ist. Zufall, Modellschwankung und die Besonderheiten des Falls können das Ergebnis beeinflussen.

Für einen ersten Funktionsnachweis genügt ein Pilot. Für eine allgemeine Leistungsbehauptung braucht es mehrere unterschiedliche Aufgabenfälle und Wiederholungen, möglichst mit wechselnder Reihenfolge.

## 6. Aufwand und Ressourcen

**Notwendig für:** jede Effizienz- oder Energiesparbehauptung.

- Sichtbare Such- und Prüfschritte erlauben Aussagen über den beobachtbaren Arbeitsablauf.
- Gemessene Zeit erlaubt Aussagen über Laufzeit, sofern Messgrenzen und Wartezeiten sauber definiert sind.
- Gemessene Tokens erlauben Aussagen über Tokenverbrauch, nicht automatisch über Energie.
- Energieaussagen benötigen eine definierte Systemgrenze und tatsächliche Energie- oder Leistungsdaten, zum Beispiel Wh/J über ein Messgerät oder belastbare Telemetrie.

Fehlende Messwerte sind „nicht gemessen“, nicht null. Eine kürzere Antwort ist kein Beleg für weniger Rechenaufwand.

## 7. Versionskontrolle und Präregistrierung

**Notwendig für:** Schutz vor nachträglichem Anpassen des Tests an ein gewünschtes Ergebnis.

Die Fragen und Referenzpunkte müssen vor dem Vergleich eingefroren sein. Wenn ein neuer Quellenbefund auftaucht, wird der Test offen versioniert und vor dem ersten Lauf ergänzt. Nach Beginn einer Ergebnisserie darf die Referenz nicht still verändert werden; nötige Änderungen erhalten eine neue Version und werden auf alle betroffenen Arme gleich angewendet.

## 8. Was ist im aktuellen ChatGPT-Umfeld möglich?

Möglich:
- Quellen vergleichen und neue Befunde dokumentieren,
- Fragen und Referenzpunkte präregistrieren,
- getrennte frische Chats als praktische Kontextisolation nutzen,
- sichtbare Prüfschritte und Korrekturen protokollieren,
- einen explorativen Funktionsdurchlauf durchführen.

Nicht belastbar möglich, ohne zusätzliche technische Instrumentierung:
- versteckte Token- oder Compute-Kosten auslesen,
- GPU-/Serverenergie messen,
- drei ChatGPT-Antworten als technisch unabhängige Modellinstanzen garantieren,
- mit einem einzigen Fall allgemeine Überlegenheit statistisch belegen.

## Kurzschlussfolgerung

Die logische Notwendigkeit lautet nicht „wir brauchen unbedingt drei Chatfenster“. Sie lautet:

**Wir brauchen drei getrennte Ausgangskontexte, identische Belege und Aufgaben, einen fairen Aufwandvergleich und einen vorab festgelegten Bewertungsmaßstab.**

Neue Chats sind hier das praktisch verfügbare Mittel zur Kontextisolation. Arm B ist nötig, damit ein Vorteil von C nicht bloß „mehr Prüfen“ bedeutet. Unabhängige Bewertung und Wiederholungen sind nötig, sobald wir über einen einzelnen explorativen Fund hinausgehen wollen.
