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