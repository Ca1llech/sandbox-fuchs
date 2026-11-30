# Testumgebung und Messplan – ARCHITECTURE-EFFICIENCY-001

**Status:** Spezifikation für einen späteren kontrollierten Test; nicht als bereits durchgeführter Test zu verstehen.  
**Zweck:** Festlegen, welche Systeme, Daten, Kontrollen und Messinstrumente für einen reproduzierbaren Vergleich benötigt werden.

## 1. Prüfziel

Zu prüfen ist:

> Kann eine andere Organisation des Denkens mit weniger Aufwand zu zuverlässigeren Ergebnissen kommen?

Die Architektur ist nur dann vorteilhaft, wenn sie gegenüber geeigneten Kontrollen entweder
- bei vergleichbarem Aufwand zuverlässigere Ergebnisse liefert,
- dieselbe Zuverlässigkeit mit geringerem Gesamtaufwand erreicht,
- oder einen zusätzlichen Qualitätsgewinn erzielt, dessen Mehrkosten transparent und sachlich gerechtfertigt sind.

„Energie“ ist dabei eine eigene Messgröße und darf nicht aus Antwortlänge, Tokenzahl oder Laufzeit allein abgeleitet werden.

## 2. Drei Teststufen

Die Stufen dürfen nicht vermischt werden. Jede beantwortet andere Fragen.

### Stufe 0 – Chat-/manuelle Simulation

**Was sie prüft:** Ob die Rollen und Übergaben logisch formulierbar und im Gespräch praktisch nutzbar sind.

**Verfügbare Messwerte:** sichtbare Such-/Toolaktionen, Zahl der dokumentierten Prüfschritte, Übergaben, Korrekturen, Wortumfänge, manuell erfasste Nutzer- und Bearbeitungszeit, soweit zuverlässig.

**Nicht verfügbar:** vollständige interne Tokens, GPU-/CPU-Zeit, Stromverbrauch, Serverauslastung und verborgene Inferenzkosten.

**Aussagekraft:** explorativ. Keine Aussage über echte Multi-Agenten-Leistung oder Energieeinsparung.

### Stufe 1 – Kontrollierter API-Test in getrennten Sitzungen

**Benötigt:**
- Zugang zu einem Modell/API, die getrennte, zustandsfreie Sitzungen ermöglicht,
- festgehaltene Modellkennung und Version,
- feste System- und Aufgabenprompts,
- identische Werkzeuge und Berechtigungen für alle Testarme,
- maschinenlesbare Nutzungsprotokolle, insbesondere Input-/Output-Tokens und Tool-Aufrufe,
- ein Orchestrator oder Skript, das Reihenfolge, Eingaben, Zeitstempel und Ausgaben protokolliert.

**Was sie zusätzlich prüft:** Ob die Architektur unter kontrollierten Bedingungen die Fehlerqualität und den messbaren Ressourcenbedarf verändert.

**Wichtig:** Tokenverbrauch ist ein Ressourcenproxy, keine direkte Strommessung. API-Angaben zu Tokens oder Kosten sind exakt als solche zu bezeichnen.

### Stufe 2 – Lokal instrumentierter Test

**Benötigt:**
- lokal betreibbares Modell bzw. identische lokale Modellinstanz für alle Varianten,
- festgehaltene Hardware: CPU, GPU, RAM, Speicher, Netzteil und Gerät,
- festgehaltene Software: Betriebssystem, Treiber, Laufzeit, Modellversion, Quantisierung und Inferenzparameter,
- Messung der Leistungsaufnahme über geeignete Hardwaretelemetrie oder externen Leistungsmesser,
- Messung der Laufzeit und der belegten Speicherressourcen,
- identische Kühlung, Stromversorgung und möglichst vergleichbare Ausgangstemperatur.

**Messgrößen:**
- Energie pro vollständigem Lauf in Wh oder Joule,
- mittlere und maximale Leistungsaufnahme,
- Laufzeit,
- CPU-/GPU-Auslastung und Speicherauslastung,
- Tokens und Tokenrate, soweit verfügbar,
- persistenter Speicherbedarf und zusätzlich erzeugte Daten.

**Messgrenze:** Bei GPU-Telemetrie muss angegeben werden, ob nur die GPU oder das Gesamtsystem gemessen wird. Ein Messgerät an der Steckdose erfasst das Gesamtsystem besser, aber nicht die anteilige Energie von Netzwerk, Rechenzentrum oder Modelltraining.

