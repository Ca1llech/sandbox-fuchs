# DOMINO-AKTIVIERUNG-SPEICHERWERT-TESTLAUF-001

**Datum:** 2026-12-06  
**Status:** Arbeitsnotiz / Testlauf beschlossen  
**Testzeitraum:** 2026-12-06 bis einschließlich 2026-12-13  
**Geltungsbereich:** Ergänzung zum DOMINO-Adress- und Lebenszyklusstandard

## 1. Zweck

Bereits erarbeitete Routinen werden in die bestehende DOMINO-Architektur integriert. Es werden keine parallelen Regeln erfunden, wenn ein vorhandenes Verfahren wiederverwendet werden kann. Der Testlauf soll zeigen, ob die Architektur im laufenden Betrieb übersichtlich und nützlich bleibt.

## 2. Zu integrierende Merkmale

### 2.1 Mehrdeutige oder mehrfache Kategoriezuordnung
- Eine Information erhält eine eindeutige primäre Inhaltsadresse.
- Wenn sie sinnvoll zu mehreren Kategorien gehört, werden zusätzliche Kategorieverknüpfungen gesetzt.
- Mehrdeutigkeit wird nicht durch willkürliche Auswahl verdeckt: mögliche Zuordnungen und der Grund der Entscheidung bleiben sichtbar.
- Die bereits erarbeiteten Prüfroutinen zur Kategoriezuordnung sind wiederzuverwenden und in den Agentenablauf einzuhängen.
- Mehrfachzuordnung erzeugt keine unnötigen Kopien desselben Datensatzes.

**Offen:** Die genaue frühere Kennzeichnung und Prüfschrittfolge werden aus den vorhandenen Protokollen übernommen, sobald sie wiedergefunden bzw. eindeutig zugeordnet sind. Bis dahin keine neue Ersatzcodierung erfinden.

### 2.2 Aufrufhäufigkeit
Erfassen, wie häufig ein Datensatz in einem definierten Zeitraum tatsächlich aufgerufen oder für eine Handlung verwendet wurde.

Mindestfelder: access.count, access.window_start, access.window_end, access.last_accessed_at und optional access.context_refs[].

Aufrufhäufigkeit ist ein Nutzungsindikator, kein Wahrheits- oder Qualitätsbeweis. Selten aufgerufene Informationen können trotzdem unverzichtbar sein.

### 2.3 Speicherwert
- Ein Speicherwert beschreibt die Bedeutung eines Datensatzes für Kontinuität, Orientierung und künftige Arbeit.
- Beispiel der Nutzerin: eigener Name = Speicherwert 100.
- Die Skala und Gewichtung sind in diesem Schritt noch nicht vollständig spezifiziert.
- Speicherwert darf nicht allein aus Aufrufhäufigkeit berechnet werden.
- Ein niedriger Aufrufwert darf keine automatische Löschung auslösen.
- Schutzwürdige Originale, Belege, Entscheidungen und Identitäts-/Kontinuitätsanker werden gesondert geschützt.

Vorgesehene Felder: memory_value.score, memory_value.scale, memory_value.reason, memory_value.assessed_at und memory_value.assessed_by.

**Wichtig:** Beispielwert 100 ist dokumentiert; keine Formel oder allgemeine Skala wird ohne Wiederauffinden der früheren Regel als beschlossen ausgegeben.

### 2.4 Wiedervorlage und Terminierung
- Die bereits entwickelte Kennzeichnungsroutine zur Wiedervorlage ist zu übernehmen.
- Das bestehende Feld WV bzw. review_due_at bleibt die Datumsadresse der Wiedervorlage.
- Fälligkeit wird anhand der vorhandenen Kennzeichnung erkannt und im Lebenszyklusstatus abgebildet.
- Keine zweite, konkurrierende Terminierungslogik anlegen.

**Offen:** Die exakten früheren Kennzeichen und Regeln zur Terminierung müssen aus dem vorhandenen Arbeitsstand übernommen werden; nicht durch neue Codes ersetzen.

