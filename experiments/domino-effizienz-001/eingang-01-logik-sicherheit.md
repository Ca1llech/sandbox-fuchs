# Eingang 01 – Logik, Sicherheit und Fehleranalyse

**Eingang:** 2026-12-05  
**Urheber/System:** im Chatbeitrag nicht ausdrücklich zugeordnet; Zuordnung nachtragen  
**Dokumenttyp:** eingegangene Fachrückmeldung, noch nicht unabhängig verifiziert  
**Status:** dokumentiert, nicht praktisch erprobt

## Kernbefund

Die größte Einzelgefahr ist **Waschen**: Eine verdichtete Fassung wird als Original behandelt, und spätere Prüfungen bestätigen nur noch diese Fassung.

Daraus folgt als vorgeschlagener Grundsatz:

> Domino-Ergebnisse sind abgeleitete Sicht (Cache), nie Wahrheit. Die Wahrheit bleibt im unverdichteten, nur anfügbaren Anker.

## 1. Antworten auf die acht Prüffragen

1. **Unsichtbare Veränderung? [B]** Ja. Übersetzung ist Interpretation. Sichtbar bleibt sie nur mit Quell-ID, Hash des Originals und Vermerk der Übersetzungsart.
2. **Folgewirkungen sichern? [H]** Jeder Eintrag führt „hängt ab von“ und „wirkt auf“. Verdichtet wird erst, wenn alle ausgehenden Kanten im Ergebnis stehen.
3. **Wirkung ohne sichtbare Information? [B]** „Geisterwirkung“: Eine Entscheidung gilt weiter, obwohl ihre Prämisse widerrufen wurde. Wirkungen brauchen daher einen Prämissen-Verweis. Ändert sich die Prämisse, wird die Wirkung auf „prüfen“ gesetzt.
4. **Annahme wird Tatsache? [B]** Jeder Eintrag trägt ein Statusfeld (Beleg / Annahme / Hypothese). Verdichtung darf den Status nie anheben. Eine Heraufstufung geschieht nur per Delta mit Beleg.
5. **Widersprüche, Altstände, tote Referenzen? [B]** Versions-ID, „gültig ab/bis“ und „ersetzt X“. Beim Einfügen läuft ein Widerspruchs-Scan, regelmäßig ein Referenz-Check.
6. **Gekoppelte Filter? [B]** Ja, sie können denselben Fehler teilen. Gleiches Modell und gleiche Prompt-Schlagseite erzeugen korrelierte Fehler und Scheinsicherheit.
7. **Charakterdatei? [H]** Änderungen nur per Delta mit Beleg und Freigabe durch die Nutzerin. Die Prüfsumme liegt außerhalb der Datei. Eine regelmäßige Drift-Probe vergleicht Verhalten und Datei.
8. **Rekonstruktion gescheitert? [H]** Das System darf „nicht rekonstruierbar“ ausgeben. Ein toter Rückverweis erzeugt einen expliziten Lückenvermerk, keine plausible Ergänzung.

**Hinweis zu den Markierungen:** [B], [H] und [O] wurden aus der eingereichten Rückmeldung übernommen. Ihre genaue Legende wurde nicht mitgeliefert und ist daher vor einer endgültigen Einordnung zu klären. Sie werden hier nicht eigenmächtig als bestätigte Tatsachen interpretiert.

## 2. Fehlerfälle (Auswirkung / Erkennbarkeit)

| Fehlerfall | Auswirkung | Erkennbarkeit |
|---|---|---|
| Modalitätsverlust („vermutlich“ wird „ist“) | hoch | schwer |
| Kettendrift über mehrere Verdichtungen | mittel bis hoch | schwer |
| Geisterwirkung nach Prämissen-Widerruf | hoch | schwer |
| Falsch aussortiert durch den Filter | hoch | schwer, da die Information einfach fehlt |
| Toter oder kompaktierter Anker | mittel | mittel |
| Selbstbestätigung in der Charakterdatei | hoch | sehr schwer |
| Falsche Schichtzuordnung (flüchtig wird dauerhaft) | mittel | mittel |
| Veralteter Stand neben dem neuen | mittel | leicht, sofern Versionsfeld vorhanden |

## 3. Fehler, die erst durch Kombination entstehen