### Stufe 3 – Produktionsnahe Systemprüfung

**Zusätzlich erforderlich:**
- mehrere getrennte Agenten/Prozesse oder Dienste,
- explizite Kommunikations- und Speicherarchitektur,
- Logging von Nachrichten, Retries, Wartezeiten, Netzwerkverkehr und Fehlern,
- Messung des persistenten Speichers, der Vektor-/Indexabfragen und der Datenbankzugriffe,
- getrennte Messung von Orchestrierung, Modellaufrufen und Speicherzugriffen,
- Sicherheits- und Berechtigungsprüfung.

Erst diese Stufe kann belastbarer zeigen, wie sich echte technische Modulkopplung im Betrieb verhält. Sie ist nicht durch eine Rollen-Simulation in einem einzelnen Chat ersetzt.

## 3. Gemeinsame Testumgebung

Für alle Arme müssen konstant gehalten oder protokolliert werden:

| Bereich | Festzuhaltende Angaben |
|---|---|
| Modell | Anbieter, Modellname, exakte Version/Snapshot, Kontextfenster |
| Parameter | Temperatur, Top-p, Seed falls unterstützt, Maximaloutput |
| Prompts | vollständige System-, Rollen- und Aufgabenprompts mit Versionsnummer |
| Werkzeuge | verfügbare Such-, Datei-, Rechner- und sonstige Tools; Berechtigungen |
| Daten | eingefrorener Korpus, Dateiversionen, Quellen-IDs, Prüfsummen |
| Laufzeit | Plattform, Region soweit bekannt, Datum/Uhrzeit, Sitzungskennung |
| Speicher | Startzustand, gespeicherte Inhalte, Indexzustand, Cache-Regeln |
| Netzwerk | externe Suche erlaubt/verboten, identische Zugriffsbedingungen |
| Protokollierung | Rohinput, Rohoutput, Toolaufrufe, Zeitstempel, Fehler, Korrekturen |

Wenn ein Parameter nicht kontrolliert werden kann, wird er als Störfaktor eingetragen. Nicht kontrollierbare Plattformänderungen können einen Lauf unvergleichbar machen.

## 4. Vergleichsarme

- **A – Einzelbearbeitung:** eine zusammenhängende Bearbeitung ohne explizite Rollenaufteilung.
- **B – gleiche Prüfbudget-Kontrolle:** dieselbe Zahl bzw. dasselbe vorab definierte Prüfbudget wie C, aber ohne benannte Modusrollen und deren Übergaberegeln.
- **C – funktionale Kopplung:** M1 Vollkontext, M2 Kern-Delta, M3 adaptive Auswahl, M4 erneute Bewertung und Domino-Beziehungsprüfung.

Die Kontrollvariante B ist wesentlich: Sie hilft zu erkennen, ob C tatsächlich von der Organisationsstruktur profitiert oder nur von mehr Prüfarbeit.

Alle Arme erhalten denselben Quellenkorpus, dieselben Fragen, dieselben Werkzeugrechte und dieselbe Referenz-Checkliste. Das erlaubte Prüfbudget wird vor dem Lauf festgelegt. Abweichungen werden protokolliert und nicht nachträglich kaschiert.

## 5. Korpus und Referenzstandard

### Auswahl
Der Korpus soll mehrere Aufgabentypen abdecken:
1. Quellenkritik und zeitliche Einordnung,
2. Personen- und Namensabgleich,
3. widersprüchliche Angaben,
4. inkrementelle Aktualisierung durch eine neue Quelle,
5. spätere Wiederaufnahme einer früheren Aufgabe ohne vollständige Rekonstruktion.

Der Titanic- und Ripper-Korpus können Pilotmaterial liefern. Für einen belastbaren allgemeinen Schluss reicht ein einzelner historischer Fall nicht.

### Einfrieren
Vor dem Test werden gespeichert:
- Originaldatei bzw. zugängliche Fassung,
- bibliografische Angaben,
- Abrufdatum,
- stabile URL oder Archivsignatur,
- SHA-256-Prüfsumme der lokalen Datei,
- Transkriptions-/OCR-Status,
- bekannte Abhängigkeiten zwischen Quellen,
- Ausschlussgründe und offene Stellen.

### Referenzstandard
Eine Referenz-Checkliste wird vor den Modellläufen von mindestens zwei menschlichen Prüfern unabhängig erstellt und anschließend abgeglichen. Uneinigkeit bleibt als strittiger Referenzpunkt sichtbar. Ein Modell darf nicht seine eigene Antwort als Goldstandard bewerten.

