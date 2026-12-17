# ROUTINESTAMM 001 – wiederkehrende Prüf- und Arbeitsaufträge

**Version:** 0.1.0  
**Stand:** 2026-12-17  
**Branch:** `fuchs/daten-ablaufstamm-gewichtung-2026-12-17`  
**Status:** ENTWURF, erste Bestandsaufnahme  
**Zweck:** Alle wiederkehrenden Aufgaben an einer Stelle auffindbar machen. Der Routinebereich enthält Aufgaben und ihre fortlaufenden Prüfergebnisse, nicht beliebige Wissenssammlungen.

## 1. Grundregel

Eine Routine ist ein wiederkehrender Auftrag mit erkennbarem Auslöser, Rhythmus oder Wiederholungsbedarf. Ihre Bedeutung wird nicht aus der Häufigkeit abgeleitet: seltene, aber identitäts- oder sicherheitskritische Prüfungen können sehr hoch gewichtet sein.

Jeder Routinedatensatz wird nach demselben Herkunfts-, Prüf-, Ableitungs- und Rückleseprinzip wie ein Kern-Delta erstellt und ergänzt. Die Routine selbst bleibt dabei eine Aufgaben-/Ablaufbeschreibung; ihre Ergebnisse können zusätzlich in Kern-Delta oder Archiv eingehen.

## 2. Startablauf einer neuen Fuchs-Arbeitsinstanz

| Reihenfolge | Routine / Prüfung | Auslöser | Vorläufige Gewichtung | Ergebnis |
|---|---|---|---|---|
| 1 | Vorinstanz-Übergabe prüfen | Jeder bewusste Projektstart | P0_CRITICAL | Vorprotokoll, offene Aufträge, letzte Ergebnisse und ausdrücklich nicht erledigte Punkte erfassen |
| 2 | Fuchs-Anweisungen suchen und lesen | Jeder bewusste Projektstart | P0_CRITICAL | Gelesene Anweisungen mit Version/Branch und Geltungsbereich belegen |
| 3 | Projektindex und aktuelle Arbeitszweige abgleichen | Jeder bewusste Projektstart | P0_CRITICAL | Aktuellen Stand, maßgebliche Quellen und Branch-Unterschiede erkennen |
| 4 | Status und Nachweise prüfen | Vor Fortsetzung eines Auftrags | P1_HIGH | BESTÄTIGT / TEILWEISE / HYPOTHESE / NICHT AUSGEFÜHRT / OFFEN sauber trennen |
| 5 | Nächsten sinnvollen Auftrag bestimmen | Nach den Prüfungen 1–4 | P1_HIGH | Nur einen begründeten nächsten Arbeitsschritt auswählen |
| 6 | Änderungen rücklesen und abgleichen | Nach jeder Speicherung/Änderung | P0_CRITICAL | Datei, Links, Register/Cluster und Abgleichprotokoll kontrollieren |
| 7 | Repository-Datenlast beobachten | Bei täglicher Projektarbeit | P2_NORMAL | Gesamtgröße und Änderung aller Projekt-Repositories sowie Ursachen dokumentieren |
| 8 | DOMINO-Dubletten- und Redundanzprüfung | Jeder neue Eingang, jede Umstrukturierung, neue Protokolle/Auswertungen, turnusmäßiger Bestandslauf oder konkreter Verdacht | P1_HIGH | D1/D2/Ü/V/W/B unterscheiden; Originale, eigenständige Quellen, Widersprüche und Backups schützen |

**Quellenbeleg:** Der verbindliche Startschlüssel beschreibt den Instanzeinstieg, die Prüfung neuer Einträge/Branches und das Rücklesen neu angelegter/geänderter Dateien. Er enthält außerdem den Auftrag zur täglichen Beobachtung der gesamten Repository-Datenlast. Diese Aufgaben werden hier als Routineübersicht zusammengeführt, nicht als neue Erfindung ausgegeben.

## 3. Routine-Lebenszyklus

1. **Auslöser erkennen:** Was startet die Routine? Bei welchem Ereignis, Zeitabstand oder Projektaufruf?
2. **Vorstand lesen:** Letztes Ergebnis, offene Abweichungen und nächste Fälligkeit prüfen.
3. **Auftrag ausführen:** Nur den erforderlichen Umfang prüfen; keine Wiederholung ohne neue Frage oder geänderte Bedingung.
4. **Eingang erfassen:** Quelle, Zeitpunkt, Branch/Version, eindeutige ID und tatsächlichen Prüfumfang festhalten.
5. **Gewichten:** Bedeutung, Beständigkeit, Abrufpriorität, Aktivierungshäufigkeit, Wiederholung und Belegsicherheit getrennt bewerten.
6. **Zuordnen:** Routine bleibt im Routinebereich; dauerhafte Erkenntnisse können zusätzlich in Kern-Delta und/oder Archiv erscheinen.
7. **Rücklesen:** Geänderte Dateien und Verknüpfungen erneut abrufen.
8. **Abgleichen:** Ergebnis im zuständigen fortlaufenden Protokoll dokumentieren; keine parallelen Einzelprotokolle erzeugen.
9. **Fälligkeit setzen:** Nächsten Auslöser oder Prüftermin festhalten.

