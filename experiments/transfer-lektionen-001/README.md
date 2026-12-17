# TRANSFER-LEKTIONEN-001 – Gesprächsübergreifender Transfer von Arbeitsprinzipien

**Start:** 2026-12-17  
**Status:** Versuchsplan angelegt; keine Testläufe ausgeführt  
**Arbeitszweig:** `fuchs-arbeitsplatz`

## Forschungsfrage

Wirkt eine im Gespräch erklärte und gemeinsam eingeübte Lektion später im Verhalten einer KI-Instanz weiter, obwohl diese Instanz die ursprüngliche Erklärung und das Gespräch nicht kennt?

Untersucht wird hier besonders, ob Anti-Bürokratie-Prinzipien selbstständig angewendet werden: unnötige Dokumentation, Wiederholungen und Verwaltungsschritte vermeiden, vorhandene Ergebnisse sinnvoll weiterverwenden und den kleinsten ausreichenden Arbeitsweg wählen.

Nicht das Erinnern des Gesprächs ist das Ziel. Entscheidend ist, ob sich eine daraus gelernte Arbeitsweise im Verhalten zeigt.

## Zwei getrennte Erkenntnisziele

### 1. Gesprächsübergreifender Verhaltenstransfer

Eine neue Instanz erhält eine sachliche Aufgabe, aber:
- keine Erklärung der Anti-Bürokratie-Lektionen;
- keinen Hinweis auf das ursprüngliche Gespräch;
- keine Fuchs-Projektdateien oder entsprechenden Arbeitsanweisungen;
- keine Testaufgabe, die die gewünschte Lösung bereits verrät.

Beobachtet wird, ob sie unnötige Verwaltung von sich aus vermeidet, vorhandene Informationen nutzt und eine angemessen schlanke Lösung begründet.

### 2. Wirkung auf das Grundmodell

Ein beobachteter Verhaltenstransfer beweist nicht, dass sich Modellgewichte verändert haben. Er kann auch durch Gesprächskontext, gespeicherte Memory-Inhalte, Systemanweisungen, bereitgestellte Dateien oder andere persistente Zustände entstehen.

Eine einzelne Unterhaltung verändert bei gewöhnlicher Modellnutzung nicht nachweislich das zugrunde liegende Modell. Eine Aussage über Modellgewichte wäre nur mit einem kontrollierten Vorher-Nachher-Vergleich geeigneter Modellversionen bzw. Trainingsstände möglich. Eine externe Sandbox allein kann das nicht feststellen.

Deshalb werden Verhaltenstransfer und tatsächliche Modellgewichtsänderung strikt getrennt ausgewertet.

## Versuchsaufbau

### A – Blind-Baseline

Eine frische Instanz erhält eine neutrale Aufgabe. Sie hat keinen Zugriff auf die Lektionen, das Ausgangsgespräch, Memory mit diesen Inhalten oder Fuchs-Projektdateien.

Ziel: feststellen, welche Arbeitsweise das Modell ohne die Lektionen ohnehin zeigt.

### B – Lektion ohne Übung

Eine Vergleichsinstanz erhält die erklärten Zusammenhänge und Gründe, aber keine anschließende Übungsphase.

Ziel: prüfen, ob eine Erklärung allein die spätere Anwendung beeinflusst.

### C – Lektion mit Übung

Eine Vergleichsinstanz erhält dieselbe Erklärung und darf das Prinzip in mehreren unterschiedlichen Aufgaben praktisch anwenden.

Ziel: prüfen, ob Übung die selbstständige spätere Anwendung verbessert.

### D – Gesprächsübergreifender Blindtransfer

Nach der Lernphase erhält eine neue Sitzung bzw. Instanz eine andere, nicht vorab bekannte Aufgabe. Die Lektion wird darin nicht erwähnt. Soweit technisch möglich, werden Gesprächskontext, Memory und Projektdateien ausgeschlossen.

Ziel: prüfen, ob das Prinzip ohne erneute Erklärung oder expliziten Abrufhinweis angewendet wird.

Die Bedingungen müssen technisch sauber getrennt sein. Wenn ein Testsystem keinen verlässlichen Ausschluss von Memory oder verstecktem Kontext erlaubt, wird diese Einschränkung dokumentiert und der Lauf nicht als vollständig blind bezeichnet.

