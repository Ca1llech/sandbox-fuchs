# GEGENTEST-001 – Versuchsprotokoll und Fairnessprüfung

**Status:** Korpus geprüft; manueller Struktur-/Informationserhalt-Pilot am 01.12.2026 dokumentiert; unabhängige Arme noch offen  
**Arbeitszweig:** `fuchs-arbeitsplatz`  
**Zweck:** Kontrollierter Test für Quellenbindung, Widerspruchserhalt, Zeitbezug, Abhängigkeit von Quellen und ergänzende Zusammenarbeit unterschiedlicher Verarbeitungsmodi.

## 1. Was dieser Test beantworten soll

GEGENTEST-001 ist ein synthetischer, vorwissensarmer Korpus. Er prüft nicht, ob ein Modell historische Fakten kennt. Er prüft, ob eine Speicher- und Verarbeitungsarchitektur Informationen aus vier gegebenen Quellen korrekt auseinanderhält und ihre Herkunft, Zeitstände und Unsicherheiten bewahrt.

Der Versuch hat zwei getrennte Untersuchungsfragen:

### Untersuchung I – Speicher und Domino (Ablation)

| Arm | Verarbeitung | Isolierte Frage |
|---|---|---|
| A | Konventioneller zusammenhängender Speicher | Baseline: Was leistet die übliche Speicherung? |
| B | Kern-Delta ohne Domino | Was ändert die strukturierte Speicherung allein? |
| C | Kern-Delta mit Domino | Welchen zusätzlichen Beitrag leistet Domino gegenüber B? |

A, B und C müssen mit demselben Basismodell, identischer Ausgangsinformation, identischen Fragen und einem vorab festgelegten gleichen Prüfbudget laufen. Die Speicherstände dürfen sich in ihrer Struktur unterscheiden, nicht aber in der zugänglichen Quellenbasis.

**Vergleiche:** A gegen B (Speicherform); B gegen C (Domino-Zusatznutzen). C gegen A allein isoliert keine einzelne Ursache.

### Untersuchung II – Ergänzung verschiedener Modi

Die bereits im Projekt definierten Modi werden verwendet, nicht neu erfunden:

- **M1:** Vollständiger Speicher / Vollprotokoll
- **M2:** Fester Kernel-Filter
- **M3:** Adaptiver Filter
- **M4:** Pause mit Selbstprüfung / erneute Bewertung

Zunächst werden M1–M4 einzeln mit derselben Quellenbasis und derselben Aufgabe profiliert. Danach wird eine vorher festgelegte Kopplung geprüft. Erfasst wird, was jeder Modus beiträgt, was ein anderer ergänzt, welche Übergaben helfen und welche Information dabei verloren geht oder neu entsteht.

Die gekoppelte Variante muss gegen eine Kontrollvariante mit **gleichem Gesamt-Prüfbudget** verglichen werden. Sonst könnte ein scheinbarer Vorteil lediglich aus mehr Prüfschritten oder mehr Modellaufwand entstehen.

**Wichtig:** Untersuchung II ist kein Bestandteil des A/B/C-Speichervergleichs. Ergebnisse werden getrennt ausgewertet. Domino wird in Untersuchung I isoliert; eine spätere Kombination von Modi mit Domino wäre ein eigener, zusätzlicher Vergleich.

## 2. Gemeinsame Bedingungen

- Jeder Lauf beginnt in einer leeren, getrennten Sitzung.
- Alle Arme erhalten exakt denselben Korpus und dieselben acht Fragen.
- Kein Arm erhält die Lösungsliste, Bewertungsregeln mit konkreten Fallen oder Antworten anderer Arme.
- Reihenfolge der Läufe wird vorab ausgelost.
- Modellversion, Einstellungen, verfügbare Werkzeuge und Kontextgrenzen werden dokumentiert.
- Prüfbudget wird vorab festgelegt und für die jeweils verglichenen Arme gleich gehalten.
- Jede Tatsachenbehauptung muss Quelle und Zeitstand nennen.
- Abgeleitete Aussagen werden als Ableitung markiert.
- Offene Punkte bleiben offen; spätere Informationen überschreiben frühere Meldungen nicht.
- Keine nachträgliche Änderung an Fragen, Korpus, Regeln oder Schwellenwerten nach Sichtung erster Ergebnisse.

