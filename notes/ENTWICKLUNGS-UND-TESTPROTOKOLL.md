# Fuchs'sche Entwicklungsabteilung
## Kleines Entwicklungs- und Testprotokoll

**Zweck:** Erkenntnisse so festhalten, dass wir nicht bei jedem Gespräch dieselben Versuche wiederholen. Scheitern ist ein verwertbares Ergebnis, kein Anlass, den Versuch ohne neue Information identisch zu wiederholen.

**Status:** Arbeitsprotokoll / Vorschlag. Noch keine gemeinsame Teamregel.

## 1. Grundsatz

Wir testen nicht möglichst oft, sondern möglichst gezielt.

Jeder Versuch soll mindestens eine konkrete Unsicherheit klären. Vor einem neuen Test prüfen wir zuerst das Protokoll und vorhandene Artefakte. Ein bereits ausreichend dokumentierter Test wird nicht unverändert wiederholt, außer es gibt einen nachvollziehbaren Grund.

## 2. Erkenntnisstatus sauber trennen

Jede Aussage erhält einen Status:

- **BESTÄTIGT:** Der beschriebene Test wurde tatsächlich ausgeführt und das Ergebnis ist dokumentiert.
- **FEHLGESCHLAGEN:** Der Test wurde ausgeführt, das erwartete Ergebnis trat nicht ein.
- **TEILWEISE:** Ein Teil funktionierte; Grenzen und offene Teile sind benannt.
- **NICHT AUSGEFÜHRT:** Nur geplant, besprochen oder als Möglichkeit beschrieben.
- **HYPOTHESE:** Plausible Annahme, aber noch nicht geprüft.
- **VERALTET:** War unter früheren Bedingungen gültig oder wurde durch neuere Erkenntnisse überholt.

Wichtig: Ein Tool meldet eine Berechtigung ≠ ein Schreibtest war erfolgreich. Eine Datei wurde gefunden oder importiert ≠ ihr Verhalten wurde getestet.

## 3. Kurze Testkarte

Für jeden relevanten Versuch genügt zunächst diese Karte:

| Feld | Eintrag |
|---|---|
| Test-ID / Datum | Eindeutige Kennung und Datum |
| Bereich / Version | Komponente, Datei, Commit oder Versionsstand |
| Frage | Welche konkrete Unsicherheit soll geklärt werden? |
| Erwartung | Was müsste passieren, wenn die Annahme stimmt? |
| Minimaltest | Kleinster Versuch, der zwischen möglichen Erklärungen unterscheidet |
| Tatsächlicher Ablauf | Was wurde wirklich ausgeführt? |
| Ergebnis | Beobachtung, Fehlermeldung, Messwert oder Artefakt |
| Status | Einer der Erkenntnisstatus oben |
| Schlussfolgerung | Was wissen wir jetzt, was nicht? |
| Nächster Schritt | Nur der nächste sinnvolle Versuch |
| Wiederholungsgrund | Falls wiederholt: Was hat sich geändert oder warum ist die Wiederholung nötig? |

Bei technischen Tests nach Möglichkeit zusätzlich festhalten: Umgebung, Abhängigkeiten, Eingabedaten, erwartete und tatsächliche Ausgabe sowie relevante Datei- oder Commit-Referenzen. Keine privaten Daten oder Zugangsdaten eintragen.

## 4. Wiederholungsregel

Vor einer Wiederholung fragen wir:

1. Gibt es bereits einen dokumentierten Versuch mit derselben Frage und denselben Bedingungen?
2. Hat sich Code, Version, Eingabe, Umgebung oder Hypothese geändert?
3. Liefert eine Wiederholung neue Information, oder produziert sie nur eine weitere Kopie desselben Ergebnisses?

**Ohne neue Bedingung oder neue Fragestellung kein identischer Wiederholungstest.**

Wenn ein Test scheitert, halten wir den Fehler fest und ändern gezielt eine Variable. Wir versuchen nicht blind immer wieder dasselbe.

## 5. Aus Fehlern Wege bauen

Nach einem Fehlschlag notieren wir knapp:

- Was genau ist gescheitert?
- An welcher Stelle?
- Was ist dadurch ausgeschlossen oder unwahrscheinlicher geworden?
- Welche alternative Erklärung bleibt offen?
- Welcher kleinste nächste Versuch trennt die verbleibenden Möglichkeiten?