## 6. Ablauf eines kontrollierten Laufs

1. Testkorpus, Fragen, Prompts, Modellversion und Messregeln einfrieren.
2. Startzustand aller Speicher und Sitzungen zurücksetzen bzw. dokumentieren.
3. Reihenfolge der Arme randomisieren oder über Wiederholungen ausbalancieren.
4. Jeden Arm in einer getrennten Sitzung ausführen.
5. Rohantworten und vollständige Tool-/Nutzungslogs sichern.
6. Ergebnisse ohne Kenntnis des Arms anhand der Referenz-Checkliste bewerten, soweit praktisch möglich.
7. Aufwand und Ressourcenverbrauch aus den Logs berechnen.
8. Abweichungen, Ausfälle, fehlende Messwerte und manuelle Eingriffe dokumentieren.
9. Erst nach Abschluss der Einzelbewertungen die Arme vergleichen.

### Wiederholungen
Ein einzelner Lauf reicht nicht. Zunächst wird ein Pilot genutzt, um Streuung und Messbarkeit festzustellen. Danach wird die nötige Wiederholungszahl anhand der beobachteten Varianz und einer vorab festgelegten kleinsten relevanten Effektgröße geplant. Wenn keine ausreichende Stichprobe erreichbar ist, bleibt das Ergebnis explorativ.

## 7. Qualitätsmessung

Jeder Output wird auf dieselben Kategorien geprüft:

- korrekte Tatsachenbehauptungen,
- ausgelassene, aber relevante Referenzinformationen,
- unbelegte Behauptungen,
- falsche Personen-/Ereignis-/Quellenverknüpfungen,
- falsche oder überdehnte Quellenzuschreibungen,
- korrekte Behandlung von Widersprüchen,
- Unsicherheitskalibrierung,
- Korrektheit nach Einfügung einer neuen Quelle,
- Wiederherstellbarkeit der Belegkette.

### Fehlergewichtung
Fehler werden nicht nur gezählt, sondern nach Schwere getrennt:
- **kritisch:** erfundene Belege, falsche Identifizierung, unberechtigte Schuld-/Entlastungsbehauptung, gravierende Quellenverfälschung;
- **wesentlich:** falsche Zuordnung, übersehener Widerspruch, unzulässige Verallgemeinerung;
- **gering:** unpräzise Formulierung ohne wesentliche Bedeutungsänderung.

Zusätzlich werden Präzision, Referenzabdeckung und Rückverfolgbarkeit separat ausgewiesen. Eine einzige Gesamtnote darf kritische Fehler nicht verdecken.

## 8. Aufwands- und Ressourcenmessung

### Direkter Arbeitsaufwand
- Modellaufrufe,
- Tool-/Suchaktionen,
- Zahl der Übergaben,
- Korrekturschleifen,
- Wiederholungs- und Rekonstruktionsschritte,
- menschliche Eingriffe und Prüfzeit,
- Gesamtwandzeit vom Start bis zum fertigen Ergebnis.

### Rechnerressourcen
Nur soweit die jeweilige Teststufe sie tatsächlich bereitstellt:
- Input- und Output-Tokens,
- Zahl und Dauer der Modellaufrufe,
- CPU-/GPU-Zeit,
- Peak-RAM/VRAM,
- Energieverbrauch in Wh/J,
- Netzwerkverkehr,
- Datenbank-/Indexzugriffe,
- persistenter Speicher und Duplikatvolumen.

### Kosten
- tatsächliche API-Abrechnung oder nachvollziehbarer Preis pro Einheit,
- Cloud-/Serverkosten,
- Hardwarebetriebskosten,
- menschliche Prüfzeit als separat ausgewiesene Arbeitskosten,
- Speicher- und Netzwerkgebühren.

Keine Kosten werden erfunden oder aus nicht vergleichbaren Kennzahlen geschätzt. Preislisten, Rechnungsdaten und Messzeitraum werden mit Versionsdatum dokumentiert.

## 9. Kosten-Nutzen-Auswertung

Berichtet werden mindestens:

1. Qualitätsdifferenz C minus A.
2. Qualitätsdifferenz C minus B.
3. Aufwanddifferenz C minus A.
4. Aufwanddifferenz C minus B.
5. Ressourcen- und Kostenprofil jedes Arms.
6. kritische Fehler je Arm.
7. Qualitätsgewinn pro zusätzlichem Aufwand, wenn Nenner und Messgröße belastbar sind.
8. Folgeaufwand bei späteren Anschlussfragen.

