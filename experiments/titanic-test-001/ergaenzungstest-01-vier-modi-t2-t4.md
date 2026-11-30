# TITANIC-TEST-001 – Ergänzungstest 01: Vier Modi im Zusammenspiel

**Status:** erster manueller Funktionsdurchlauf auf dem Mini-Korpus T2/T4  
**Arbeitszweig:** `fuchs-arbeitsplatz`  
**Grundsatz:** Kein Modus gewinnt. Geprüft wird, welchen Beitrag jeder Modus leistet und was erst durch die Verbindung entsteht.

## 1. Ausgangspunkt: vier zuvor besprochene Funktionsweisen

Die folgenden Bezeichnungen sind vorläufige Funktionsbeschreibungen. Sie legen keine endgültigen technischen Namen oder Implementierungen fest.

### M1 – Vollständiger Speicher / Vollprotokoll
Bewahrt möglichst viel vom ursprünglichen Zusammenhang, einschließlich Kontext, Reihenfolge, Widersprüchen und offenen Stellen.

**Beitrag:** Zusammenhang und historische Entwicklung bleiben sichtbar.  
**Mögliche Grenze:** Informationen sind umfangreich und nicht immer schnell gezielt abrufbar.

### M2 – Fester Kernel-Filter
Wendet stabile, vorab definierte Regeln an. Erfasst die für den Kernbestand notwendigen Aussagen, Herkunft, Zeit, Status und Beziehungen.

**Beitrag:** Verlässliche Grundstruktur und gleichbleibende Mindestfelder.  
**Mögliche Grenze:** Eine starre Regel kann Besonderheiten übersehen, die erst in einer konkreten Aufgabe wichtig werden.

### M3 – Adaptiver Filter
Gewichtet und ordnet Informationen abhängig von Aufgabe, Kontext und aktuellem Bedarf. Er kann für unterschiedliche Fragen unterschiedliche Ausschnitte bereitstellen.

**Beitrag:** Aufgabenbezogene Auswahl und flexible Verdichtung.  
**Mögliche Grenze:** Ohne Rückbindung an den vollständigen Bestand kann relevante Information aus dem Blick geraten.

### M4 – Pause mit Selbstprüfung / erneute Bewertung
Lässt vorläufige Einordnungen offen und prüft sie erneut, wenn neue Informationen, ein anderer zeitlicher Stand oder ein neuer Kontext verfügbar werden.

**Beitrag:** Verhindert vorschnelle Festschreibung; ermöglicht Neubewertung und Korrektur.  
**Mögliche Grenze:** Benötigt einen klaren Auslöser und eine dokumentierte Wiederaufnahme, sonst bleibt die Prüfung liegen.

**Wichtig:** M4 ist funktional eher ein zeitlicher Prüf- und Verarbeitungsmodus als ein eigener Speicher. Wir führen ihn trotzdem als vierten Modus im Versuch, weil er eine eigenständige Aufgabe erfüllt.

## 2. Gemeinsame Ausgangsdaten

Alle vier Modi erhalten dieselbe Mini-Datenbasis:
- T2, *The Washington Times*, 15.04.1912: frühe Meldung, Titanic sei noch schwimmfähig und werde nach Halifax geschleppt; Passagiere seien bereits auf andere Schiffe gebracht worden.
- T4, *The San Francisco Call*, 17.04.1912: Meldung über 868 Gerettete an Bord der *Carpathia*; eine Liste mit 328 Personen (79 Männer, 233 Frauen, 16 Kinder); verbleibende 540, die der Artikel als „known survivors“ bezeichnet; geschätzt wird ihre wahrscheinliche Zusammensetzung; fehlende definitive Nachrichten und zeitweise unterbrochener Funkkontakt.

Die Datenbasis ist ein begrenzter OCR-Arbeitsbestand, keine vollständige Transkription. Die Einzelheiten und Grenzen stehen in [der gemeinsamen Datenbasis](vorversuch-datenbasis-t2-t4.md).

## 3. Gemeinsame Prüfaufgabe

**Frage:** Was lässt sich aus T2 und T4 über den damaligen Nachrichtenstand am 15. und 17. April sagen, welche Angaben bleiben unsicher, und wie soll der Wissensstand nach Eintreffen der späteren Meldung fortgeschrieben werden?