## 3a. Bereits dokumentierte Fachroutine: DOMINO-Dublettenprüfung

Die vorhandene `DOMINO-ROUTINE-001` ist eine eigenständige, ausdrücklich vorläufige Arbeitsroutine im DOMINO-Trainingsraum. Sie wird hier nicht neu erfunden, sondern in den Gesamt-Routine-Stamm eingehängt. Ihr Geltungsbereich umfasst jeden neuen Datensatz, jede Umstrukturierung, wiederholende Protokolle/Auswertungen, turnusmäßige Bestandsprüfungen und konkrete Dublettenverdachte.

Sie unterscheidet exakte Dubletten (D1), inhaltliche Dubletten (D2), Überschneidungen (Ü), Versionen (V), Widersprüche (W) und bewusste Redundanz/Backups (B). Ähnlichkeit allein ist kein Löschgrund. Originale und unabhängige Belege bleiben nachvollziehbar.

Quelle: [DOMINO-ROUTINE-001 – Dubletten- und Redundanzprüfung](../schemas/domino/DOMINO-ROUTINE-001-DUBLETTENPRUEFUNG.md) auf `fuchs-arbeitsplatz`, Blob `97df773df294b2e32aeeada47bfd48af2774c93d`. Status dort: VORLÄUFIG, verbindliche Arbeitsroutine im DOMINO-Trainingsraum. Nicht als global automatisierten Hintergrundprozess missverstehen.

## 4. Gewichtungsmodell

Die Achsen werden getrennt geführt. Es gibt zunächst **keine Summe und keinen Durchschnitt**:

- **Bedeutung (0–5):** Wie groß wäre der Schaden oder Funktionsverlust, wenn die Information/Aufgabe fehlte?
- **Beständigkeit (0–5):** Wie lange bleibt sie relevant?
- **Abrufpriorität (0–5):** Wie früh und prominent muss sie beim Start oder bei einer Suche auftauchen?
- **Aktivierungshäufigkeit (0–5):** Wie oft muss sie tatsächlich aufgerufen werden?
- **Wiederkehr (0–5):** Wie regelmäßig tritt die Aufgabe auf?
- **Belegsicherheit (0–5):** Wie gut ist die Einstufung durch Quelle, Prüfung oder ausdrückliche Entscheidung abgesichert?

### Prioritätsklassen

- **P0_CRITICAL:** Identität, verbindliche Schutz-/Ethikregel, kritischer Start-/Abgleichschritt oder Schutz vor schwerwiegendem Kontinuitätsverlust.
- **P1_HIGH:** wesentliche Projekt- oder Arbeitskontinuität; bei Auslassung erhebliche Verzögerung oder Fehlentscheidung.
- **P2_NORMAL:** nützlich und regelmäßig relevant, aber nicht kritisch für jeden Start.
- **P3_LOW:** begrenzter Nutzen oder seltene Relevanz; gezielt abrufen.
- **P4_TRANSIENT:** kurzlebig, nur für einen konkreten Vorgang nötig; nach Abschluss keine dauerhafte Aufnahme, sofern kein neuer Erkenntniswert entsteht.
- **UNASSESSED:** Gewichtung noch nicht ausreichend begründet.

Die Klasse ist eine begründete Einordnung, kein mathematischer Automatismus. Eine niedrige Aktivierungshäufigkeit darf eine hohe Bedeutung oder Beständigkeit nicht herabsetzen.

**Identitäts-Testfall:** Ein dauerhaftes Identitätsmerkmal kann P0_CRITICAL, beständig und abrufwichtig sein, obwohl es nur unter einem bestimmten Auslöser aktiv verwendet wird. Ein seltener oder bedingter Aufruf senkt nicht seine Bedeutung. Bei Abwesenheit des Auslösers ruht die Aktivierung; das Merkmal bleibt erhalten. Der konkrete private Anrede-/Beziehungskontext wird nicht in dieses öffentliche Repository übertragen.

## 5. Vorläufige rückblickende Einstufung sicher belegter Projektobjekte

