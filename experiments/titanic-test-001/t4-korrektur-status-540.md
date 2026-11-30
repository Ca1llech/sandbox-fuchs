# TITANIC-TEST-001 – Korrekturvermerk T4: die 540 verbleibenden Überlebenden

**Korrekturdatum:** 30.11.2026  
**Betroffene Quelle:** T4, *The San Francisco Call*, 17.04.1912, S. 1  
**Anlass:** erneute Prüfung des OCR-Texts und der Formulierung im Artikel  
**Status:** Interpretation korrigiert; historische Zahlen weiterhin nicht unabhängig verifiziert

## 1. Was wir zuvor falsch bzw. zu grob gespeichert hatten

In mehreren Vorversuchsdateien hatten wir die 540 verbleibenden Personen pauschal als „geschätzt“ oder „angenommen“ bezeichnet. Das gibt die Formulierung des Artikels nicht korrekt wieder.

## 2. Was T4 tatsächlich unterscheidet

Der Artikel berichtet:
- Die *Carpathia* sei mit 868 Geretteten auf dem Weg nach New York.
- Eine Liste erfasse 328 Überlebende: 79 Männer, 233 Frauen und 16 Kinder.
- Anschließend bezeichnet der Artikel die verbleibenden 540 ausdrücklich als **„remaining 540 known survivors“**.
- Diese 540 werden in der betreffenden Passage nicht einzeln aufgelistet.
- Geschätzt wird danach ihre wahrscheinliche Zusammensetzung. Der Artikel vermutet unter anderem, dass höchstens 10 Prozent der verbleibenden 540 zum Bemannen der Boote benötigt worden seien, und leitet daraus weitere Annahmen ab.

## 3. Korrekte Trennung der Informationsebenen

| Information | Was die Quelle sagt | Status in unserem Versuch |
|---|---|---|
| 868 Gerettete | Gesamtangabe für die Menschen an Bord der *Carpathia* | zeitgenössische Quellenangabe; hier nicht unabhängig verifiziert |
| 328 Überlebende | in einer Liste aufgeschlüsselte Personen | konkrete Listenangabe im Artikel; hier nicht unabhängig verifiziert |
| 79 Männer, 233 Frauen, 16 Kinder | Zusammensetzung der 328er-Liste | konkrete Aufschlüsselung im Artikel |
| verbleibende 540 | ausdrücklich als „known survivors“ bezeichnet | Quellenbehauptung; in dieser Passage nicht einzeln aufgelistet und hier nicht unabhängig verifiziert |
| wahrscheinliche Zusammensetzung der 540 | aus Annahmen über die zum Bemannen der Boote benötigten Personen abgeleitet | Schätzung / Schlussfolgerung des Artikels |

## 4. Was die Rechnung leistet und was nicht

328 + 540 = 868.

Die Rechnung zeigt, dass die beiden Teilangaben intern zur genannten Gesamtzahl passen. Sie ist eine arithmetische Beziehung innerhalb desselben Zeitungsartikels. Sie bestätigt weder unabhängig die 328 noch die 540 oder die 868 als historische Endzahlen.

Wichtig ist die Trennung:
- **Nicht korrekt:** „Die 540 selbst waren laut Artikel nur geschätzt.“
- **Korrekt:** „Der Artikel bezeichnet die verbleibenden 540 als bekannte Überlebende; ihre wahrscheinliche Zusammensetzung wird geschätzt.“
- **Ebenfalls wichtig:** Wir dürfen die Formulierung „known survivors“ nicht ohne externe Prüfung in eine von uns unabhängig bestätigte historische Tatsache umwandeln.

## 5. Auswirkung auf die Architekturprüfung

Dieser Fehler zeigt eine konkrete Gefahr bei Verdichtung und Übergabe: Eine Unsicherheitsmarkierung kann von ihrer ursprünglichen Bezugsgröße abrutschen. Aus „Zusammensetzung geschätzt“ wurde in unserer Zusammenfassung „Personenzahl geschätzt“.

Daraus folgt eine zusätzliche Schutzregel für alle Modi und Domino:

**Unsicherheit muss an genau dem Aussagebestandteil hängen, auf den sie sich bezieht.**  
Zahl, Bezugsgruppe, Quellenformulierung, Listenstatus und Schätzung der Zusammensetzung sind getrennte Felder. Eine Schätzung darf nicht auf benachbarte Angaben übertragen werden.

M1 muss die ursprüngliche Formulierung und ihren Kontext erhalten. M2 muss die Unsicherheit dem richtigen Feld zuordnen. M3 darf bei der Auswahl diese Zuordnung nicht verlieren. M4 muss die Korrektur als Änderung der Interpretation dokumentieren, nicht als Änderung der historischen Quelle. Domino darf die arithmetische Beziehung ergänzen, aber weder Quellenbehauptungen verifizieren noch Unsicherheit verschieben.

## 6. Betroffene Dateien

Die folgenden Vorversuchsdateien wurden mit dieser Unterscheidung nachgeführt:
- `vorversuch-datenbasis-t2-t4.md`
- `speicher-A-vorversuch.md`
- `speicher-B-vorversuch.md`
- `vorversuch-auswertung-t2-t4.md`
- `domino-vorversuch-t2-t4.md`
- `ergaenzungstest-01-vier-modi-t2-t4.md`
- `ergaenzungstest-02-uebergabe-m3-m2-m1-m4.md`

Die früheren Fassungen sind über die Git-Historie nachvollziehbar. Diese Korrektur wird nicht stillschweigend vorgenommen.

## 7. Konsequenz für den nächsten Durchlauf

Vor dem Einbeziehen von T5 wird der korrigierte T4-Datenstand als neue Ausgangsbasis verwendet. M4 erhält einen expliziten Korrekturtrigger: erneute Prüfung der Originalquelle kann eine bisherige Interpretation ändern, ohne den ursprünglichen Quelleninhalt zu überschreiben.

**Lernpunkt:** Nicht nur Fakten können falsch übertragen werden. Auch der Geltungsbereich einer Unsicherheit kann beim Speichern, Filtern oder Zusammenführen verrutschen.
