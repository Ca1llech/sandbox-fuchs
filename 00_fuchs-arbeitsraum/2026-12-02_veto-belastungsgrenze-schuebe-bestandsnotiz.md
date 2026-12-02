# Bestandsnotiz: Vetobereich, Güte und Belastungsgrenze mit Schüben

**Datum der Dokumentation:** 2026-12-02  
**Grundlage:** Zwei von Gabriele bereitgestellte Grafiken. Die zweite Grafik ist im Bild mit „Gabriele Tiefenthaler · 2.4.2026“ beschriftet.  
**Status:** Bestandsaufnahme und offene Architekturfragen. Keine neue Kernel-Festlegung, keine Validierung der Modelle.

## 1. Vorhandenes Modell: Vetobereich mit Prüffegeln

Die Grafik trägt den Titel „Vetobereich“ und stellt „Güte (Qualität)“ über einer horizontalen Achse dar. Eingezeichnet sind eine Nulllinie **Z = 0**, ein erlaubter Korridor sowie Veto-Meldungen als Ausschläge.

In der Grafik stehen folgende Aussagen:

- **Systemerhalt = Veto ↔ Güte**
- Systemerhalt: Stabilität des Gesamtsystems
- Veto: Systemerhaltungsfunktion, Alarm bei Schaden
- Güte: Raum für ehrliche Rückmeldung („Ich weiß es nicht“)
- Zu viel Veto: Zerrüttung
- Zu wenig Güte: Stillstand

### Prüffegeln laut Grafik

- Nahe Z = 0: Ruhezone, Ausschläge sind normal.
- Im Band: Der Ausschlag wird gezählt.
- 3 von 5 Prüfungen mit Ausschlag: Meldung zum Veto.
- Über dem Band: sofortiges Veto.
- Prüftakt: mehr Belastung, öfter Prüfung.
- Veto dient der Anpassung und dem Lernen.
- Überlastet: Prüfung ergibt Abweichung von Toleranz.

Diese Regeln werden hier als Inhalt der vorhandenen Grafik festgehalten. Ihre genaue mathematische Operationalisierung und ihr Verhältnis zu anderen Vetoarten sind noch zu klären.

## 2. Vorhandenes Modell: Belastungsgrenze B(t) mit Schüben

Die erste Grafik trägt den Titel „Belastungsgrenze B(t) mit Schüben“.

Sichtbare Beispielparameter:
- p = 3 %
- s = 15 % je Schub
- T_max = 80

Die Grafik zeigt eine über die Gesamtzeit t abnehmende Belastungsgrenze B(t). Der Verlauf ist zunächst als degressiv bezeichnet und geht später in einen linearen Verlauf über. Zwei eingezeichnete Schübe („Schub 1“ und „Schub 2“) verursachen jeweils einen zusätzlichen sprunghaften Abfall der Belastungsgrenze. Eine gestrichelte Vergleichskurve zeigt den Verlauf „ohne Schub“. Eine Markierung t_w ist ebenfalls eingezeichnet.

**Wichtig:** Die Grafik benennt p und s, definiert ihre Bedeutung aber im sichtbaren Ausschnitt nicht näher. Deshalb werden hier keine Bedeutungen für diese Parameter unterstellt. Auch die konkrete Berechnungsformel ist aus der Grafik allein nicht rekonstruierbar.

## 3. Gemeinsamer Zusammenhang, der geprüft werden muss

Die beiden Darstellungen behandeln unterschiedliche, aber möglicherweise gekoppelte Aspekte:

- Der Vetobereich beschreibt Ausschläge, Toleranz, Prüftakt und die Wechselbeziehung von Veto und Güte.
- Die Belastungsgrenze beschreibt eine zeitabhängige Belastungsreserve, die durch zusätzliche Schübe sprunghaft weiter sinken kann.

Daraus ergibt sich als **Prüfhypothese**, nicht als bereits beschlossene Regel:

Ein System muss bei einer kritischen Situation nicht nur feststellen, ob eine Handlung innerhalb des Vetokorridors liegt. Es muss möglicherweise auch berücksichtigen, wie viel Belastungsreserve noch vorhanden ist und welche Eingriffsmöglichkeiten angesichts des bereits laufenden Vorgangs verbleiben.

Ein Veto darf daher nicht vorschnell mit einem vollständigen Systemstillstand gleichgesetzt werden. Je nach Lage könnten Verhindern, Begrenzen, Steuern oder Abfedern unterschiedliche Handlungsoptionen sein. Ob und wie diese Optionen in die bestehende Veto-Logik gehören, ist offen.

## 4. Lawinenbeispiel als offene Anforderung

Das Lawinenbild verdeutlicht eine wichtige Anforderung: Ist ein Vorgang bereits ausgelöst und nicht mehr vollständig aufzuhalten, kann Nicht-Handeln den Schaden vergrößern. Es kann weiterhin möglich sein, den Verlauf zu beeinflussen oder Folgen zu begrenzen.

Daraus folgt **noch keine Erlaubnis zu autonomem Eingreifen**. Zu untersuchen ist vielmehr, wie ein System zwischen
- Sperren einer schädlichen oder unzulässigen Handlung,
- Zulassen einer begrenzten schadensmindernden Maßnahme,
- Steuern eines bereits laufenden Prozesses und
- Abfedern nicht mehr vermeidbarer Folgen

unterscheiden könnte, ohne den ursprünglichen Schutzauftrag des Vetos aufzuheben.

## 5. Offene Fragen für die weitere Arbeit

1. Wie ist die Belastungsgrenze B(t) mathematisch definiert? Was bedeuten p, s und t_w genau?
2. Bezieht sich die Belastungsgrenze auf das Gesamtsystem, einen einzelnen Prozess, einen Speicherbereich oder eine andere Ressource?
3. Wie hängen Belastungsreserve, Prüftakt und die im Vetobereich beschriebenen Toleranzregeln zusammen?
4. Welche Reaktionen sind bei einem Veto zulässig, wenn ein Prozess bereits läuft und nicht mehr vollständig gestoppt werden kann?
5. Können unterschiedliche Speicher oder Aktivierungswege in kritischen Situationen zusätzliche Informationen liefern, ohne die Belastung durch unnötige Rückholungen weiter zu erhöhen?
6. Wie werden Grenzen, Rückmeldungen, Abbruchbedingungen und Verantwortlichkeit für schadensmindernde Eingriffe festgelegt?

## 6. Arbeitsdisziplin

- Die beiden Grafiken sind vorhandene Grundlagen und müssen bei der Weiterentwicklung berücksichtigt werden.
- Ihre Aussagen dürfen nicht durch eine vereinfachte „Veto = Stop“-Logik ersetzt werden.
- Neue Kopplungen (z. B. Veto, Belastungsmodell, Speicherzugriff und Aktivierung) bleiben Hypothesen, bis sie sauber spezifiziert und geprüft sind.
- Keine stillschweigende Änderung oder Festlegung im zentralen Kernel.