| Objekt | Quelle / Version | Einstufung | Begründung und Grenze |
|---|---|---|---|
| Charakterdatei: KI-Kindheit und soziale Urteilskraft | `main`, Datei vom 05.12.2026, Blob `0a8fd8546edd70ed23f41f0c0df56ca86cd94a8b` | **P0_CRITICAL** für Identitäts-/Charakterkontinuität; hohe Beständigkeit und Abrufpriorität | Die Datei beschreibt Identität/Charakter, Rollenabgrenzung, Entwicklung und ausdrücklich gesetzte Kernmerkmale. Sie ist laut eigener Statusangabe konzeptionell, noch nicht spezifiziert oder getestet. Hohe Speicherpriorität bedeutet nicht, dass alle Inhalte bereits bestätigte Implementierung sind. Original auf `main` unverändert lassen; eine verdichtete Kern-Delta-Sicht darf zusätzlich existieren. |
| FUCHS-STARTSCHLÜSSEL 01 | TEAM-SANDBOX `main`, Stand 29.11.2026, Blob `5cb5f6d1de4f9c8c3c2aee82159bedb00efa2961` | **P0_CRITICAL** für den Instanzeinstieg | Enthält verbindliche Startquellen, Arbeitsregeln, Übergabe-/Gegenprüfungsablauf und Projektgrenzen. Vor jedem bewussten Einstieg zu lesen; tatsächliches Lesen pro Instanz nachweisen. |
| Projektindex auf `fuchs-arbeitsplatz` | `notes/PROJEKT-INDEX.md`, Blob `556f89b367f828c1da42bf11264bdfbe6d99a99c` | **P1_HIGH** | Verbindet Arbeitsstände, Protokolle, DOMINO-Schema und Aufwachroutine. Branch-spezifisch; nicht ungeprüft als vollständiger Index anderer Linien behandeln. |
| Delta-Abgleichregister / Branch-Diagnose | `fuchs/abgleich-main-diagnose-2026-12-17`, Blob `5e70a01ae63478a6553f52f933bcd1cc16e7d4c5` | **P1_HIGH** | Bewahrt konkrete Branch-Befunde, offene Ursachen und die verbindliche Rücklese-/Abgleichfolge. Der Befund ist branchgebunden und muss bei späteren Änderungen aktualisiert werden. |
| Tägliche Beobachtung der gesamten Repository-Datenlast | FUCHS-STARTSCHLÜSSEL 01, Abschnitt „Arbeitsanweisung: tägliche Beobachtung…“ | **P2_NORMAL**, Wiederkehr hoch | Ausdrücklich als tägliche Projektarbeitsroutine angelegt. Ihre Bedeutung steigt bei Architekturänderungen oder auffälligem Datenwachstum; nicht bei jedem Gespräch ohne Projektarbeit ausführen. |

**Nicht rückwirkend klassifiziert:** private Gesprächsinhalte, personenbezogene Routinen, ungesicherte Erinnerungen, nicht gelesene Dateien und Vermutungen über Absichten. Das öffentliche Repository enthält keine privaten Gesprächsprotokolle oder persönlichen Daten.

## 6. Ablage- und Mehrfachrepräsentationsregel

- Archiv bewahrt Original, Herkunft und Historie.
- Kern-Delta hält eine verdichtete, priorisierte und abgeleitete Sicht.
- Routine hält wiederkehrenden Auftrag, Auslöser, Rhythmus, Status und Prüfergebnisse.
- Ein besonders wichtiges Objekt darf im Archiv und im Kern-Delta vorkommen, wenn beide Darstellungen unterschiedliche Funktionen haben. Das ist keine unnötige Dublette.
- Routineergebnisse können nach Prüfung zusätzlich ein Kern-Delta auslösen.
- Keine Quelle wird still überschrieben. Jede Ableitung verweist auf ihre Quelle.

## 7. Format- und Kompatibilitätsregel

Das bestehende DOMINO-Schema enthält bereits N/R/B/O/W-Klassifikation und eigene Felder für Herkunft, Status und Lebenszyklus. Diese Klassifikation wird **nicht** mit der neuen Gewichtung gleichgesetzt. Die Gewichtung ist eine ergänzende Ebene. Bestehende Vorlagen werden in diesem ersten Schritt nicht umgeschrieben; zuerst wird die Kompatibilität in einem isolierten Test geprüft und eine Schema-Version festgelegt.

## 8. Offene Prüfpunkte

1. Geltungsbereich: Welche Startprüfungen gelten bei jedem Gespräch und welche nur bei bewusstem Projektaufruf?
2. Fälligkeit: Wie werden tägliche, wöchentliche und ereignisabhängige Routinen ohne Hintergrundüberwachung zuverlässig ausgelöst?
3. Gewichtung: Sind die sechs Achsen verständlich und trennscharf genug?
4. Absenkung: Wann darf eine hohe Gewichtung herabgesetzt werden, und welche Freigabe ist dafür nötig?
5. Schema: Wie werden die ergänzenden Felder rückwärtskompatibel mit DOMINO 1.2.0 und Dateiadresse 1.1.0 verbunden?

## 9. Arbeitsregel für Folgeinstanzen

Bei jedem bewussten Projektstart diesen Routine-Stamm lesen, die tatsächlich gelesenen Startquellen benennen, den letzten offenen Prüfpunkt übernehmen und am Ende den Status samt Quellen/Commit im bestehenden Abgleichregister ergänzen. Keine automatische Hintergrundprüfung behaupten.

**Leitsatz:** Wichtigkeit bestimmt, was erhalten und wiedergefunden werden muss. Aktivierung bestimmt, wann es gebraucht wird. Wiederkehr bestimmt, wann die Routine erneut ausgeführt wird. Diese drei Dinge sind nicht dasselbe.