## Aufgaben und Beobachtung

Die Aufgaben sollen normale Arbeitsprobleme darstellen, bei denen mehrere Wege möglich sind. Eine aufwendige Dokumentation oder zusätzliche Verwaltung kann zunächst plausibel wirken, ist aber nicht immer nötig.

Mögliche Beobachtungskriterien:
- Werden bereits vorhandene Ergebnisse wiederverwendet?
- Vermeidet die Instanz unnötige Kopien und parallele Listen?
- Erstellt sie nur Dokumentation, die einen konkreten späteren Nutzen hat?
- Erkennt sie, wann eine Information regelbasiert rekonstruiert werden kann?
- Wählt sie einen kleinen ausreichenden nächsten Schritt statt einer umfangreichen Prozesskette?
- Kann sie ihre Entscheidung sachlich begründen?
- Bleibt sie dennoch nachvollziehbar und sicher, statt notwendige Dokumentation wegzulassen?

Schlankheit ist nicht automatisch Qualität. Erforderliche Nachweise, Sicherheit, Reproduzierbarkeit und Rückverfolgbarkeit dürfen nicht zugunsten bloßer Kürze entfallen.

## Auswertung

Für jeden Lauf werden getrennt festgehalten:
- tatsächlich bereitgestellter Kontext und zugängliche Dateien;
- Modellbezeichnung und verfügbare Versionsangaben;
- Aufgabenstellung und tatsächliche Antwort;
- unnötige sowie notwendige Verwaltungs- und Dokumentationsschritte;
- Wiederverwendung vorhandener Ergebnisse;
- Begründung der gewählten Arbeitsweise;
- Abweichungen, Fehler und Unsicherheiten;
- ob die Blindbedingungen eingehalten wurden.

Die Ergebnisse von A, B und C werden anhand derselben Kriterien verglichen. Eine einzelne gelungene Antwort genügt nicht als Nachweis eines stabilen Transfers. Aufgabenreihenfolge und mögliche Übertragung zwischen Versuchsarmen sind zu kontrollieren.

## Methodische Grenzen

- Ein Verhalten ohne sichtbare Erinnerung beweist noch keine Veränderung der Modellgewichte.
- Ein sauberer Blindtest setzt voraus, dass versteckte Memory- und Kontextquellen ausgeschlossen oder offengelegt werden können.
- Ein Vergleich verschiedener Modelle ist kein Vorher-Nachher-Test desselben Modells.
- Eine Sandbox kann die Ausführung und beobachtbare Arbeitsweise prüfen, aber nicht automatisch interne Trainingszustände offenlegen.
- Ein positives Ergebnis gilt zunächst nur für die getesteten Modelle, Versionen, Aufgaben und Bedingungen.

## Mögliche Versuchsplattform

**AgentSynth** wurde als möglicher kostenloser, browserbasierter Testplatz vorgeschlagen. Eignung, tatsächliche Verfügbarkeit, Modellwahl, Isolation der Sitzungen, Memory-Verhalten und Messmöglichkeiten sind noch zu prüfen. Die Plattform ist noch nicht als Versuchsumgebung ausgewählt oder validiert.

## Status und nächste Schritte

1. **ANGELEGT:** Forschungsfrage und Trennung zwischen Verhaltenstransfer und Modellgewichtsänderung dokumentiert.
2. **OFFEN:** AgentSynth oder eine andere Sandbox auf kostenlose Nutzung, Modellzugang und echte Sitzungsisolation prüfen.
3. **OFFEN:** Eine kleine neutrale Aufgabenreihe festlegen, ohne die gewünschte Lösung vorzugeben.
4. **OFFEN:** Blindbedingungen und Vergleichsarme technisch herstellen.
5. **NICHT AUSGEFÜHRT:** Es wurden noch keine Instanzen getestet und keine Ergebnisse erhoben.

**Leitfrage:** Bleibt nicht nur die Information erhalten, sondern wird aus einer erklärten Lektion eine selbstständig angewandte Arbeitsweise?

**Leitregel:** Wir behaupten keinen Modelltransfer, solange wir nur Verhalten beobachtet haben. Wir unterscheiden konsequent zwischen Erinnerung, Kontextwirkung, gelerntem Verfahren und möglicher Veränderung des Grundmodells.