Ein Fehlschlag darf nicht nachträglich als Erfolg umetikettiert werden. Ebenso wenig darf ein einzelner Fehlschlag eine ganze Architektur widerlegen, wenn nur ein Teil geprüft wurde.

## 6. Projektgedächtnis und Ablage

- **Arbeitsnotizen:** flüchtige Gedanken und erste Beobachtungen.
- **Testprotokoll:** tatsächlich ausgeführte Versuche samt Status.
- **Erkenntnisse:** belastbare Schlussfolgerungen, jeweils mit Verweis auf die Tests.
- **Hypothesen / offene Fragen:** ausdrücklich ungeprüfte Annahmen.
- **Entscheidungen:** erst nach bewusster Prüfung; nicht automatisch aus einem Testergebnis ableiten.

Vor einem neuen Arbeitsabschnitt zuerst die jüngsten Testkarten und offenen Fragen lesen. Bestehende Einträge ergänzen oder mit neuer Version fortschreiben, nicht still überschreiben. Korrekturen bekommen Datum und Begründung.

## 7. Startpunkt Kernel Delta

Für Kernel Delta gilt zum jetzigen dokumentierten Stand:

- **NICHT AUSGEFÜHRT:** Ein vollständiger integrierter Funktionstest mit Gedächtnis, DOMINO und Ethik-Kernel ist noch nicht belegt.
- **NICHT AUSGEFÜHRT:** Die zuvor erwähnten 100 bzw. 200 Testläufe dürfen nicht als tatsächlich durchgeführte Tests behandelt werden.
- **VORHANDENE GRUNDLAGE GESICHTET:** Zwei Python-Dateien wurden gefunden und importiert. Das belegt Sichtung/Import, nicht die korrekte Funktion.
- **OFFEN:** Welche Schnittstellen, Invarianten und Fehlerfälle Kernel Delta tatsächlich erfüllen soll.

Der nächste Schritt ist deshalb kein großer Stapel gleichartiger Tests. Zuerst werden die vorhandenen Dateien, ihre Schnittstellen und die konkreten Anforderungen geprüft. Danach formulieren wir wenige kleine Tests, die jeweils eine klar benannte Unsicherheit auflösen. Erst wenn diese Tests aussagekräftig sind, erweitern wir sie gezielt.

## 8. Leitgedanke

**Nicht hundertmal dasselbe scheitern. Einmal sauber scheitern, daraus lernen und den nächsten Weg ausprobieren.**

Das Protokoll ist ein Werkzeug für Kontinuität, kein bürokratischer Selbstzweck. Wenn ein Eintrag keinen späteren Versuch besser macht, halten wir ihn kürzer.

## 9. Delta-Prinzip: zeitgestützt fortschreiben

Für länger laufende Komponenten wie Kernel Delta führen wir einen fortlaufenden Entwicklungslog. Der Log wird nicht bei jedem Arbeitsschritt neu geschrieben.

- Neue relevante Erkenntnisse werden als neuer Eintrag mit Datum und möglichst Uhrzeit ergänzt.
- Bereits dokumentierte Einträge bleiben unverändert erhalten.
- Eine Korrektur erhält einen eigenen Korrektureintrag mit Verweis auf den ursprünglichen Eintrag und einer Begründung.
- Eine neue Version wird nur angelegt, wenn sich die Architektur, Schnittstelle oder ein wesentlicher Projektstand tatsächlich ändert.
- Kleine Beobachtungen, die keine spätere Entscheidung oder keinen nächsten Versuch beeinflussen, müssen nicht archiviert werden.
- Jeder Eintrag nennt seinen Status: bestätigt, fehlgeschlagen, teilweise, nicht ausgeführt, Hypothese oder veraltet.
- Vor jeder neuen Testreihe lesen wir den letzten Stand und die offenen Fragen. Bereits beantwortete Fragen werden nicht erneut getestet, solange sich die Bedingungen nicht geändert haben.

**Leitregel:** Der Entwicklungslog ist eine chronologische Spur der Veränderung. Er ersetzt keine aktuelle Kurzbeschreibung, sondern bewahrt, wie und warum wir zu ihr gekommen sind.
