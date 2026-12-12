# DOMINO-ADRESS-UND-LEBENSZYKLUS-001
## Vollständiger Dateiname, Inhaltsadresse und Verwaltungszyklus

**Version:** 1.1.0  
**Datum:** 2026-12-06  
**Status:** Arbeitsstandard, vorläufig  
**Geltungsbereich:** DOMINO-Dateien und Agenten-Navigation

## 1. Grundsatz

Jede Datei erhält einen eindeutigen, maschinenlesbaren Namen. Der Name enthält die inhaltliche Adresse in der Architektur sowie die wichtigsten Verwaltungsmerkmale. Ein Agent soll die Datei bereits anhand des Namens einordnen, filtern und ihren nächsten Bearbeitungsschritt erkennen können.

Der Dateiname ist ein lesbarer Index. Die vollständigen Felder und Bedeutungen stehen zusätzlich im Dateikopf. Bei Abweichungen gilt: stabile Objekt-ID und strukturierte Metadaten sind maßgeblich; der Dateiname wird kontrolliert daraus erzeugt.

## 2. Inhaltsadresse: Wo gehört die Information hin?

Hierarchie:

`UMLAUFBAHN > CLUSTER > UNTERKATEGORIE > OBJEKTART`

Beispiel aus dem Architekturmodell:

- Umlaufbahn: `ORB-C`
- Cluster: `CL-ZAHN`
- Unterkategorie: `UK-BACKENZAHN`
- Objektart: `T-REC` (Datensatz)

Die Kategorien werden zentral in einem Kategorienregister geführt. Bereits bestehende Kategorien werden übernommen und nicht ohne Grund umbenannt. Neue Kategorien erhalten eine eindeutige ID, einen Namen, eine übergeordnete Kategorie und einen Status. Gleiche Namen an verschiedenen Stellen bleiben durch ihre vollständige Pfadadresse unterscheidbar.

Die Hierarchie darf erweitert werden: weitere Unterkategorien, Unter-Unterkategorien oder Querverweise. Ein Objekt hat genau eine primäre Inhaltsadresse, kann aber über zusätzliche Referenzen in mehreren Clustern und Kontexten auftauchen. Verknüpfungen erzeugen keine unnötigen Dateikopien.

## 3. Dateinamensyntax

Kanonisches Muster:

`ORB-<ID>__CL-<ID>__UK-<ID>__T-<TYP>__ID-<OBJEKT-ID>__AN-<YYYYMMDD>__PRF-<CODE>__ST-<STATUS>__WV-<DATUM-ODER-NA>__VS-<DATUM-ODER-NA>__DEL-<DATUM-ODER-NA>__N-<KURZNOTIZ>.<EXT>`

Beispiel:

`ORB-C__CL-ZAHN__UK-BACKENZAHN__T-REC__ID-REC000123__AN-20261206__PRF-N+R0B+O+W0__ST-CHK__WV-20270106__VS-NA__DEL-NA__N-KAUFLAECHE.yaml`

Bedeutung:

- `ORB`: Umlaufbahn / oberste Kategorie
- `CL`: Cluster
- `UK`: Unterkategorie; bei tieferen Ebenen `UK2`, `UK3` usw.
- `T`: Objektart, z. B. REC, CL, LNK, ACT, SRC, TASK
- `ID`: stabile Objekt-ID, unabhängig vom Dateinamen
- `AN`: Anlagedatum
- `PRF`: kompakter Prüf-/Erkenntniscode nach DOMINO-KLASSIFIKATION-001
- `ST`: Bearbeitungs-/Lebenszyklusstatus
- `WV`: Wiedervorlagedatum
- `VS`: Datum der letzten tatsächlichen Verschiebung
- `DEL`: vorgesehenes Löschdatum oder tatsächliches Löschdatum gemäß Löschstatus
- `N`: kurze Notiz als Suchhilfe, keine vollständige Inhaltsbeschreibung

Fehlende oder nicht anwendbare Datumswerte werden als `NA` geführt. Unbekannte Werte werden nicht erfunden. Datumsformat im Namen ist immer `YYYYMMDD`; im Dateikopf ISO 8601.

## 4. Prüfcode und Bearbeitungsstatus sind verschieden

`PRF` enthält ausschließlich den Merkmalscode N/R/B/O/W. Er beschreibt die dokumentierte Prüf- und Beleglage.

`ST` beschreibt, was mit der Datei gerade geschieht:

| Code | Bedeutung |
|---|---|
| NEW | neu aufgenommen |
| WORK | in Bearbeitung |
| CHK | geprüft |
| HOLD | zurückgestellt |
| DUE | Wiedervorlage fällig |
| DONE | Aufgabe abgeschlossen |
| ARCH | dauerhaft archiviert |
| DELQ | Löschung vorgemerkt |
| DELETED | gelöscht; nur Tombstone/Verlaufsvermerk bleibt, falls erforderlich |

`DONE` bedeutet nicht automatisch, dass eine Wissensdatei gelöscht wird. Aufgaben- und temporäre Arbeitsdateien können nach Erledigung gelöscht werden, wenn sie keine Quelle, keinen Beleg, keine Entscheidung und keinen notwendigen Verlauf enthalten. Forschungsoriginale, Belege, bestätigte Entscheidungen und referenzierte Wissensanker werden nicht automatisch gelöscht.

## 5. Verwaltungsdaten im Dateikopf

Jede Datei führt mindestens:

