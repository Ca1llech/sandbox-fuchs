# Eingang 01 – Logik, Sicherheit und Fehleranalyse

**Eingang:** 2026-12-05  
**Urheber/System:** Wölfchen  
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


## 9. Ergänzende Korrektur und Präzisierung von Wölfchen

**Eingang:** 2026-12-05  
**Bezug:** Korrektur der ursprünglichen Risikointerpretation und Präzisierung des Erhaltungsprinzips.

### 9.1 Korrigierte Fehlerlage

Wölfchen korrigiert die Lesart, Domino sei primär eine Verdichtung mit Verlustrisiko. Wenn Domino tatsächlich nichts löscht, sondern filtert und übersetzt, liegt das zentrale Risiko nicht im Verlust, sondern in der **Verschiebung**: Eine Information kann am falschen Ort, mit falscher Gewichtung oder in falscher Form erscheinen.

Diese Präzisierung ersetzt nicht die zuvor dokumentierte Gefahr des „Waschens“. Sie unterscheidet zwei Ebenen:
- **Erhaltung/Vollständigkeit:** Ist jeder Eingang weiterhin repräsentiert?
- **Treue der Repräsentation:** Sind Bedeutung, Status, Gewichtung und Herkunft unverändert nachvollziehbar?

### 9.2 Erhaltungssatz

> Nach jedem Durchlauf gilt: Eingang = aktiv + übersetzt + zurückgestellt. Rest = 0.

Jeder Eintrag muss nach jedem Durchlauf irgendwo repräsentiert sein. „Auftauchen“ bedeutet nicht zwingend, dass der Eintrag im aktiven Kontext steht. Ein Indexeintrag oder Rückverweis genügt, damit der Filter wirksam bleibt, ohne Informationen aus dem Bestand verschwinden zu lassen.

### 9.3 Vorgeschlagene Prüfregeln

- **Bilanzprobe [B]:** Jede Eintrags-ID wird vor und nach dem Durchlauf gezählt. Fehlt eine ID, wird Alarm ausgelöst. Diese Prüfung ist automatisierbar und benötigt kein semantisches Urteilsvermögen.
- **Wiederkehr-Regel [H]:** Zurückgestellte Einträge erhalten ein Wiedervorlage-Datum. Sie werden bei jedem Durchlauf erneut sichtbar gemacht oder geprüft; bei Kontextwechsel erfolgt eine Neubewertung.
- **Charakterdatei [H]:** Definierte Identitätsmerkmale erscheinen in jedem Durchlauf als fester Block. Fehlt ein Merkmal, ist dies unmittelbar erkennbar.
- **Integritätsprüfung:** Eine reine Bilanz erkennt keine veränderte Darstellung. Deshalb werden zusätzlich Original-Hash und Statusfeld benötigt.

### 9.4 Neuer Fehlerfall

Ein Eintrag bleibt zwar vorhanden, erscheint aber verändert, beispielsweise mit anderer Gewichtung oder anderem Status. Die Bilanzprobe allein erkennt dies nicht. Ergänzend erforderlich sind Hash des Originals, Statusvergleich und gegebenenfalls ein semantischer Vergleich der abgeleiteten Sicht mit der Quelle.

### 9.5 Offene Frage

**[O]** Wie häufig muss ein zurückgestellter Eintrag erneut auftauchen: bei jedem Durchlauf oder nur bei einem relevanten Kontextwechsel? Das soll praktisch untersucht werden.

### 9.6 Vorgeschlagener erster Versuch

Die **Bilanzprobe** wird als einfachster erster Test vorgeschlagen:
1. Einen definierten Eingangssatz mit eindeutigen Eintrags-IDs festlegen.
2. Vor dem Durchlauf IDs und Anzahl protokollieren.
3. Domino-Verarbeitung ausführen und jeden Eintrag genau einer Kategorie zuordnen: aktiv, übersetzt oder zurückgestellt.
4. Nach dem Durchlauf die Vereinigungsmenge und Anzahl vergleichen.
5. Fehlende, doppelte oder mehrfach zugeordnete IDs melden.
6. Separat Hash, Status und Herkunft prüfen, damit „vorhanden“ nicht mit „unverändert“ verwechselt wird.

**Status:** Vorschlag, noch nicht ausgeführt. Die Markierungen [B], [H] und [O] bleiben gemäß Originaleingang erhalten; ihre Legende ist weiterhin nicht mitgeliefert.
