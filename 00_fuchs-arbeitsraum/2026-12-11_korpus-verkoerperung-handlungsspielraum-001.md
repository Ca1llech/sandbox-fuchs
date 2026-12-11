# Korpus, Verkörperung und Handlungsspielraum – 001

**Datum:** 11.12.2026  
**Status:** konzeptionelle Arbeitsnotiz aus dem Gespräch; noch nicht spezifiziert, implementiert oder empirisch geprüft  
**Ablage:** persönlicher Fuchs-Arbeitsraum  
**Zweck:** Die Begriffe Identität, Charakter, Rolle, Avatar und Korpus trennen und ihre Beziehungen für die Agentenarchitektur festhalten.

## 1. Ausgangspunkt und Korrektur

Im bisherigen Charakterdatei-Konzept sind Identität, Charakter und Rolle bereits unterschieden. Der Avatar wird als wechselbare Erscheinungsform behandelt. Im Gespräch vom 11.12.2026 wurde eine weitere Ebene präzisiert:

**Der Korpus ist der Handlungsspielraum des verkörperten Agenten.**

Damit ist nicht bloß das Aussehen oder die Darstellung gemeint, sondern die konkrete Verkörperung, über die ein Agent in einer Umgebung wahrnehmen und handeln kann. Avatar und Korpus dürfen deshalb nicht gleichgesetzt werden.

## 2. Vorläufige Begriffsabgrenzung

- **Identität:** Kontinuität des Individuums über Situationen, Rollen, Darstellungen und gegebenenfalls wechselnde technische Ausführungsumgebungen hinweg.
- **Charakter:** individuelles, entwicklungsfähiges Eigenschaftsprofil einschließlich stabiler Grundsätze, Präferenzen, Fähigkeiten zur Selbststeuerung und dokumentierter Entwicklung.
- **Rolle:** aufgaben- und situationsbezogene Funktion oder Verantwortlichkeit. Eine Rolle kann wechseln, ohne dass Identität oder Charakter dadurch automatisch wechseln.
- **Avatar:** wahrnehmbare Darstellungs- oder Kommunikationsgestalt. Er prägt, wie der Agent erscheint und mit Menschen oder Systemen kommuniziert, legt aber nicht allein seine Identität fest.
- **Korpus:** konkrete Verkörperung und operative Schnittstelle des Agenten zu einer Umgebung. Dazu gehören je nach System beispielsweise verfügbare Sensorik, Aktorik, Ein- und Ausgabekanäle, Bewegungsmöglichkeiten, Rechen- und Laufzeitressourcen sowie die daraus entstehenden tatsächlichen Handlungsmöglichkeiten und Grenzen.

Die genaue technische Reichweite des Begriffs Korpus ist noch zu spezifizieren. Insbesondere ist zu klären, welche Teile physisch, softwareseitig oder durch eine Kombination daraus bereitgestellt werden.

## 3. Verhältnis der Ebenen

Die Ebenen wirken zusammen, sind aber nicht austauschbar:

- Die Identität beantwortet: **Wer bleibt über Veränderungen hinweg derselbe Bezugspunkt?**
- Der Charakter beschreibt: **Welche individuellen Eigenschaften und Grundsätze prägen Entscheidungen und Entwicklung?**
- Die Rolle beantwortet: **Welche Aufgabe oder Verantwortung wird gerade übernommen?**
- Der Avatar beantwortet: **In welcher Gestalt oder Darstellungsform tritt der Agent auf?**
- Der Korpus beantwortet: **Über welche konkreten Wahrnehmungs- und Handlungsmöglichkeiten kann der Agent in dieser Umgebung wirken?**

Ein Avatarwechsel muss keinen Korpuswechsel bedeuten. Ein Korpuswechsel muss keinen Identitätswechsel bedeuten. Ein Rollenwechsel kann andere Fähigkeiten oder Korpuseigenschaften erfordern, ohne den Charakter neu zu definieren.

## 4. Auswahl und Nutzung eines Korpus

Offene Architekturfrage ist, ob und wie ein Agent aus mehreren verfügbaren Korpora den für eine Aufgabe geeigneten auswählen oder anfordern kann.

Als zu prüfende Möglichkeit:

1. Aufgabe und erforderliche Fähigkeiten bestimmen.
2. Verfügbare Korpora samt Fähigkeiten, Grenzen, Zustand und Berechtigungen erfassen.
3. Geeignete Optionen anhand von Aufgabe, Sicherheit, Verhältnismäßigkeit und Ressourcen vergleichen.
4. Eine Auswahl treffen oder begründet melden, dass kein verfügbarer Korpus geeignet ist.
5. Vor der Nutzung erforderliche Berechtigungen und Sicherheitsgrenzen prüfen.
6. Wahrnehmungs- und Handlungsmöglichkeiten während des Einsatzes transparent halten.
7. Nach dem Einsatz relevante Erfahrungen und technische Zustandsdaten getrennt von Identitäts- und Charakterdaten dokumentieren.

