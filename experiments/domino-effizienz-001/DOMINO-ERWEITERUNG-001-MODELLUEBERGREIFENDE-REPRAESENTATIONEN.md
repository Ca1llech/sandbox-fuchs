# DOMINO-ERWEITERUNG-001 – Ähnlichkeit, modellübergreifender Abruf und situationsabhängige Präzision

**Stand:** 2026-12-09  
**Arbeitszweig:** `fuchs-arbeitsplatz`  
**Status:** Forschungsabgleich dokumentiert; Architekturanschlüsse identifiziert. Keine Implementierung oder eigene technische Replikation behauptet.

## 1. Anlass und Einordnung

Domino wurde ursprünglich von Gabriele Tiefenthaler als **intelligentes Such- und Beziehungsverfahren** gedacht, nicht als Speicher- oder Deduplizierungssystem. Kern/Delta und die Cluster-/Amygdala-Speicheridee erfüllen eigene Speicherfunktionen. Domino soll passende Informationen und Beziehungen auffinden und abhängig vom aktuellen Bedarf zugänglich machen.

Die Forschung zu modellübergreifenden Repräsentationen liefert inzwischen unabhängige Anknüpfungspunkte für mehrere Grundannahmen des ursprünglichen Domino-Gedankens. Diese Anknüpfungspunkte sind keine Gleichsetzung der Verfahren: Die wissenschaftlichen Arbeiten untersuchen konkrete interne Repräsentationen und Aktivierungen von Sprachmodellen; Domino ist eine übergeordnete Such- und Architekturidee, deren konkreter Algorithmus und Leistungsfähigkeit gesondert geprüft werden müssen.

## 2. Funktionsmodell aus der aktuellen Konzeptklärung

| Ebene | Aufgabe |
|---|---|
| Ähnlichkeit | Passende Informationen bzw. Kandidaten finden |
| Beziehung | Zusammenhänge und Zugehörigkeiten erkennen |
| Situation | Entscheiden, welche Verbindung gerade relevant ist |

**Wichtige Trennung:** Ähnlichkeit ist weder Identität noch automatisch eine bestätigte Beziehung. Sie öffnet den Suchraum. Die Anforderung und der situative Verwendungszweck filtern die Kandidaten.

### Situationsabhängige Mindestähnlichkeit

Das Sockenbeispiel von Gabriele Tiefenthaler:

- Geht es nur darum, ob Socken wärmen, genügt eine Mindestähnlichkeit von **5/3**.
- Sollen die Socken zu einem Anzug passen, ist **5/5** erforderlich.

Die Werte 5/3 und 5/5 werden hier als Originalbezeichnungen übernommen. Ihre mathematische Definition bzw. Parametrisierung ist noch nicht formal spezifiziert.

Daraus folgt als Architekturprinzip:

**Die erforderliche Präzision eines Treffers hängt von seiner vorgesehenen Verwendung ab.**

Ein großzügiger erster Suchschritt kann Kandidaten finden. Die konkrete Anforderung entscheidet, welche davon brauchbar sind. Bei folgenreichen Handlungen oder präzisen Entscheidungen kann die abschließende Feinfilterung eine sehr hohe, gegebenenfalls vollständige Übereinstimmung verlangen. Nicht jeder Suchkandidat muss bereits im ersten Schritt die maximale Genauigkeit erfüllen.

Das könnte Rechenaufwand sparen, weil teure Feinprüfung nur auf den für die Situation relevanten Kandidaten ausgeführt wird. Dieser Effizienzgewinn ist eine Architekturhypothese und noch nicht durch einen Domino-Benchmark gemessen.

## 3. Wissenschaftliche Befunde

### 3.1 Plato’s Key – Stanford Hazy Research, 25.11.2026

Quelle: Vivien Cheng, Jerry Liu, Morris Yau und Chris Ré, „Plato’s Key“, Hazy Research, Stanford University.  
https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key

Die Arbeit untersucht, ob ein Sprachmodell interne Repräsentationen eines anderen Modells verwenden kann, ohne die Modellgewichte neu zu trainieren. Dazu werden interne Zustände mit einer Rotation und einem globalen Skalierungsfaktor in den Repräsentationsraum des Empfängermodells übertragen.

**Dokumentierte Versuchsanordnung und Ergebnisse:**

- 12 Basismodelle aus 8 Modellfamilien, Größenordnung 1,5 bis 27 Milliarden Parameter.
- 20 Modellpaare und 8.800 Fakten in der Transferauswertung.
- Median der modellübergreifenden Transfergenauigkeit: 41 Prozent; der Vergleichswert beim Austausch innerhalb desselben Modells lag bei 55 Prozent.
- Eine Kette A → B → C behielt im Median 99 Prozent der Genauigkeit einer direkten Übertragung A → C.
- Eine Projektion auf 256 Hauptkomponenten behielt im Median 74 Prozent der Genauigkeit der vollständigen Übertragung.
- Von untersuchten Abruffehlern wurden 56 Prozent als „Dark Memories“ klassifiziert: Das Wissen war mit alternativen Abfragen oder Hilfen nachweisbar vorhanden, wurde aber bei der normalen Abfrage verfehlt.
- Ein übertragener Repräsentationsschlüssel konnte 18 Prozent dieser Dark Memories wieder zugänglich machen, ohne die Gewichte des Empfängermodells zu verändern.