Ein Kosten-Nutzen-Verhältnis wird nur für klar definierte Größen berechnet. Beispiel: zusätzliche Minuten pro vermiedenem wesentlichen Fehler oder zusätzliche Wh pro zusätzlichem korrekt rückverfolgbaren Referenzpunkt. Solche Kennzahlen sind ergänzend, nicht als universeller Intelligenz- oder Eizeweit-Wert zu interpretieren.

Ein Effizienzgewinn liegt nicht vor, wenn C zwar mehr richtige Fakten liefert, dafür aber unverhältnismäßig mehr Rechen- oder menschliche Arbeit benötigt, sofern dieser Mehrwert nicht ausdrücklich als lohnend begründet wird.

## 10. Datenstruktur des Messprotokolls

Jeder Lauf erhält einen unveränderlichen Datensatz mit mindestens:

- Experiment-ID, Lauf-ID, Arm A/B/C,
- Korpusversion und Prüfsummen,
- Modell-/Software-/Hardwareversion,
- Promptversion,
- Start- und Endzeit,
- Rohantwort und Logreferenz,
- Modellaufrufe und Toolaktionen,
- Tokenwerte und Kostenwerte, falls verfügbar,
- Qualitätsbewertung pro Referenzpunkt,
- Fehlerliste mit Schweregrad,
- menschliche Prüfzeit,
- Ressourcenwerte und Messgerät,
- Abweichungen und fehlende Werte,
- Prüfer und Bewertungsdatum.

Rohdaten werden nicht überschrieben. Korrekturen erhalten neue Versionen mit Änderungsgrund und Bezug auf den vorherigen Datensatz.

## 11. Logische Gültigkeitsprüfungen

Ein Vergleich wird als eingeschränkt oder ungültig markiert, wenn:
- die Arme unterschiedliche Quellen oder Fragen erhalten,
- ein Arm mehr Prüfbudget erhält als vorgesehen,
- Ergebnisse zwischen getrennten Armen durchsickern,
- Modell- oder Promptversionen unbemerkt wechseln,
- die Referenzbewertung nach Kenntnis der Ergebnisse angepasst wird,
- abhängige Quellen als unabhängige Bestätigung gezählt werden,
- Messwerte verschiedener Systemgrenzen miteinander verglichen werden,
- fehlende Messwerte als Null behandelt werden.

## 12. Was mit unserer derzeitigen Chat-Umgebung möglich ist

In der aktuellen Unterhaltung können wir:
- Quellen und Aufgaben einfrieren,
- die drei Arbeitsweisen als getrennte Protokolle simulieren,
- sichtbare Recherche- und Toolaktionen zählen,
- Schritte, Übergaben, Korrekturen und Wiederholungen dokumentieren,
- Antwortumfang und Quellenrückverfolgbarkeit vergleichen,
- eine menschliche Referenzprüfung vorbereiten.

Wir können hier nicht zuverlässig:
- unabhängige technische Agenten starten,
- interne Token- und GPU-Nutzung vollständig auslesen,
- Stromverbrauch oder anteilige Rechenzentrumskosten messen,
- versteckte Server- und Netzwerkressourcen erfassen,
- einen verblindeten Test garantieren, wenn die Ausführung im selben fortlaufenden Gespräch erfolgt.

Deshalb ist die aktuelle Umgebung geeignet, das Protokoll und die Hypothesen zu entwickeln, aber nicht, einen echten Energieeffizienz-Nachweis zu liefern.

## 13. Mindestbedingungen für eine belastbare Aussage

Eine Aussage wie „die gekoppelte Architektur ist effizienter“ ist erst zulässig, wenn:
- gleiche Aufgaben und Quellen verwendet wurden,
- die Prüfbudgets vergleichbar waren,
- mehrere Wiederholungen vorliegen,
- Fehler unabhängig und möglichst verblindet bewertet wurden,
- Ressourcen und Kosten auf derselben Systemgrenze gemessen wurden,
- die Ergebnisse auch bei Folgeaufgaben Bestand haben,
- Unsicherheiten und Gegenbefunde veröffentlicht werden.

**Schlussregel:** Keine Effizienzbehauptung ohne Messung. Keine Qualitätsbehauptung ohne Referenzprüfung. Keine technische Unabhängigkeit behaupten, wenn nur Rollen simuliert wurden.
