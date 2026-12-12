# DOMINO-SCHEMA – Vorlagen und Implementierung

**Schema-Version:** 1.2.0  
**Stand:** 2026-12-06  
**Status:** Arbeitsstandard, noch nicht empirisch validiert

## Dateien

- [Grundstandard und Erklärdiagramme](../../experiments/domino-effizienz-001/DOMINO-GRUNDSTANDARD-1.0.md)
- [Cluster-Vorlage](cluster.template.yaml)
- [Datensatz-Vorlage](record.template.yaml)
- [Merkmalscode und Klassifikationsachsen](DOMINO-KLASSIFIKATION-001.md)
- [Dateiadresse und Lebenszyklus für Agenten](DOMINO-ADRESS-UND-LEBENSZYKLUS-001.md)
- [Dateiadress-Vorlage mit Name, Beschreibung, Kategorie und Beziehungsreferenzen](file-address.template.yaml)
- [Link-/HPR-Vorlage](link.template.yaml)
- [Handlungsempfehlungs-Vorlage](action.template.yaml)
- [Register der ersten gestempelten Einträge](register.yaml)

## Anwendung

1. Für jedes neue Objekt eine freie ID aus dem Register vergeben.
2. Originaldatei unverändert sichern.
3. Metadatenkopf mit Pflichtfeldern ausfüllen.
4. Direkte Quellen (Bezugsdateien 1. Grades) eintragen.
5. Links als eigene Objekte mit Quelle, Ziel und Herkunft anlegen.
6. Cluster enthalten Referenzen, nicht unnötige Kopien.
7. Handlungsempfehlungen eigenständig speichern und aus vielen Clustern referenzieren.
8. Unbekannte Angaben leer/UNBEKANNT lassen. Keine Werte erfinden.
9. Hash nur nach tatsächlicher Berechnung eintragen.
10. Merkmalscode nach der zentralen Klassifikationsregel vergeben und jede Änderung historisieren.
11. Dateinamen aus Inhaltsadresse, Prüfcode und Lebenszyklusdaten nach DOMINO-ADRESS-UND-LEBENSZYKLUS-001 bilden.
12. Schemaänderungen versionieren und rückwärtskompatibel halten.

## IDs

Kanonische Form: `DOMINO-EFFIZIENZ-001/<TYPE>/<NUMBER>`.  
Die Kurzform ist nur innerhalb des Projekt-Namespace eindeutig. Für Offline-Beiträge vorläufig `TMP/<SYSTEM>/<LOCAL-ID>` verwenden.

## Stempelstatus

Erkenntnisstatus, Bearbeitungsstatus, Herkunft und Merkmalscode sind getrennte Felder. Der Merkmalscode wird zusätzlich aus N/R/B/O/W gebildet und mit Prüfumfang und Belegreferenzen historisiert. Sie dürfen nicht zu einem einzigen Status vermischt werden.

## Wichtiger Schutz

Die Originalquelle ist Beleg dafür, was aufgezeichnet wurde, nicht automatisch Beleg dafür, dass der Inhalt wahr ist. Domino-Sichten sind abgeleitete Ansichten und dürfen Originale nicht ersetzen.