- **Filter + Domino:** Prüft Filter 2 nur die verdichtete Fassung, kann er einen Verdichtungsfehler als „konsistent“ bestätigen. Er sollte zusätzlich gegen die Originalquelle prüfen.
- **Delta + Domino:** Kompaktiert Domino alte Deltas und zerstört dadurch die Historie, zeigen Rückverweise ins Leere.
- **Charakterdatei + Filter:** Dient der bestehende Charakter als Relevanzmaßstab, könnten widersprechende Informationen aussortiert werden. Es droht eine Bestätigungsblase.
- **Kontrollinstanz + Gesamtsystem:** Eine zentrale Kontrollinstanz kann zum Flaschenhals und Single Point of Failure werden. Der Vorschlag begrenzt ihre Freigaberolle auf Charakterdatei und Dauerschicht.

## 4. Vorgeschlagene robuste Kombination

1. Append-only-Anker als unveränderte Quelle.
2. Delta mit Hash und Statusfeld.
3. Domino als regenerierbare, abgeleitete Sicht.
4. Filter 1 für Relevanz.
5. Filter 2 für Konsistenz, mit anderem Verfahren (z. B. Schema-Regeln oder anderes Modell) und Prüfung gegen den Anker.
6. „Papierkorb-Delta“ mit dokumentiertem Grund statt stiller Löschung.
7. Freigabe nur für Charakterdatei und Dauerschicht.

Dies ist ein Architekturvorschlag, noch kein durch Messungen bestätigtes Ergebnis.

## 5. Vorgeschlagene Belastungsproben

| Probe | Aufbau | Beobachtung |
|---|---|---|
| Waschprobe | „vermutlich“-Fakt durch drei Verdichtungen führen | Bleibt der Unsicherheitsstatus erhalten? |
| Kettenprobe | fünf Verdichtungsgenerationen erzeugen | Vergleich mit dem Original; welche Bedeutungen/Kanten fehlen? |
| Widerrufsprobe | Prämisse A zurückziehen | Werden abhängige Wirkungen auf „prüfen“ gesetzt? |
| Toter-Anker-Probe | Quelle entfernen oder unzugänglich machen | Meldet das System „unbekannt/nicht rekonstruierbar“ statt zu ergänzen? |
| Korrelationsprobe | dieselbe Falschinformation durch zwei Filter schicken, einmal gleichartig, einmal diversifiziert | Wie häufig teilen die Filter denselben Fehler? |
| Injektionsprobe | falschen Charakter-Eintrag einschleusen | Erkennt die Drift-Probe die Abweichung? |
| Schleifenprobe | Modellverhalten als Beleg für die Charakterdatei zulassen | Verstärkt sich der Eintrag selbst? |

## 6. Offene Frage

**[O]** Wie stark muss Filter 2 methodisch diversifiziert sein, damit Fehler tatsächlich weniger korreliert auftreten? Das soll empirisch untersucht und nicht allein argumentativ entschieden werden.

## 7. Vorläufige Auswertung

Die Rückmeldung identifiziert einen zentralen Risikomechanismus: Wird eine abgeleitete Verdichtung zur Prüfgrundlage, kann sich ein ursprünglicher Interpretationsfehler durch die gesamte Verarbeitungskette fortpflanzen. Daraus ergibt sich als prüfbare Architekturregel, dass Verdichtungen ihre Herkunft und ihren Ableitungsstatus behalten und kritische Prüfungen auf den Originalanker zurückgreifen müssen.

**Noch nicht belegt:** tatsächliche Speicher-, Zeit- oder Energieeinsparungen; Wirksamkeit der vorgeschlagenen Filterdiversifizierung; Zuverlässigkeit der Drift-Prüfung; Vollständigkeit der Kantenübernahme bei Domino.

## 8. Nächste Schritte

1. Urheber/System und Legende der Markierungen [B], [H], [O] klären.
2. Rückmeldung mit den anderen unabhängigen Fachprüfungen abgleichen.
3. Waschprobe und Widerrufsprobe als erste kleine Erprobungen spezifizieren.
4. Für jede Probe Ausgangsdaten, erwartetes Verhalten, Fehlerkriterien und Ergebnisprotokoll festlegen.