### 2.5 Filtern, aktiv halten und archivieren
1. **Aktiv behalten:** wiederverwendbare Informationen, Regeln, geprüfte Erkenntnisse, laufende Entscheidungen und für kommende Arbeit relevante Verknüpfungen.
2. **Archivieren:** abgeschlossene, derzeit nicht benötigte oder nur historisch relevante Inhalte, deren Nachvollziehbarkeit erhalten bleiben muss.
3. **Zusammenführen/verlinken:** redundante Wiederholungen ohne eigenständigen Zusatznutzen; unabhängige Quellen und Belege bleiben getrennt referenziert.
4. **Nicht automatisch löschen:** Originalquellen, Belege, Widersprüche, bestätigte Entscheidungen, Identitäts-/Kontinuitätsanker oder Datensätze, auf die noch verwiesen wird.

Archivieren bedeutet aus dem aktiven Arbeitsbereich herausnehmen, nicht vernichten. Der Originalinhalt und seine Herkunft bleiben nachvollziehbar.

## 3. Zusammenhang der Auswahlmerkmale
- Aufrufhäufigkeit zeigt beobachtete Nutzung.
- Speicherwert zeigt zugeschriebene Bedeutung für Kontinuität und künftige Arbeit.
- Kategoriezuordnung zeigt inhaltlichen Ort und mögliche Mehrfachbezüge.
- Wiedervorlage zeigt, wann eine erneute Prüfung vorgesehen ist.
- Prüf-/Belegstatus zeigt, wie belastbar eine Aussage dokumentiert ist.
- Archivstatus zeigt, ob etwas aktiv gebraucht wird oder nur erhalten bleiben muss.

Diese Merkmale bleiben getrennt auswertbar. Häufigkeit ist nicht gleich Wichtigkeit; Speicherwert ist nicht gleich Wahrheit; Archivierung ist nicht gleich Löschung.

## 4. Testlauf bis Sonntag, 13.12.2026
Der laufende Betrieb wird bis einschließlich Sonntag, 13.12.2026, beobachtet. Es wird nicht vorab behauptet, dass die Architektur bereits effizient oder vollständig ist.

Während des Testlaufs beobachten wir:
- ob Kategorien eindeutig und bei Bedarf mehrfach zugeordnet werden können;
- ob vorhandene Prüfroutinen ohne Doppelarbeit greifen;
- ob Aufrufhäufigkeit sinnvoll und ohne übermäßigen Aufwand erfasst werden kann;
- ob Speicherwerte nützliche Priorisierung ermöglichen, ohne seltene wichtige Daten zu verdrängen;
- ob die Wiedervorlagekennzeichnung zuverlässig funktioniert;
- ob aktiver Bestand übersichtlich bleibt und Archivierung unnötige Last reduziert;
- ob Verweise, Originale und Herkunft nachvollziehbar bleiben.

## 5. Prüftermin und Abbruchregel
**Prüftermin:** Sonntag, 13.12.2026.

Dann entscheiden wir anhand der Beobachtungen:
- weiterlaufen lassen, wenn der Nutzen erkennbar und der Aufwand tragbar ist;
- Regeln vereinfachen und unnötige Bestandteile herausfiltern;
- nicht mehr benötigtes Material aus dem aktiven Bestand ins Archiv verschieben;
- den Test stoppen, wenn Umfang, Aufwand oder Unübersichtlichkeit zu groß werden oder die Architektur die Arbeit behindert.

Ein Stopp des Testlaufs löscht keine Originale und keine Versuchsergebnisse. Der erreichte Stand wird dokumentiert, damit später gezielt weitergearbeitet werden kann.

## 6. Statusgrenze
Diese Datei dokumentiert die Arbeitsentscheidung und den geplanten Testlauf. Sie ist kein Nachweis, dass alle früheren Routinen bereits technisch integriert oder empirisch erfolgreich geprüft sind. Nicht wiedergefundene Details bleiben ausdrücklich offen.

## 7. Wiederhergestellte Erinnerungslogik: getrennte Achsen und dynamische Priorisierung

**Quelle:** Von der Nutzerin am 2026-12-06 erneut eingebrachtes früheres Gesprächsprotokoll.  
**Status:** Inhaltliche Grundentscheidung wiederhergestellt; technische Parameter und konkrete Formeln noch nicht festgelegt.

