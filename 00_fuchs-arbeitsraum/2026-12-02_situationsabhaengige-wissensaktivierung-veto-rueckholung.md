# Arbeitsprotokoll: Situationsabhängige Wissensaktivierung und Veto-Rückholung

**Datum:** 02.12.2026  
**Bereich:** Fuchs-Arbeitsraum / Gedächtnisarchitektur  
**Status:** Arbeitsstand, nicht als validiertes Ergebnis freigegeben

## 1. Ausgangsgedanke

Die Wissensverwaltung soll nicht ausschließlich nach Abrufhäufigkeit priorisieren. Zusätzlich werden drei Fragen getrennt betrachtet:

1. **Erhaltung:** Wie lange muss Wissen verfügbar bzw. erhalten bleiben?
2. **Zugriff:** Mit welcher Geschwindigkeit muss es erreichbar sein?
3. **Aktivierung:** Welches Wissen soll eine konkrete Situation vorübergehend in den Arbeitskontext holen?

Die drei Dimensionen sind zunächst als unterschiedliche Funktionen zu behandeln. Ihre technische Umsetzung und ihr Verhältnis zueinander sind noch zu prüfen.

## 2. Erste Szenarien

- **Notfall:** Lange nicht abgerufenes, aber kritisches Wissen darf nicht allein wegen geringer Abrufhäufigkeit verloren gehen oder unerreichbar werden.
- **Gezielte Prüfung:** Für eine konkrete Fragestellung kann vorübergehend breiteres, auch widersprüchliches Wissen aktiviert werden. Umfang und Rückkehr zum Normalzustand müssen begrenzt und nachvollziehbar sein.
- **Langfristiges Projekt:** Projektwissen muss auch in ruhigen Phasen erhalten bleiben. Erforderlich sind Regeln für Aktualisierung, Versionierung, Konflikte und Freigabe nach Projektende.

## 3. Externe kritische Prüfung durch Wölfchen

Wölfchens Kurzurteil: Der Ansatz trägt teilweise. Der klarste Gewinn liegt in der Trennung von Erhaltungsdauer und Zugriffsgeschwindigkeit. Situationsabhängige Aktivierung kann nützlich sein, ist aber noch nicht ausreichend belegt.

Wesentliche Einwände:

- Im Notfall kann die Situation zunächst unbekannt sein. Eine Situations-Erkennung könnte selbst relevantes Wissen benötigen (Henne-Ei-Problem).
- Eine Kritikalitäts-Markierung bzw. ein Pinning kann seltenes, wichtiges Wissen bereits vor dem Vergessen schützen. Der Mehrwert eines zusätzlichen Situationsmodells muss deshalb gesondert nachgewiesen werden.
- Breite Aktivierung kann Recall erhöhen, aber auch Rauschen, Kontextverdünnung und zusätzliche Kosten erzeugen.
- Langfristig gehaltenes Wissen kann veralten. Versionierung, Konfliktregeln und eine geregelte Freigabe sind nötig.
- Metadatenpflege und Fehlklassifikationen verursachen Aufwand.

Wölfchen hat ausdrücklich nur den vorgelegten Text geprüft, nicht das Repository.

## 4. Vergleichsvarianten für einen späteren Test

- **A:** Priorisierung ausschließlich nach Abrufhäufigkeit.
- **B:** Abrufhäufigkeit plus Kritikalitäts-Markierung / Pinning.
- **C:** Variante B plus situationsabhängige Aktivierung.

Mögliche Messgrößen: Treffer relevanter Einträge, Zugriffslatenz, Kontextkosten und Fehlaktivierungsrate. Besonders zu prüfen ist, ob C gegenüber B einen nachweisbaren Mehrwert liefert, auch bei neuartigen oder zunächst nicht erkannten Situationen.

## 5. Neue Hypothese: Kopplung an Veto-Definitionen

Als mögliche Alternative zu einer permanenten oder ständig wiederholten Situationsprüfung wurde vorgeschlagen, definierte Veto-Kriterien als Auslöser einer erweiterten Wissensrückholung zu untersuchen.

Besonders relevant ist der Fall, dass das System eine Situation nicht ausreichend einordnen kann. Ein erkenntnisbezogenes Veto könnte dann eine Entscheidung vorläufig anhalten und eine gezielte bzw. erweiterte Wissensprüfung anfordern.

**Wichtig:** Diese Kopplung ist bislang nur eine Hypothese. Sie wurde weder spezifiziert noch getestet. Es ist offen,

- welche Unsicherheitsschwellen ein Veto auslösen,
- wie die Rückholung begrenzt wird,
- wie Wiederholungsschleifen verhindert werden,
- wann eine Entscheidung wieder freigegeben werden darf,
- und wie erkenntnisbezogene Vetos zu bereits bestehenden ethischen Vetos stehen.

Nicht jede Unsicherheit muss automatisch ein Veto auslösen. Schwellen, Eskalationsstufen und Abbruchbedingungen müssen definiert werden.

## 6. Vorläufiger Arbeitsstand

Derzeit ist kein Nachweis erbracht, dass das vollständige Situationsmodell dem einfacheren Pinning überlegen ist. Die Trennung von Erhaltungsdauer und Zugriffsgeschwindigkeit erscheint als eigenständiger und prüfenswerter Architekturgedanke.

Die Kopplung von Veto und Wissensrückholung wird als nächste Prüfspur festgehalten, nicht als beschlossene Lösung.

## 7. Nächster sinnvoller Prüfschritt

Die Veto-Kopplung unabhängig prüfen lassen: Kann sie bei unzureichender Einordnung eine einmalige, begrenzte und nachvollziehbare Wissensrückholung auslösen, ohne permanente Nachprüfung oder Eskalationsschleifen zu erzeugen? Dabei muss auch geprüft werden, ob ein solcher Mechanismus gegenüber Variante B einen messbaren Zusatznutzen bringt.