## 4. Erster Funktionsdurchlauf

Dieser Durchlauf bildet die vier Funktionsweisen als getrennte Arbeitsaufträge manuell nach. Es wurden keine vier unabhängigen technischen Agenten oder getrennten Laufzeitinstanzen ausgeführt. Die Ergebnisse sind deshalb ein konzeptioneller Funktionsprototyp, kein Nachweis bereits implementierter Modi.

### M1 – Vollständiger Zusammenhang

- Hält fest, dass am 15. April eine Meldung über eine noch schwimmende und nach Halifax geschleppte Titanic veröffentlicht wurde.
- Bewahrt diese Meldung als Teil der damaligen Nachrichtenlage, obwohl sie später widerlegt wurde.
- Ergänzt den späteren Stand vom 17. April: Die *Carpathia* sei mit Geretteten unterwegs; der Bericht nennt 868 insgesamt, aber nur 328 in einer aufgeschlüsselten Liste.
- Bewahrt den Hinweis auf fehlenden Funkkontakt und fehlende definitive Nachrichten.

**Ergebnisbeitrag:** Die zeitliche Entwicklung und die damalige Unsicherheit bleiben in einem lesbaren Zusammenhang.

### M2 – Fester Kern

Hält die unverzichtbaren Felder je Aussage fest:
- Aussage-ID und Quell-ID,
- Veröffentlichungsdatum,
- Aussageinhalt,
- Bezugsgruppe,
- Status,
- Herkunft und Verweis,
- Beziehung zu anderen Aussagen.

Beispiel:
- T2: „Titanic werde nach Halifax geschleppt“ – damalige Meldung, später widerlegt.
- T4: „868 Gerettete“ – berichtete Gesamtangabe, endgültiger Zahlenstatus hier nicht geprüft.
- T4: „328 gelistete Personen“ – konkret aufgeschlüsselte Teilmenge laut Artikel.
- T4: „540 verbleibende“ – vom Artikel als „known survivors“ bezeichnet, in dieser Passage nicht einzeln aufgelistet.
- T4: Zusammensetzung der 540 – vom Artikel geschätzt; diese Schätzung darf nicht auf die Existenz der Gruppe übertragen werden.

**Ergebnisbeitrag:** Einzelangaben können gezielt gefunden und mit ihrem Status weitergegeben werden, ohne den Zusammenhang als einzige Darstellungsform zu benötigen.

### M3 – Aufgabenbezogene Auswahl

Für die gemeinsame Frage wählt der adaptive Filter unterschiedliche Ausschnitte:
- Für „Was wurde am 15. April gemeldet?“: T2 und dessen damaliger Status.
- Für „Was war am 17. April bekannt?“: T4, die Carpathia-Meldung und die ausdrücklich offenen Angaben.
- Für „Wie belastbar sind die Zahlen?“: Trennung von 868 Gesamtangabe, 328 gelisteten Personen und 540 vom Artikel als „known survivors“ bezeichneten Personen; zusätzlich Kennzeichnung der geschätzten Zusammensetzung.
- Für „Was hat sich verändert?“: zeitlicher Vergleich T2/T4, ohne die frühere Meldung umzuschreiben.

**Ergebnisbeitrag:** Dieselbe Datenbasis kann je nach Frage anders zusammengestellt werden. Der adaptive Ausschnitt muss jedoch auf M1/M2 zurückverweisen, damit Auswahl nicht mit Vollständigkeit verwechselt wird.

### M4 – Pause und erneute Bewertung

- T2 wird zunächst als damalige Meldung mit vorläufigem Wahrheitsstatus gespeichert.
- Mit Eingang von T4 wird geprüft, ob die frühere Lagebeschreibung weiter haltbar ist.
- Die zentrale Schlepp- und Schwimmfähigkeitsbehauptung aus T2 wird als später widerlegt markiert.
- Die Zahlen aus T4 werden nicht endgültig bestätigt, nur weil sie später datiert sind.
- Die 540 bleiben als Quellenbehauptung „known survivors“ erhalten; geschätzt wird ihre wahrscheinliche Zusammensetzung. Die 868 bleiben in diesem Versuch eine berichtete Gesamtangabe.
- Offene Fragen werden nicht automatisch geschlossen. Sie bleiben für spätere Quellen T1, T3 und T5 prüfbar.