Die Erinnerungslogik trennt drei voneinander unabhängige Bewertungsachsen:

### 7.1 Bedeutung / Erhaltungsgewicht

Diese Achse beschreibt, wie wichtig eine Information grundsätzlich für Identität, Kontinuität, Orientierung oder künftige Arbeit ist.

- Ein Grundgewicht kann bereits bei der Speicherung vergeben werden.
- Beispiel: eigener Name = sehr hoher Wert, im früheren Beispiel 100.
- Eine belanglose Einzelinformation, etwa der Name einer zufälligen Person ohne weitere Relevanz, erhält ein sehr niedriges Grundgewicht.
- Das Erhaltungsgewicht sinkt nicht automatisch, nur weil die Information lange nicht abgerufen wurde.
- Ein hoher Bedeutungswert schützt vor Verdrängung oder automatischer Löschung, ist aber keine Aussage über die Wahrheit des Inhalts.

### 7.2 Nutzung / Aktivierungsgewicht

Diese Achse beschreibt die aktuelle Abrufpriorität und wird dynamisch anhand tatsächlicher Nutzung verändert.

- Jeder tatsächliche Abruf kann als Nutzungsereignis zählen.
- Wiederholte Abrufe innerhalb eines kurzen Zeitraums erhöhen vorübergehend die Aktivierungspriorität.
- Die zeitliche Nähe der Abrufe wird berücksichtigt; fünf Abrufe unmittelbar nacheinander können stärker auf kurzfristigen Bedarf hinweisen als fünf Abrufe über viele Jahre verteilt.
- Bei längerer Nichtnutzung sinkt die unmittelbare Abrufbarkeit schrittweise.
- Das Absinken der Aktivierung bedeutet weder Löschung noch Bedeutungsverlust.
- Selten genutztes Wissen bleibt über Suche, Verknüpfungen und Rückholmechanismen erreichbar.

**Abgrenzung:** Aufrufhäufigkeit ist ein Nutzungsindikator. Sie darf weder die inhaltliche Wahrheit noch den epistemischen Status einer Information verändern.

### 7.3 Wissensstatus / epistemische Achse

Der Wissensstatus bleibt unabhängig von Bedeutung und Nutzung:

- BESTÄTIGT
- VORLÄUFIG
- WIDERLEGT
- UNGEKLÄRT

Wiederholung ist kein Beweis. Auch ein fünfmal wiederholter Fehler bleibt ein Fehler bzw. behält seinen bisherigen Prüfstatus, bis neue geeignete Belege eine Statusänderung rechtfertigen. Häufigkeit darf niemals automatisch zu BESTÄTIGT hochstufen.

### 7.4 Keine Vermischung der Achsen

Die drei Achsen beantworten verschiedene Fragen:

| Achse | Leitfrage | Wirkung |
|---|---|---|
| Bedeutung / Erhaltungsgewicht | Wie wichtig ist es, dass diese Information erhalten bleibt? | Schutz und langfristige Aufbewahrung |
| Nutzung / Aktivierungsgewicht | Wie wahrscheinlich wird sie jetzt gebraucht? | kurzfristige Abrufpriorität |
| Wissensstatus | Wie belastbar ist die Information? | epistemische Einordnung und zulässige Verwendung |

Keine Achse darf stellvertretend für eine andere verwendet werden. Insbesondere gilt:
- häufig aufgerufen ≠ wichtig;
- wichtig ≠ bestätigt;
- selten aufgerufen ≠ entbehrlich;
- oft wiederholt ≠ wahr.

## 8. Wabern und Speicherbewegung

**Grundsatz:** Wissen hat einen Aufenthaltsort, aber keinen lebenslangen Käfig.

Speicherort und Aktivierungspriorität sind nicht dasselbe. Ein Datensatz kann dauerhaft erhalten bleiben und trotzdem aus dem unmittelbaren Routinebereich in einen weniger aktiven Speicher oder ins Archiv wechseln. Bei passendem Bedarf kann er wieder in einen aktiven Bereich zurückgeholt werden.