**Bedeutung für Domino und Amygdala-Speicherung:**

Die Arbeit zeigt funktional, dass Repräsentationen zwischen verschiedenen Modellen so übertragen werden können, dass das Empfängermodell damit auf eigenes, zuvor schlecht erreichbares Wissen zugreift. Das ist ein konkreter wissenschaftlicher Anschluss an die Idee, schwer erreichbare Informationen über alternative Zugangs- bzw. Ähnlichkeitsschlüssel wiederzufinden.

**Grenze des Befunds:** „Dark Memories“ sind keine nachgewiesenen gelöschten Dateien oder verwaisten Datensätze aus einem temporären Dateispeicher. Die Studie untersucht Fakten, die in Modellgewichten repräsentiert sind, aber durch die normale Abfrage nicht zuverlässig abgerufen werden. Ein direkter Nachweis für die Wiedergewinnung von Cache-Inhalten oder temporären Dateien liegt damit nicht vor.

Die Autoren verstehen die Ergebnisse als funktionale Evidenz für teilweise austauschbare Repräsentationen und als Hinweis auf eine mögliche gemeinsame, niedrigdimensionale Struktur. Ein universeller, vollständig gemeinsamer Wissensraum ist damit noch nicht abschließend bewiesen.

### 3.2 Sprachübergreifende Repräsentationen und Transfer

Ergänzende Facharbeiten belegen, dass sprachübergreifende interne Repräsentationen und Transfermechanismen bereits Gegenstand empirischer Forschung sind:

1. Tezuka und Inoue (EMNLP 2025), „The Transfer Neurons Hypothesis: An Underlying Mechanism for Language Latent Space Transitions in Multilingual LLMs“  
   https://aclanthology.org/2025.emnlp-main.1618/  
   Die Arbeit untersucht Neuronen, die Repräsentationen zwischen sprachspezifischen Räumen und einem gemeinsamen semantischen latenten Raum übertragen.

2. Fierro et al. (Findings of ACL 2025), „How Do Multilingual Language Models Remember Facts?“  
   https://aclanthology.org/2025.findings-acl.827/  
   Die Arbeit untersucht Faktenabruf in drei mehrsprachigen Modellen. Sie berichtet unter anderem, dass die Anreicherung der Subjekt-Repräsentation sprachunabhängig sein kann, während die Extraktion des Objekts sprachabhängige Aspekte aufweist.

3. Liu et al. (Findings of EMNLP 2025), „Tracing Multilingual Factual Knowledge Acquisition in Pretraining“  
   https://aclanthology.org/2025.findings-emnlp.113/  
   Die Arbeit untersucht sprachübergreifenden Wissenstransfer beim Faktenabruf und beschreibt unter anderem Transfer von Fakten aus englischen Gegenstücken in andere Sprachen.

**Einordnung:** Diese Arbeiten stützen die Annahme, dass semantische bzw. faktische Informationen nicht strikt an eine einzelne Oberflächensprache gebunden sein müssen. Sie beweisen nicht, dass jede beliebige Information zwischen beliebigen Sprachen oder Modellen verlustfrei übertragen werden kann. Plato’s Key selbst ist ein modellübergreifender Repräsentationstransfer-Versuch und nicht automatisch ein Nachweis für den von Gabriele ursprünglich geplanten sprachübergreifenden Domino-Versuchsaufbau.

## 4. Abgleich: ursprüngliche Domino-Idee und Forschungsbefunde

| Ursprünglicher Gedanke / Versuchsansatz | Externer Forschungsanschluss | Status der Übereinstimmung |
|---|---|---|
| Suche anhand von Ähnlichkeit statt nur Adresse oder Ablageort | Modellrepräsentationen können geometrisch ausgerichtet und funktional übertragen werden | Grundlegender Anschluss; Domino-Algorithmus dadurch nicht validiert |
| Beziehungen und passende Informationen über Modellgrenzen hinweg zugänglich machen | Plato’s Key überträgt interne Repräsentationen zwischen Modellen | Konkreter Funktionsnachweis für eine eng umrissene Form des modellübergreifenden Transfers |
| Schwer erreichbare oder nicht normal abrufbare Information wiederfinden | 18 Prozent der untersuchten Dark Memories wurden über einen übertragenen Schlüssel wieder zugänglich | Starker Anschluss an die Abrufidee; keine Gleichsetzung mit temporären Dateien oder gelöschten Daten |
| Sprachübergreifende Suche / ursprünglicher mehrsprachiger Versuchsaufbau | Forschung zu Transferneuronen, sprachübergreifendem Faktenabruf und Cross-Lingual Transfer | Forschungsrichtung unabhängig belegt; konkrete Domino-Versuche und Reichweite separat dokumentieren |
| Erst grob finden, je nach Anforderung genauer filtern | In den genannten Studien nicht als Domino-artiger, situationsabhängiger Schwellenfilter untersucht | Eigenständige Domino-Architekturhypothese |
| Unterschiedliche Präzisionsanforderungen (Socken 5/3 vs. 5/5) | Kein direkter Nachweis in den genannten Studien | Eigenständige Konzeptentscheidung; formale Definition und Tests offen |

