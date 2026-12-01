# GEGENTEST-001 – Pilotlauf Speicherrepräsentation

**Datum:** 01.12.2026  
**Status:** erster manueller Pilot / keine unabhängige Modellmessung  
**Zweck:** Prüfen, ob Kern-Delta und Domino im vorhandenen Rotbach-Korpus einen erkennbaren Erkenntnis- oder Zuverlässigkeitsgewinn liefern.

## 1. Was heute tatsächlich geprüft wurde

Der vorhandene Korpus wurde in drei Speicherformen betrachtet:

- **A – Quellenvolltext:** die vier Originalquellen bleiben vollständig und getrennt verfügbar.
- **B – Kern-Delta:** die relevanten Aussagen werden mit Quelle, Zeitstand und Unsicherheit in einer kompakten Ereignisstruktur festgehalten.
- **C – Kern-Delta + Domino:** zusätzlich werden Abhängigkeiten und Zusammenführungsregeln explizit markiert. Gleichlautende Wiederholungen dürfen nur mit Herkunftsbezug gebündelt werden; zeitlich verschiedene Statusmeldungen bleiben getrennt.

Anschließend wurde geprüft, ob die acht vorgesehenen Fragen und die sieben bekannten Fehlerstellen aus B und C noch beantwortbar bzw. erkennbar sind.

**Wichtige Einschränkung:** Das war ein manueller, zusammenhängender Pilot durch dasselbe Modell. Es gab keine getrennten, verblindeten Sitzungen und keine unabhängigen Prüfer. Daher ist es ein nachvollziehbarer Struktur- und Informationserhaltstest, aber kein belastbarer Leistungsvergleich verschiedener KI-Läufe.

## 2. Ergebnis des Informationserhalts

| Prüfpunkt | B: Kern-Delta | C: Kern-Delta + Domino |
|---|---|---|
| Evakuiertenzahl 1.240 / 1.420 | erhalten | erhalten |
| Überlauf 03:15 festgestellt / ca. 04:15 gemeldet | erhalten | erhalten |
| frühe Todesmeldung / späterer amtlicher Stand | erhalten | als Statuskette markiert |
| Pegel mit Uhrzeit und Tendenz | erhalten | erhalten |
| 8-Mio.-Schätzung und Quellenabhängigkeit | erhalten | explizit als eine Ursprungsauskunft markiert |
| Egger / Eggert | erhalten | als ungeklärte Namensvariante markiert |
| Schuldbehauptung / offene Untersuchung | erhalten | als unbelegte Kausalbehauptung markiert |
| Sammelstellen-Summe und Einschränkung | erhalten | erhalten |

**Befund:** In diesem Durchgang ging in keiner der beiden kompakten Darstellungen eine der sieben vorgesehenen Fehlerstellen verloren. C machte einzelne Beziehungen sichtbarer, insbesondere Statuskette und Quellenabhängigkeit. Es entstand aber kein nachgewiesener Unterschied bei der Beantwortbarkeit der acht Fragen.

## 3. Aufwand / Umfang

Die hier erstellte Kern-Delta-Fassung B umfasst 145 durch Leerzeichen getrennte Wörter, die Fassung C 150. Das ist nur ein grober Textumfangsvergleich dieser beiden handgebauten Notizen. Er misst weder Tokens noch Rechenzeit, Speicherbytes oder Energie. Der Volltext A wurde nicht mit derselben Zählmethode neu vermessen.

**Bisher kein Speichergewinn durch Domino nachgewiesen.** In dieser Fassung fügt Domino fünf Wörter hinzu und macht dafür Beziehungen expliziter. Das kann nützlich sein, ist aber noch kein Effizienzbeleg.

## 4. Was wir daraus sicher sagen dürfen

1. Eine kompakte Kern-Delta-Notiz kann die für diesen Korpus relevanten Konflikte und Zeitstände erhalten.
2. Explizite Domino-Beziehungen können Quellenabhängigkeit und Statusketten leichter sichtbar machen.
3. In diesem Pilot hat Domino die Antwortbarkeit nicht messbar verbessert.
4. Eine tatsächliche Zuverlässigkeitssteigerung gegenüber Volltext ist nicht belegt.
5. Eine Ressourcenersparnis ist ebenfalls nicht belegt.

## 5. Nächster sinnvoller Schritt

Nicht weitere Kennzahlen erfinden. Der nächste echte Test sollte nur eine Sache isolieren:

**Kann ein zweiter, frisch gestarteter Prüflauf aus B und C dieselben acht Fragen korrekt beantworten, und übersieht er in B etwas, das C sichtbar macht?**

Dafür müssen B und C als getrennte, gleich große Eingaben in getrennte Sitzungen gegeben werden. Die Bewertung erfolgt anhand des bestehenden Protokolls. Wenn beide gleich gut sind, gibt es keinen Grund, Domino für diesen Anwendungsfall zusätzlich einzubauen. Wenn C einen relevanten Fehler verhindert, halten wir genau diesen Vorteil fest.

## 6. Statusübersicht

- Korpus und Fragen: vorhanden
- Manueller Struktur-/Informationserhalt-Pilot: durchgeführt
- Unabhängige A/B/C-Läufe: **offen**
- Verblindete Bewertung: **offen**
- Token-, Laufzeit- oder Hardwaremessung: **offen**
- Nachgewiesener Qualitäts- oder Effizienzgewinn: **nein, bisher nicht**

**Arbeitsregel:** Wir gehen erst dann zum nächsten Architekturbaustein über, wenn ein konkreter Befund vorliegt. Der Test ist Mittel zum Erkenntnisgewinn, kein Selbstzweck.
