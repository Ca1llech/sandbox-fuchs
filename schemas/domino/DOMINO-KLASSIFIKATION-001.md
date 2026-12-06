# DOMINO-KLASSIFIKATION-001
## Merkmalscode für Datensätze

**Version:** 1.0.0  
**Datum:** 2026-12-06  
**Status:** Arbeitsregel, vorläufig  
**Geltungsbereich:** DOMINO-EFFIZIENZ-001 und kompatible DOMINO-Implementierungen

## 1. Zweck

Jeder Datensatz erhält neben seiner eindeutigen ID einen kompakten, maschinenlesbaren Merkmalscode. Der Code zeigt auf einen Blick, welche Prüf- und Erkenntniseigenschaften für diesen Datensatz festgestellt wurden.

Die Kennzeichnung soll so schnell lesbar und eindeutig sein wie eine ISBN als Identifikator. Sie ist aber **nicht selbst die Identität des Datensatzes**: Die stabile ID bleibt unverändert, während Merkmale sich durch neue Prüfungen ändern können.

Beispiel für die sichtbare Stempelzeile:

`REC-000001 | N+ R0 B+ O+ W0`

Die vollständigen Bedeutungen, Belege, Prüfumfänge, Zeitpunkte und Prüfer stehen in den Metadaten. Der Kurzcode ist ein Wegweiser, kein Ersatz für die Belege.

## 2. Erste Merkmalsachsen

| Code | Merkmal | `+` | `-` | `?` | `0` |
|---|---|---|---|---|---|
| N | Nachvollziehbarkeit | Herleitung und Quellenpfad nachvollziehbar | im geprüften Umfang nicht nachvollziehbar | unklar / teilweise ungeklärt | noch nicht geprüft |
| R | Reproduzierbarkeit | unter dokumentierten Bedingungen reproduziert | unter dokumentierten Bedingungen nicht reproduzierbar | Ergebnis uneindeutig | noch nicht geprüft |
| B | Beleglage | geeignete Belege sind verknüpft | im geprüften Umfang keine geeigneten Belege vorhanden | Beleglage unklar oder widersprüchlich | noch nicht geprüft |
| O | Offene Punkte | mindestens eine relevante offene Frage besteht | im dokumentierten Prüfumfang keine offene Frage registriert | Status der offenen Punkte unklar | noch nicht geprüft |
| W | Widerspruch | relevanter Widerspruch festgestellt | im dokumentierten Prüfumfang kein Widerspruch gefunden | Widerspruchslage ungeklärt | noch nicht geprüft |

Die Achsen sind unabhängig. Ein Datensatz kann zugleich nachvollziehbar und nicht reproduziert sein; er kann Belege enthalten und dennoch offene Fragen oder Widersprüche aufweisen.

`O-` und `W-` bedeuten niemals absolute Vollständigkeit oder universelle Widerspruchsfreiheit. Sie gelten nur für den ausdrücklich dokumentierten Prüfumfang.

## 3. Syntax

Kanonische Reihenfolge:

`N<status>-R<status>-B<status>-O<status>-W<status>`

Kurzform für die Anzeige:

`N+ R0 B+ O+ W0`

Zulässige Statuszeichen: `+`, `-`, `?`, `0`.

- `+`: Merkmal im dokumentierten Umfang erfüllt / vorhanden
- `-`: Merkmal im dokumentierten Umfang nicht erfüllt / nicht vorhanden
- `?`: ungeklärt oder uneindeutig
- `0`: noch nicht geprüft

Fehlende Angaben werden nicht stillschweigend als negativ oder positiv interpretiert. Ein neuer Datensatz startet für alle noch nicht geprüften Achsen mit `0`.

## 4. Pflicht-Metadaten zum Code

Jede Änderung des Merkmalscodes wird als neue Klassifikationsrevision protokolliert:

- `classification_code`: aktueller Kurzcode
- `classification_version`: fortlaufende Revision, beginnend bei 1
- `classified_at`: Datum/Zeit der Einordnung
- `classified_by`: Person oder System
- `scope`: was tatsächlich geprüft wurde
- `basis_refs[]`: Quellen, Protokolle oder Test-IDs, die die Einstufung tragen
- `classification_note`: knappe Begründung je Änderung

Frühere Codes werden nicht überschrieben oder gelöscht. Die aktuelle Anzeige ist eine abgeleitete Sicht auf die Klassifikationshistorie.

## 5. Trennung von Identität, Inhalt und Klassifikation

- `record_id` bleibt stabil und unveränderlich.
- Titel und Anzeigename dürfen den aktuellen Merkmalscode zeigen.
- Der Merkmalscode ist veränderlich und darf deshalb nicht Bestandteil der kanonischen ID sein.
- Ein Codewechsel erzeugt keine neue Datensatzidentität.
- Eine neue, eigenständige Aussage oder ein neuer Test erhält dagegen einen eigenen Datensatz und wird verknüpft.
- Der Code bewertet die dokumentierte Erkenntnislage, nicht den Wert oder die Glaubwürdigkeit einer Person oder eines KI-Systems.

## 6. Erweiterung

Neue Merkmalsachsen werden nur zentral registriert und mit eindeutiger Bedeutung, Werteskala, Geltungsbereich und Rückwärtskompatibilitätsregel ergänzt. Systeme dürfen keine eigenen gleichlautenden Kürzel mit anderer Bedeutung einführen.

Unbekannte Zusatzachsen bleiben erhalten, werden aber von älteren Systemen nicht umgedeutet.

## 7. Schutzregel

Der Merkmalscode darf niemals allein zur automatischen Hochstufung einer Aussage auf `BESTAETIGT` führen. Erkenntnisstatus, Bearbeitungsstatus, Herkunft und Merkmalscode bleiben getrennte, miteinander verknüpfte Angaben.