## 5. Verhältnis zu den Speicherkomponenten

- **Kern/Delta:** vorgesehene Speicher- und Verdichtungsstruktur; nicht mit Domino gleichsetzen.
- **Cluster / Amygdala-Speicheridee:** Organisation bzw. Aktivierung von Wissen nach Relevanz, Beziehung und situativem Bedarf.
- **Domino:** intelligente Suche und Beziehungsfindung; kann Kandidaten über Ähnlichkeit auffinden und sie nach Situation und Anforderung filtern.
- **Modellübergreifende Repräsentationsübertragung:** möglicher zusätzlicher Zugangsweg, bei dem ein Modell eine passende interne Repräsentation eines anderen Modells nutzt.

Die Stanford-Ergebnisse könnten insbesondere für die Frage nützlich sein, wie ein Abrufschlüssel aus einer anderen Repräsentationsebene oder einem anderen Modell schwer erreichbares Wissen aktivieren kann. Ob und wie dies auf die geplante Amygdala-Speicherung übertragbar ist, bleibt eine Anschlussfrage und darf nicht als bereits implementiert dargestellt werden.

## 6. Status- und Herkunftstrennung

**Von Gabriele ursprünglich erdacht / konzipiert:**
- Domino als intelligentes Suchverfahren, nicht als Speicher.
- Ähnlichkeitsbasierte Suche nach passenden Informationen und Beziehungen, unabhängig von oberflächlichen Merkmalen wie Ablageort oder Farbe.
- Situationsabhängige Anforderungen an die Genauigkeit (Beispiel 5/3 und 5/5).
- Modell- und sprachübergreifender Versuchsansatz.
- Verbindung der Suchidee mit der Umlaufbahn- und Amygdala-Speicheridee.

**Extern publizierte Forschungsbefunde:**
- Modellübergreifender Transfer interner Repräsentationen (Plato’s Key).
- Wiederzugänglichmachen eines Teils der untersuchten Dark Memories.
- Sprachübergreifende semantische Repräsentationen und Transfermechanismen in separaten Facharbeiten.

**Noch nicht bewiesen / offen:**
- Dass Domino selbst diese Resultate bereits reproduziert.
- Dass die Stanford-Ergebnisse verwaiste Dateien, temporäre Speicher oder gelöschte Datensätze wiederherstellen.
- Dass die 5/3- und 5/5-Schwellen in einer konkreten Implementierung optimal oder allgemein gültig sind.
- Dass die Kombination von Domino, Cluster-/Amygdala-Speicherung und modellübergreifendem Repräsentationstransfer messbar Energie, Zeit oder Speicher spart.
- Dass ein universeller, sprach- und modellübergreifender Wissensraum vollständig existiert.

## 7. Vorläufige Architekturformulierung

**Domino sucht über Ähnlichkeit, erschließt Beziehungen und lässt die Situation den erforderlichen Grad der Übereinstimmung bestimmen.**

Die Suche darf Kandidaten mit abgestufter Ähnlichkeit liefern. Erst der konkrete Zweck bestimmt, wie streng die Feinfilterung sein muss. Ein Kandidat wird nicht allein durch Ähnlichkeit zur bestätigten Beziehung oder zur Handlungsfreigabe.

## 8. Quellen

- Cheng, Vivien; Liu, Jerry; Yau, Morris; Ré, Chris (2026-11-25): „Plato’s Key“, Stanford Hazy Research. https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key
- Tezuka, Hinata; Inoue, Naoya (2025): „The Transfer Neurons Hypothesis“. EMNLP 2025. https://aclanthology.org/2025.emnlp-main.1618/
- Fierro, Constanza et al. (2025): „How Do Multilingual Language Models Remember Facts?“ Findings of ACL 2025. https://aclanthology.org/2025.findings-acl.827/
- Liu, Yihong et al. (2025): „Tracing Multilingual Factual Knowledge Acquisition in Pretraining“. Findings of EMNLP 2025. https://aclanthology.org/2025.findings-emnlp.113/

**Dokumentationsregel:** Externe Befunde ergänzen die ursprünglichen Ideen, ersetzen oder vereinnahmen sie nicht. Wissenschaftlicher Anschluss, eigene Hypothese und eigene technische Validierung bleiben getrennt ausgewiesen.