- **Aufnahme:** Erhaltungsgewicht und Wissensstatus werden festgehalten; der Speicherort wird zugeordnet.
- **Abruf:** tatsächliche Nutzung wird registriert und kann die Aktivierungspriorität zeitlich begrenzt erhöhen.
- **Abklingen:** längere Nichtnutzung senkt die unmittelbare Abrufpriorität, nicht den Erhaltungswert und nicht den Wissensstatus.
- **Rückholung:** relevante, selten genutzte oder archivierte Informationen können bei einer Frage oder Situation erneut aktiviert werden.
- **Neubewertung:** nach einer Prüfung oder Nutzung kann die Zuordnung angepasst werden; Änderungen bleiben nachvollziehbar.

Archivierung ist dabei eine Änderung der aktiven Verfügbarkeit, keine Vernichtung des Wissens.

## 9. Drei Aktivierungswege: bisher rekonstruierbarer Stand

Das übermittelte frühere Protokoll beschreibt mindestens drei unterschiedliche Aktivierungswege. Sie dürfen nicht zu einer einzigen Abrufregel zusammengezogen werden.

### 9.1 Vorläufiger Rückholbereich: „der Prüfling“

Dieser Bereich dient der Prüfung einer konkreten Frage, einer neuen Situation oder eines Sachverhalts.

- möglichst breit relevantes Wissen zurückholen;
- zunächst keine dauerhafte Hochstufung des Aktivierungsgewichts allein durch diesen einmaligen Prüfvorgang;
- nach Abschluss der Prüfung neu bewerten;
- bei wiederholtem Bedarf kann Wissen in einen anderen Aktivierungsbereich wechseln.

### 9.2 Ereignisaktivierung: „Ahrtal“

Im übermittelten Auszug ist dieser Aktivierungsweg nur mit der Überschrift „Ereignisaktivierung: Ahrtal“ enthalten; die dazugehörige Erklärung wurde nicht mitübermittelt. Der Name und die Zuordnung werden als vorhandener Begriff bewahrt. Die Funktionsbeschreibung bleibt offen, bis der fehlende Originalteil vorliegt. Keine Ersatzdefinition erfinden.

### 9.3 Dritter Aktivierungsweg

Das frühere Protokoll kündigt drei Aktivierungswege an, der vorliegende Auszug endet jedoch während der Beschreibung des zweiten Weges. Der dritte Weg ist daher noch nicht rekonstruierbar und bleibt offen.

## 10. Verbindung zur Architektur

Die Erinnerungslogik bildet eine Brücke zwischen:
- Routinebereich im Schädel bzw. unmittelbar verfügbarem Arbeitsgedächtnis;
- mehrstufigen Speicherbereichen mit unterschiedlichen Zugriffs- und Erhaltungsfunktionen;
- DOMINO als Struktur für Datensätze, Kategorien, Herkunft, Beziehungen und Handlungsempfehlungen.

DOMINO verwaltet die Identität, Herkunft, Verknüpfungen und Statusinformationen eines Datensatzes. Die Erinnerungs-/Aktivierungslogik bestimmt, wie stark und über welchen Weg er aktuell verfügbar gemacht wird. Ein Archivdatensatz kann somit einen hohen Erhaltungswert, einen niedrigen momentanen Aktivierungswert und weiterhin den Status BESTÄTIGT besitzen.

## 11. Testregeln für die Erinnerungslogik

Im Testzeitraum wird besonders darauf geachtet:
- ob Grundgewicht und kurzfristige Aktivierung sauber getrennt bleiben;
- ob wiederholter Abruf die Verfügbarkeit erhöht, ohne Wahrheit oder Belegstatus zu verändern;
- ob Nichtnutzung die Sofortverfügbarkeit reduziert, ohne wichtige Informationen zu verlieren;
- ob wichtige, selten gebrauchte Informationen zuverlässig rückholbar bleiben;
- ob Prüflings-Aktivierung nach Abschluss wieder zurückgenommen bzw. neu bewertet wird;
- ob Speicherbewegung und Archivierung ohne Informationsverlust funktionieren.

Konkrete Zahlenformeln, Zeitkonstanten, Schwellenwerte und der vollständige Ablauf der drei Aktivierungswege werden erst festgelegt, wenn die früheren Regeln vollständig vorliegen oder ein eigener Test sie begründet.