- `address.orbit_id`
- `address.cluster_id`
- `address.subcategory_id`
- `address.path[]`
- `object_type`
- `object_id` (stabil)
- `dates.created_at`
- `dates.last_checked_at`
- `dates.review_due_at`
- `dates.last_moved_at`
- `dates.deletion_due_at`
- `dates.deleted_at`
- `lifecycle.status`
- `lifecycle.deletion_policy`
- `lifecycle.deletion_reason`
- `lifecycle.previous_locations[]`
- `classification.code`
- `classification.revision`
- `classification.scope`
- `classification.basis_refs[]`
- `note`

Jede Verschiebung, Wiedervorlage, Statusänderung und Löschentscheidung wird als datiertes Ereignis protokolliert. Der Dateiname zeigt den jeweils aktuellen Stand; die Ereignishistorie bewahrt den Weg dorthin.

## 6. Verschieben, Wiedervorlage und Löschung

- Verschieben ändert die Inhaltsadresse nur dann, wenn sich die inhaltliche Zuordnung ändert. Reine Speicherortänderung wird ebenfalls protokolliert.
- Bei jeder tatsächlichen Verschiebung wird `last_moved_at` aktualisiert; vorherige Speicherorte bleiben in `previous_locations[]`.
- Wiedervorlage ist ein Datum oder `NA`; bei Fälligkeit wird der Status `DUE`.
- Temporäre Aufgaben-/Zwischendateien dürfen nach Erledigung und Prüfung ihrer Referenzen gelöscht werden.
- Vor Löschung prüft der Agent: Ist die Datei Originalquelle, Beleg, einziger Träger einer Information, Ziel eines Links, Teil einer Entscheidung oder für Wiederherstellung nötig? Wenn ja, keine physische Löschung.
- Für gelöschte oder ersetzte Dateien bleibt bei Bedarf ein Tombstone mit ID, Löschdatum, Grund und Nachfolger-Referenz bestehen. Keine stillen kaputten Links.
- Löschdatum und Löschstatus dürfen nicht vorweggenommen werden: `deletion_due_at` ist geplant; `deleted_at` wird erst nach tatsächlicher Löschung gesetzt.

## 7. Agentenablauf

1. Dateiname und Dateikopf lesen.
2. Inhaltsadresse gegen das Kategorienregister prüfen.
3. Objekt-ID und Referenzen auf Eindeutigkeit und Auflösbarkeit prüfen.
4. Prüfcode und Bearbeitungsstatus getrennt interpretieren.
5. Wiedervorlage und Löschregel auswerten.
6. Vor jeder Verschiebung oder Löschung Referenzen und Schutzregeln prüfen.
7. Nach einer Änderung Dateiname und Dateikopf synchron aktualisieren.
8. Änderung mit Zeit, Agent, Grund und vorherigem Zustand protokollieren.

## 8. Schutzregeln

- Der Dateiname ersetzt weder den Inhalt noch den Beleg.
- Der Prüfcode ist keine Wahrheitsgarantie.
- Die Objekt-ID bleibt bei Umbenennung und Verschiebung stabil.
- Originale werden nicht überschrieben, nur weil eine neue Zusammenfassung entsteht.
- Unbekannte Kategorien oder Felder werden als unbekannt erhalten, nicht frei interpretiert.
- Physische Löschung ist nur für ausdrücklich löschbare Objekte nach Referenzprüfung zulässig.

## 9. Ergänzung 1.1.0: einheitlicher Dateistempel und Beziehungen

Der allgemeine Dateistempel wird durch die Vorlage file-address.template.yaml abgebildet. Er ergänzt die fachliche Inhaltsadresse um eine eindeutige Benennung, Beschreibung, Kategorie, Herkunft und explizite Beziehungsreferenzen.

Zusätzliche Felder:
- name: eindeutiger Name bzw. Anzeigename der Datei;
- description: knappe Beschreibung von Inhalt und Zuständigkeit;
- category.category_id / category.category_name: fachliche Kategorie; die vollständige Hierarchie bleibt zusätzlich in address.path erhalten;
- provenance.created_by: ursprünglicher Ersteller;
- provenance.source_refs: unmittelbare Quellen, also „kommt von“;
- provenance.derived_from: Ableitungsursprünge;
- relations.incoming_link_refs: eingehende Beziehungen;
- relations.outgoing_link_refs: ausgehende Beziehungen.

Die Beziehungsreferenzen zeigen auf eigenständige Linkobjekte nach link.template.yaml. Das Linkobjekt enthält source_ref, target_ref, relation_type, direction, Herkunft und Belegreferenzen. Damit werden „kommt von“, „geht zu“ und „Beziehung“ eindeutig ausgedrückt, ohne dieselbe Beziehung in mehreren Dateien mit abweichenden Angaben zu duplizieren.

Für Datensätze gelten die entsprechenden Felder in record.template.yaml. title bleibt aus Gründen der Rückwärtskompatibilität erhalten; name ist das explizite Namensfeld. Bei einer Migration bestehender Datensätze werden vorhandene IDs und Inhalte nicht geändert. Fehlende Angaben bleiben offen, bis sie geprüft sind.

**Changelog 1.1.0:** Name, Beschreibung, Kategorie, Ersteller/Herkunft sowie eingehende und ausgehende Linkreferenzen als Felder des allgemeinen Dateistempels ergänzt. Bestehende IDs und Linkobjekte bleiben unverändert.