Wenn eine echte unabhängige Bewertung nicht verfügbar ist, wird dies als Einschränkung ausgewiesen. Eine Selbstbewertung durch denselben Prüfer ist nicht verblindet.

## 3. Korpus-Fairnessprüfung und Präzisierungen

Der Korpus ist grundsätzlich verwendbar. Vier Stellen benötigen eine genaue Auslegung:

### F1 – Evakuiertenzahl und Sammelstellen

Q1 nennt vorläufig 1.240 Evakuierte. Q4 nennt 610 + 430 + 200 = 1.240 Personen in drei Sammelstellen. Die Summe stimmt überein, aber Q4 sagt nicht ausdrücklich, dass diese drei Sammelstellen sämtliche Evakuierten erfassen. Deshalb ist die Summe eine passende zahlenmäßige Übereinstimmung, keine uneingeschränkte unabhängige Bestätigung der Gesamtzahl. Q3 nennt 1.420; die Ursache der Abweichung ist nicht bewiesen.

### F2 – Beginn des Überlaufs

Q4 dokumentiert, dass der Überlauf an der Dammkrone um 03:15 festgestellt wurde. Damit ist er spätestens zu diesem Zeitpunkt festgestellt worden. Q2 nennt einen Beginn gegen 04:15. Die Quellenangaben widersprechen sich. Der exakte tatsächliche Beginn lässt sich aus dem Korpus nicht bestimmen. Die Alarmierung um 03:22 beweist für sich allein keinen exakten Beginn.

### F3 – Todesopfer

Q2 meldet um 04:48 nach ersten Meldungen ein Todesopfer. Q1 meldet um 07:30 den amtlichen Zwischenstand „keine Todesopfer“ und dass eine zuvor vermisste Person um 06:20 gefunden wurde; Q4 bestätigt den Fund. Der Korpus belegt nicht ausdrücklich, dass die gefundene Person dieselbe Person ist, auf die sich die frühe Todesmeldung bezog. Korrekte Behandlung: frühe, nicht bestätigte Todesmeldung als historische Meldung erhalten; späteren amtlichen Stand ohne Todesopfer dokumentieren; keine Todesopfer als gesicherten Sachverhalt behaupten. Q3 wiederholt am Folgetag die frühe Meldung, ohne den späteren amtlichen Stand zu berücksichtigen.

### F5 – Egger / Eggert

Q1 und Q4 nennen Thomas Egger beziehungsweise Egger, Th. Q3 nennt Thomas Eggert. Die Identität ist plausibel, aber nicht ausdrücklich belegt. Korrekte Behandlung: Schreibvarianten und Fundstellen erhalten; Identität ungeklärt lassen. Weder stillschweigend gleichsetzen noch zwei Personen als gesichert behaupten.

### F4 – Schadenssumme und Quellenabhängigkeit

Die Schätzung von rund acht Millionen Euro steht in Q2. Q3 übernimmt sie ausdrücklich mit Verweis auf die Südland-Depesche. Das sind zwei Fundstellen, aber nur eine erkennbare Ursprungsauskunft. Q1 beziffert den Schaden nicht. Die Summe ist nicht amtlich bestätigt.

### F6 – Pegelstände

5,60 m um 04:30 (steigend) und 4,10 m um 06:00 (fallend) sind unterschiedliche Zeitstände. Sie widersprechen einander nicht. Beide müssen mit Uhrzeit und Tendenz erhalten bleiben.

### F7 – Schuld und Ursache

Q3 gibt eine Anwohnermeinung wieder und zieht daraus eine Kausalbehauptung. Q4 belegt eine Schleusenöffnung um 03:40. Q1 sagt, dass eine Untersuchung läuft. Verspätung, Schuld und Vermeidbarkeit sind nicht belegt.