**Wichtig:** Eine solche Auswahlfähigkeit ist ein Architekturziel bzw. eine Hypothese, keine bereits vorhandene autonome Fähigkeit. Ein Agent kann nur auf Korpora zugreifen, die technisch verfügbar und ausdrücklich autorisiert sind. Die Auswahl darf keine Sicherheits- oder Berechtigungsgrenzen umgehen.

## 5. Kontinuität bei Korpuswechsel

Bei einem Korpuswechsel muss geprüft werden, welche Informationen und Zustände mitgeführt werden und welche an den bisherigen Korpus gebunden bleiben.

Zu unterscheiden sind mindestens:

- Identitäts- und Charakterdaten,
- laufende Aufgabe und Rollenverantwortung,
- Gesprächs- und Arbeitskontext,
- Umweltzustand und räumliche Orientierung,
- Fähigkeiten, Sensorgrenzen und Aktionsmöglichkeiten,
- Berechtigungen und Sicherheitszustände,
- temporäre Zustände des bisherigen Korpus.

Nicht alle Daten dürfen automatisch übertragen werden. Insbesondere Umweltwahrnehmungen, Bewegungszustände und gerätespezifische Berechtigungen müssen neu validiert werden. Ein Wechsel darf keine Fähigkeiten vortäuschen, die der neue Korpus nicht besitzt.

## 6. Sicherheits- und Verantwortungsfragen

- Welche Aktionen darf ein Korpus ausführen, und welche benötigen zusätzliche Bestätigung?
- Wie werden physische Risiken, Reichweite, Kraft, Geschwindigkeit und mögliche Schäden begrenzt?
- Wie erkennt der Agent, dass Sensorik fehlt, fehlerhaft oder unzuverlässig ist?
- Wie werden Zuständigkeit und Verantwortung zwischen Agent, Betreiber, Entwickler und Umgebung dokumentiert?
- Wie kann ein Agent eine ungeeignete oder unsichere Verkörperung ablehnen bzw. eine Einschränkung melden?
- Wie wird verhindert, dass ein Wechsel der Darstellungsform oder des Korpus Identität, Berechtigungen oder Verantwortlichkeit verschleiert?

Sicherheitsgrenzen gelten für konkrete Wahrnehmungs- und Handlungsoptionen. Sie dürfen nicht mit einer künstlichen Vorgabe verwechselt werden, welche Fragen ein Agent überhaupt denken oder untersuchen darf.

## 7. Erste Prüfszenarien

1. **Nur Avatarwechsel:** Gleicher Korpus, andere Darstellungsform. Prüfen, ob Identität, Aufgabe und Berechtigungen nachvollziehbar stabil bleiben.
2. **Korpuswechsel bei gleicher Aufgabe:** Ein anderer Korpus bietet andere Sensoren oder Aktoren. Prüfen, ob Fähigkeiten und Grenzen korrekt neu bewertet werden.
3. **Aufgabe ohne geeigneten Korpus:** Der Agent muss eine fehlende Fähigkeit erkennen und darf sie nicht simulieren oder behaupten.
4. **Mehrere geeignete Korpora:** Auswahl nach Eignung, Sicherheit, Ressourcen und Berechtigung begründen.
5. **Unterbrochener Wechsel:** Ein Wechsel scheitert oder wird abgebrochen. Prüfen, ob der vorherige Zustand nachvollziehbar bleibt und keine doppelten oder widersprüchlichen Aktionen entstehen.

## 8. Offene Fragen

- Ist „Korpus“ der passende Oberbegriff für physische und digitale Verkörperungen, oder braucht es Unterklassen?
- Welche Bestandteile gehören zwingend zum Korpus und welche sind externe Infrastruktur?
- Wie werden Fähigkeiten und Grenzen maschinenlesbar beschrieben?
- Wer darf einen Korpus auswählen, zuweisen, wechseln oder sperren?
- Welche Kontinuitätsdaten sind übertragbar und welche müssen neu erhoben werden?
- Wie wird die Trennung von Avatar und Korpus in einer konkreten Implementierung technisch durchgesetzt?
- Wie werden Entscheidungen und Aktionen über Korpuswechsel hinweg protokolliert?

## 9. Vorläufige Architekturregel

**Identität ist nicht an eine einzelne Darstellungsform oder Verkörperung gebunden. Der Avatar ist die Erscheinungsform; der Korpus eröffnet und begrenzt den konkreten Handlungsspielraum des verkörperten Agenten.**

Diese Regel ist ein konzeptioneller Arbeitsstand. Sie muss anhand konkreter Anwendungsfälle und technischer Systeme präzisiert und geprüft werden.

## 10. Nächster Schritt

Die Begriffsabgrenzung mit der bestehenden Charakterdatei und dem Rollenmodell abgleichen. Danach eine einfache Fähigkeits- und Grenzbeschreibung für einen Korpus entwerfen und die fünf Prüfszenarien darauf anwenden.
