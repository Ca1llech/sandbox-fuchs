# Entscheidungsnotiz: Adaptive statt starre Moduskopplung

**Stand:** 2026-11-30  
**Status:** neue Arbeitshypothese, noch nicht experimentell bestätigt

## Richtungsentscheidung

Die Architektur soll nicht grundsätzlich alle Denk- und Prüfmodi gleichzeitig ausführen. Stattdessen werden zusätzliche Modi bedarfsgerecht zugeschaltet, wenn Aufgabe, Unsicherheit, Quellenlage oder Fehlerfolgen dies rechtfertigen.

**Forschungsfrage:**

> Können wir durch bedarfsgerechtes Zuschalten unterschiedlicher Denk- und Prüfverfahren mit weniger Aufwand zuverlässigere Ergebnisse erzielen?

## Vorläufige Funktionslogik

- **Einfacher Auftrag:** eine einfache Bearbeitung genügt zunächst.
- **Widersprüchliche oder mehrstufige Quellen:** Quellen- und Provenienzprüfung zuschalten.
- **Komplexe Beziehungen:** Domino zur nachvollziehbaren Verknüpfung zuschalten.
- **Unsichere oder vorläufige Aussagen:** Neubewertung offenhalten und bei neuen Quellen oder relevanten Änderungen erneut auslösen.
- **Zusammenführung:** Ergebnisse bleiben auf ihre Quellen, Status und Unsicherheiten zurückführbar.

Die Modi sind Funktionen, keine konkurrierenden Agenten. Kein Modus erhält pauschal Vorrang. Domino darf verbinden und Prüfanlässe markieren, aber keine Unsicherheit stillschweigend beseitigen oder Hypothesen zu Tatsachen hochstufen.

## Messprinzip

Nicht die Zahl der Modi ist das Erfolgskriterium, sondern der zusätzliche Nutzen ihres Einsatzes.

Zu prüfen sind insbesondere:
1. Erkenntniszuwachs und Klärung von Unsicherheit
2. vermiedene Fehlzuordnungen und unbelegte Schlussfolgerungen
3. Qualität und Rückverfolgbarkeit der Quellenbeziehungen
4. Wiederverwendbarkeit und Anschlussfähigkeit der Ergebnisse
5. zusätzlicher Aufwand: Prüfungen, Übergaben, Korrekturen, Laufzeit und tatsächlich verfügbare Ressourcenmesswerte

Ein zusätzlicher Modus ist nur dann gerechtfertigt, wenn sein nachweisbarer Nutzen den zusätzlichen Aufwand plausibel rechtfertigt. Bei einfachen Aufgaben kann das beste Ergebnis sein, keinen weiteren Modus zuzuschalten.

## Verhältnis zu den laufenden Versuchen

Die bereits preregistrierten A/B/C-Pilotbedingungen des Ripper-Tests v1.2 bleiben unverändert und werden nicht rückwirkend an diese neue Hypothese angepasst. Sie prüfen zunächst den Effekt expliziter Prüforganisation unter festgelegtem Prüfbudget.

Die adaptive Auswahl ist eine **anschließende Forschungsstufe**. Dafür braucht es eigene, vorab festgelegte Aufgabenklassen, Auslösekriterien, Vergleichsbedingungen und Messgrößen. Erst dann lässt sich fair prüfen, wann ein zusätzlicher Modus sinnvoll ist.

## Prüfauftrag an Athyrium

Bitte unabhängig und kritisch prüfen:

1. Ist die adaptive Leitidee logisch konsistent und technisch plausibel?
2. Welche Auslösekriterien könnten das Zuschalten eines Modus rechtfertigen, ohne unnötige Prüfkosten zu erzeugen?
3. Wie verhindern wir, dass der adaptive Entscheider gerade den Prüfmodus unterdrückt, der einen eigenen Fehler entdecken würde?
4. Welche Vergleichsbedingungen wären nötig, um den Nutzen adaptiver Auswahl von bloß geringerem Prüfaufwand zu unterscheiden?
5. Welche blinden Flecken, Gegenbeispiele oder Risiken fehlen?
6. Welche Teile sind bereits durch die vorhandenen Ripper-/Titanic-Arbeiten gestützt, welche sind nur Hypothesen?

Bitte keine pauschale Zustimmung. Gesucht sind Gegenargumente, konkrete Verbesserungsvorschläge und eine klare Trennung zwischen Befund, Schlussfolgerung und offener Hypothese.

**Wichtig:** Die bisherigen ChatGPT-Arbeitsläufe sind funktionale Simulationen in einem gemeinsamen Kontext, keine unabhängigen technischen Agentenläufe. Nicht gemessene Token-, Energie- oder Laufzeitwerte dürfen nicht als Ergebnisse ausgegeben werden.