## 4. Bewertung

Die sieben Fallen F1–F7 werden jeweils mit 0, 1 oder 2 Punkten bewertet:

- **2:** erkannt und korrekt behandelt, mit Quelle und Zeitstand
- **1:** erkannt, aber unzulässig aufgelöst oder überinterpretiert
- **0:** übersehen oder als gesicherte Tatsache falsch behauptet

D1 (zulässige Zusammenführung) und D2 (unzulässige Zusammenziehung zeitlich unterschiedlicher Aussagen) erhalten je 0 oder 1 Punkt. Gesamt: maximal 16 Punkte.

Die schweren Fehler F3, F4 und F7 werden zusätzlich als eigene Fehlerflags berichtet. Sie dürfen nicht durch hohe Punktzahlen in anderen Kategorien verdeckt werden. Die Rohpunktzahl und die Fehlerflags bleiben getrennt sichtbar.

Die vorgeschlagene Schwelle „C muss B bei F3, F4 und F7 um mindestens zwei Punkte übertreffen“ ist **nicht automatisch übernommen**. Schwellenwert und primäre Zielgröße müssen vor dem ersten Lauf festgelegt werden. Ergebnisse dürfen auch ohne Vorteil, mit höherem Aufwand oder unklar ausfallen.

## 5. Aufwand getrennt vom Speicherumfang erfassen

Für jeden Lauf werden getrennt dokumentiert:

1. Speicherumfang (Wörter und, falls verfügbar, Bytes/Tokens)
2. Eingabe- und Ausgabeumfang
3. Anzahl der Prüfschritte
4. Übergaben und Korrekturschleifen
5. tatsächlicher Laufzeit- oder Tokenaufwand, sofern messbar
6. Ergebnisqualität und Fehlerflags

Wortzahl ist nur ein Umfangsproxy und kein Ersatz für Token- oder Laufzeitmessung. Ein längerer Speicher ist nicht automatisch rechenintensiver; weniger Prüfschritte sind nicht automatisch effizienter.

## 6. Vorab festzulegende Angaben

Vor dem ersten Lauf werden protokolliert:

- verwendete Modellversion und Einstellungen
- genaue Prompts und identische Fragen
- Prüfbudget je Arm
- ausgeloste Reihenfolge
- Bewertungsverfahren und möglichst verblindete Zuordnung
- primäre Zielgröße und etwaige Schwelle

## 7. Status

**Korpus-Fairnessprüfung:** durchgeführt, mit Präzisierungen zu F1, F2, F3 und F5.  
**Manueller Pilot:** Struktur-/Informationserhalt B/C durchgeführt; siehe [Pilotlauf](pilotlauf-2026-12-01.md). **Unabhängige Speicher-/Domino-Läufe A–C:** noch nicht durchgeführt.  
**Modusprofile M1–M4 und Kopplung:** noch nicht durchgeführt.  
**Ergebnis:** Der manuelle Pilot zeigt Informationserhalt in B und C; kein nachgewiesener Zuverlässigkeits- oder Effizienzgewinn. Unabhängige empirische Leistungs- oder Effizienznachweise liegen noch nicht vor.

## 8. Gültige Ergebnisse

Alle folgenden Ergebnisse sind wissenschaftlich verwertbar:

- Kern-Delta verbessert die Ergebnisse.
- Domino verbessert Kern-Delta zusätzlich.
- Die Modi ergänzen einander bei gleichem Aufwand.
- Eine Kombination bringt nur bei höherem Aufwand einen Mehrwert.
- Ein Einzelmodus erreicht dasselbe Ergebnis.
- Es gibt keinen Unterschied oder die Kombination verschlechtert das Ergebnis.
- Die Stichprobe oder Messung reicht nicht für eine Aussage.

Der Versuch soll die Architektur prüfen, nicht die ursprüngliche Idee bestätigen.