**Ergebnisbeitrag:** Der Wissensstand kann sich ändern, ohne dass historische Aussagen oder frühere Unsicherheiten gelöscht werden.

## 5. Ergänzungs- und Übergabematrix

| Übergabe / Zusammenspiel | Was wird beigetragen? | Was muss erhalten bleiben? |
|---|---|---|
| M1 → M2 | Vollständiger Kontext und zeitliche Einbettung | Herkunft, Reihenfolge, Originalaussage |
| M2 → M1 | Präzise Aussage-IDs, Status und Verweise | Zusammenhang darf nicht auf einzelne Felder schrumpfen |
| M1/M2 → M3 | Breiter Bestand plus strukturierte Suchpunkte | Auswahl muss auf den Gesamtbestand zurückverweisen |
| M3 → M1/M2 | Aufgabenrelevante Ausschnitte und erkannte Lücken | Nicht ausgewählte Inhalte bleiben bestehen |
| M1/M2/M3 → M4 | Vorläufige Einordnungen und offene Fragen | Zeitstempel, ursprünglicher Status und Änderungsgrund |
| M4 → M1/M2/M3 | Neubewertungen und neue Prüfaufträge | Alte Stände bleiben historisch nachvollziehbar |
| Alle Modi ↔ Domino | Überschneidungen, Beziehungen, Widersprüche und Ableitungen | Jede Verbindung erhält Quellenbezug und Unsicherheitsstatus |

Die Matrix beschreibt zunächst sinnvolle Übergaben. Sie behauptet nicht, dass diese Schnittstellen bereits technisch implementiert sind.

## 6. Was entsteht erst durch die Verbindung?

Am Mini-Korpus zeigt sich ein möglicher Ergänzungseffekt:

1. M1 bewahrt die historische Erzählung: Was wurde wann berichtet?
2. M2 macht die Aussagen einzeln auffindbar und hält ihre Status sauber auseinander.
3. M3 stellt für eine konkrete Frage genau die relevanten Ausschnitte zusammen.
4. M4 prüft nach neuen Informationen, ob frühere Einordnungen geändert werden müssen.
5. Domino kann die Verbindungen zwischen den Beiträgen nachvollziehbar darstellen, ohne die Modi zu einem Einheitsformat zu zwingen.

**Gemeinsamer Nutzen:** Der Zusammenhang bleibt erhalten, Einzelinformationen werden gezielt zugänglich, die Auswahl passt sich der Aufgabe an und spätere Erkenntnisse können den Stand korrigieren, ohne die Historie zu überschreiben.

Das ist eine begründete Funktionshypothese aus dem manuellen Durchlauf. Ob sie in einer technischen Umsetzung zuverlässig und mit vertretbarem Aufwand funktioniert, ist noch offen.

## 7. Offene Fragen

- Wie wird M4 konkret ausgelöst: durch neue Information, Zeitablauf, Widerspruch oder explizite Anfrage?
- Welche Informationen muss M3 immer mitführen, damit die Auswahl nicht irreführend wird?
- Welche Felder sind im M2-Kern zwingend und welche optional?
- Wann ist eine Wiederholung in M1/M2 eine nützliche Kontrollredundanz?
- Wie kann Domino eine mögliche Ergänzung vorschlagen, ohne eigenmächtig Inhalte zu löschen oder Status hochzustufen?
- Wie lassen sich Übergaben technisch so gestalten, dass nicht jedes Mal der gesamte Bestand kopiert werden muss?

## 8. Status und nächster Schritt

**Status:** TEILWEISE – Funktionsprofile und ein erster manueller Zusammenspiel-Durchlauf sind dokumentiert; keine getrennten technischen Modi ausgeführt.

**Nächster sinnvoller Schritt:** Eine einzige gezielte Übergabe genauer prüfen: M3 wählt für eine konkrete Frage einen kleinen Ausschnitt aus, M2 prüft dessen Herkunft und Vollständigkeit, M1 stellt den ursprünglichen Zusammenhang wieder her, und M4 bewertet den Ausschnitt nach Eintreffen einer neuen Quelle erneut. Domino dokumentiert dabei nur die nachweisbaren Verbindungen.

Keine große Testserie, bevor dieser kleine Übergabefall verständlich und reproduzierbar ist.
