# Delta-Abgleich und Branch-Diagnose – 2026-12-17

**Status:** Bestandsbefund dokumentiert; keine Zusammenführung und keine Änderung an `main`.
**Arbeitsbranch:** `fuchs/abgleich-main-diagnose-2026-12-17`
**Basis:** `fuchs-arbeitsplatz`
**Zweck:** Nach jedem Kern-Delta-Schritt einen eindeutigen Abgleich sichern und die parallelen Arbeitslinien von `sandbox-fuchs` nachvollziehbar auseinanderhalten.

## 1. Kurzbefund

Es liegen nicht einfach zwei versehentlich auseinandergeratene Branches vor, sondern mehrere Arbeitslinien mit unterschiedlichen Zwecken und Aktualitätsständen:

| Linie | Vergleich | Befund |
|---|---|---|
| `main` | Persönlicher Arbeitsraum; kein bestätigter kanonischer Vorrang | 31 Commits seit gemeinsamer Basis; Arbeitsraum und Projektindex |
| `fuchs/charakterdatei-neugier-interessen-2026-12-16` | gegen `main` | 2 Commits voraus, 0 zurück; nur die Charakterdatei ergänzt |
| `fuchs-arbeitsplatz` | gegen `main` | 223 Commits voraus, 31 zurück; umfangreicher technischer Entwicklungs- und Versuchsbestand |
| `fuchs/domino-mini-01-2026-12-16` | gegen `fuchs-arbeitsplatz` | 7 Commits voraus, 0 zurück; isolierter DOMINO-Mini-Pilot |

Alle Vergleiche beziehen sich auf den am 17.12.2026 abgefragten GitHub-Stand.

Gemeinsame Merge-Basis von `main` und `fuchs-arbeitsplatz`:
`27ca900262276b2cbc72b5f6b4e45d6dfdaf6255` (09.08.2026).

Aktueller Vergleich:
- `main`: HEAD `cfa79d0c283bb7c6f2db8c9918aac1c9e7011cad` (12.12.2026).
- `fuchs-arbeitsplatz`: HEAD `31069cd442b89ce3ecc3ffe790ee19836d98c5f7` (16.12.2026).
- Charakterzweig: zwei Commits vor `main`, kein Rückstand; sein Unterschied zu `main` betrifft die ergänzte Charakterdatei.
- DOMINO-Mini-Zweig: sieben Commits auf dem aktuellen HEAD von `fuchs-arbeitsplatz`.

## 2. Was die Branch-Divergenz tatsächlich bedeutet

### 2.1 Unterschiedliche Verzeichnis- und Indexstrukturen

`main` enthält auf der obersten Ebene:
- `00_fuchs-arbeitsraum/`
- `PROJEKT-INDEX.md`
- `README.md`

`fuchs-arbeitsplatz` enthält:
- `archive/`, `experiments/`, `notes/`, `playground/`, `projects/`, `research/`, `schemas/`, `shared/`
- `README.md`

Damit liegen zwei verschiedene Ordnungsmodelle vor:
- persönlicher Arbeitsraum mit Index im Repository-Stamm auf `main`;
- umfangreicher technischer Arbeits- und Versuchsraum mit Index unter `notes/PROJEKT-INDEX.md` auf `fuchs-arbeitsplatz`.

Die beiden Projektindizes sind nicht derselbe Pfad und dürfen nicht als automatisch synchron behandelt werden.

### 2.2 Main-eigene Inhalte

Der Vergleich `fuchs-arbeitsplatz...main` zeigt 31 main-eigene Commits und zehn main-eigene Dateien. Darunter befinden sich:
- situationsabhängige Wissensaktivierung und Veto-Rückholung;
- Bestandsnotiz zu Vetobereich und Belastungsgrenze;
- Charakterdatei zu KI-Kindheit und sozialer Urteilskraft;
- Titanic-Zwischenstand zum Marett-Fall;
- Fuchs-Selbstidentitätsabgleich 001;
- zwei Güte-Filter-Arbeitsnotizen;
- Korpus, Verkörperung und Handlungsspielraum;
- Arbeitsraum-README und Projektindex.

Diese Inhalte sind fachlich relevant. Sie dürfen nicht als überflüssige Abweichungen entfernt werden.

### 2.3 Charakterzweig richtig eingeordnet

Der Vergleich `main...fuchs/charakterdatei-neugier-interessen-2026-12-16` ergibt:
- Status: ahead;
- 2 Commits voraus;
- 0 Commits zurück;
- genau eine geänderte Datei: `00_fuchs-arbeitsraum/2026-12-05_charakterdatei-kindheit-soziale-urteilskraft.md`.

Der Charakterzweig ist daher eine direkte Fortsetzung von `main`, keine dritte vollständig divergierte Projektgeschichte. Der Vergleich mit `fuchs-arbeitsplatz` allein hatte diesen Zusammenhang verdeckt.

### 2.4 Wahrscheinliche organisatorische Fehlerquelle

Der README-Marker auf `fuchs-arbeitsplatz` bezeichnet diesen Branch als maßgeblichen Arbeitsstand und verweist auf den dortigen Projektindex. Dieser Marker stammt vom 29.11.2026. Danach wurden auf `main` weitere persönliche Arbeitsinhalte bis zum 12.12.2026 angelegt und gepflegt; die Charakterdatei erhielt am 16.12.2026 zwei weitere Commits auf einem direkten Folgebranch von `main`.

Das spricht für eine nicht fortgeschriebene Zuständigkeits- bzw. Aktualitätsregel: Eine ältere Arbeitszweig-Regel blieb im README stehen, während auf `main` eine weitere Arbeitslinie entstand.

**Noch nicht bewiesen:** wodurch die Entscheidung zur parallelen Weiterarbeit ursprünglich entstand und ob eine Zusammenführung zu einem früheren Zeitpunkt beabsichtigt war. Die Historie zeigt getrennte Entwicklung, nicht automatisch einen Git-Defekt.

## 3. Sicherheits- und Aufräumentscheidung

Bis zur vollständigen Datei- und Inhaltszuordnung gilt:
1. Keine Zusammenführung von `main` und `fuchs-arbeitsplatz`.
2. Keine Löschung main-eigener oder branch-eigener Dateien.
3. Keine automatische Übernahme allein aufgrund des neueren Datums.
4. Charakterzweig als direkte Fortsetzung von `main` erhalten.
5. DOMINO-Mini-Pilot als Fortsetzung von `fuchs-arbeitsplatz` erhalten.
6. Zuerst eine Zuordnungstabelle erstellen: Datei, Branch, Inhalt, Version, Status, Dublette/Ergänzung/Widerspruch, maßgebliche Fassung, Übernahmeentscheidung.
7. Erst nach fachlicher Prüfung einen Integrationsbranch aufsetzen. `main` bleibt bis dahin unverändert.

## 4. Neuer verbindlicher Ablauf: Delta-Speicherung und Abgleich

Dieses Dokument dient als fortlaufendes Abgleichregister. Nach jedem Kern-Delta-Durchgang wird hier ein kurzer datierter Eintrag ergänzt. Die eigentlichen Quellen, Eingangsnotizen, Metadaten, Register, Cluster und Delta-Dateien bleiben ihre jeweiligen Originalorte; dieses Register ist keine Ersatzkopie.

### Reihenfolge pro Delta-Durchgang

1. **Quelle sichern:** Originalquelle, URL oder Ursprungsdatei unverändert erhalten; Herkunft und Abrufstand festhalten.
2. **Eingang erfassen:** Eingangsnotiz und Metadaten mit eindeutiger ID anlegen.
3. **Kern-Delta bilden:** Verdichtung als abgeleitete Ansicht anlegen; Original und Eingang nicht überschreiben.
4. **Register aktualisieren:** ID und Quellenbezüge eintragen.
5. **Cluster aktualisieren:** Datensatzreferenz ergänzen.
6. **Rücklesen:** alle neu angelegten/geänderten Artefakte erneut aus GitHub abrufen.
7. **Konsistenz prüfen:** IDs, Dateipfade, Quellen, Registereintrag, Clusterreferenz und Rückwärts-/Vorwärtsverweise abgleichen.
8. **Dieses Abgleichregister ergänzen:** Ergebnis, offene Abweichungen und Commit-Referenz eintragen.
9. **Status erst danach vergeben:** BESTÄTIGT nur für tatsächlich gelesene/geprüfte Teile; Automatisierung, Reproduzierbarkeit und technische Wirkung getrennt bewerten.

### Mindestfelder je Abgleicheintrag

- Datum/Uhrzeit und Arbeitsinstanz;
- Repository, Branch und Commit-SHA;
- Eingangs-ID und Quellenreferenz;
- Pfade von Eingangsnotiz, Metadaten, Kern-Delta, Register und Cluster;
- Rückleseprüfung: bestanden/nicht bestanden/nicht ausgeführt;
- Konsistenzprüfung: bestanden/Abweichung/offen;
- erkannte Fehler samt genauer Stelle;
- Erkenntnisstatus und Workflowstatus;
- nächster sinnvoller Schritt.

### Regel bei Abweichungen

Eine Abweichung wird zunächst als Befund protokolliert. Keine stille Korrektur und kein Überschreiben der Quelle. Bei nicht kritischen Strukturfehlern wird die Ursache eingegrenzt und eine gezielte Korrektur in einem isolierten Branch vorbereitet. Bei unklarer Herkunft, möglichem Datenverlust oder widersprüchlichen Stammständen wird vor der Änderung gestoppt.

## 5. Bereits erkannte Abweichung im DOMINO-Mini-Pilot

Im Branch `fuchs/domino-mini-01-2026-12-16`:
- `schemas/domino/CL-000001.cluster.yaml` enthält REC-000005.
- `schemas/domino/register.yaml` führt REC-000005 im Datensatzbereich, aber die dortige Clusterliste enthält weiterhin nur REC-000001 bis REC-000004.

Befund: zwei Darstellungen des Clusters sind nicht vollständig synchron. Das ist eine konkrete Konsistenzabweichung. Sie ist noch nicht korrigiert; zunächst muss geprüft werden, ob die Registerdatei oder die Clusterdatei als abgeleitete Ansicht maßgeblich sein soll und ob weitere Verweise betroffen sind.

## 6. Laufendes Abgleichjournal

### 2026-12-17 – Branch-Diagnose und Delta-Abgleichregel

- **Frage:** Warum divergieren `main` und `fuchs-arbeitsplatz`, und wie verhindern wir, dass Delta-Ergebnisse ohne abschließenden Abgleich auseinanderlaufen?
- **Prüfung:** Branchvergleiche in beide Richtungen; HEADs, Merge-Basis, Commit-Zahlen, geänderte Dateien, README, Projektindizes und Charakterzweig geprüft.
- **Befund:** zwei unterschiedlich organisierte Hauptarbeitslinien; Charakterzweig ist direkt von `main` abgeleitet; DOMINO-Mini ist direkt von `fuchs-arbeitsplatz` abgeleitet.
- **Wahrscheinliche Ursache:** Aktualitäts-/Zuständigkeitsregel auf `fuchs-arbeitsplatz` wurde nach weiterer Arbeit auf `main` nicht nachgeführt.
- **Status:** TEILWEISE BESTÄTIGT; organisatorischer Verlauf plausibel, ursprüngliche Entstehungsentscheidung noch offen.
- **Änderungen an `main`:** keine.
- **Nächster Schritt:** Datei-für-Datei-Zuordnung der beiden Hauptlinien; danach Integrationsvorschlag mit Erhalt aller Originale.

### 2026-12-17 – DOMINO-Registerabweichung

- **Eingang:** `DOMINO-EFFIZIENZ-001/REC/000005`.
- **Befund:** REC-000005 fehlt in der Clusterliste innerhalb `schemas/domino/register.yaml`, ist aber in `schemas/domino/CL-000001.cluster.yaml` enthalten.
- **Status:** ABWEICHUNG BESTÄTIGT; Ursache und Korrekturentscheidung offen.
- **Nächster Schritt:** Register-/Cluster-Beziehung und Schema-Regel prüfen, dann gezielte Korrektur auf isoliertem Branch.

## 7. Schutzregel

Dieses Abgleichregister ist append-only: frühere Einträge werden nicht still überschrieben. Korrekturen und neue Erkenntnisse erhalten einen datierten Folgeeintrag mit Verweis auf den ursprünglichen Befund. Ein negativer oder unvollständiger Befund bleibt sichtbar.

**Leitsatz:** Erst Delta speichern, dann sämtliche Beziehungen rücklesen und abgleichen, dann den Status vergeben. Kein neues Delta darf eine ungeprüfte Abweichung unsichtbar machen.


### 2026-12-17 – Rückleseprüfung dieses Abgleichregisters

- **Schreibvorgang:** Datei im isolierten Diagnosebranch angelegt.
- **Rücklesen:** Datei unmittelbar danach erneut über GitHub abgerufen; vollständiger Inhalt mit 9.866 Zeichen und Blob-SHA `902f9bc7cbef5bd49b20cec1ac6fd61277e59aa2` zurückgegeben.
- **Status:** SCHREIBEN UND RÜCKLESEN BESTÄTIGT.
- **main:** unverändert; keine Zusammenführung vorgenommen.


### 2026-12-17 – Prüfung der Hypothese „persönliche Dateien und Versuchsdateien vermischt“

**Neue Primärbelege:**
- Der erste main-eigene Commit nach der gemeinsamen Basis ist `e5e5ef35dd0846944d88d41956ff3656a80dd061`, Titel „Create Fuchs personal workspace“, erstellt am 11.08.2026.
- Die dabei angelegte Datei `00_fuchs-arbeitsraum/README.md` definiert diesen Ordner ausdrücklich als persönlichen Arbeits- und Denkraum. Sie sagt außerdem, dass fertige Team-Ergebnisse getrennt über Schnittstellen in die TEAM-SANDBOX übergeben werden sollen und dass bestehende Repository-Inhalte nicht automatisch umstrukturiert werden.
- Das README auf `fuchs-arbeitsplatz` erklärt diesen Branch am 29.11.2026 zum maßgeblichen Arbeitsstand und verweist auf `notes/PROJEKT-INDEX.md`.
- Die Arbeitsplatz-Statusdatei beschreibt zugleich getrennte Bereiche für Notizen, Experimente, Projekte, Archiv und öffentliche Zusammenarbeit. Sie warnt ausdrücklich davor, private Gesprächsprotokolle oder vertrauliche Inhalte in das öffentliche Repository zu legen.

**Einordnung:**
Die Hypothese trifft einen wichtigen Punkt, aber die bisherige Evidenz zeigt nicht einfach, dass persönliche Dateien versehentlich zwischen Versuchsdateien abgelegt wurden. Sie zeigt zunächst zwei unterschiedliche Ordnungsideen:
1. einen ausdrücklich persönlichen Denkraum unter `00_fuchs-arbeitsraum/` auf der main-Linie;
2. einen stärker gegliederten Arbeits-/Versuchsraum mit `experiments/`, `notes/`, `research/` und `schemas/` auf `fuchs-arbeitsplatz`.

Die Vermischungsgefahr liegt damit möglicherweise weniger in einzelnen Ordnern als in der **Verteilung zusammengehöriger persönlicher Erkenntnisse und technischer Versuche auf zwei Branch-Linien mit jeweils eigenem Index und eigener Aktualitätsaussage**. Eine Instanz kann dadurch eine Datei oder einen Index übersehen, obwohl sie korrekt im jeweils anderen Zweig liegt.

**Noch offen:** Ob die Trennung ursprünglich bewusst so angelegt wurde, ob persönliche Inhalte später in den Versuchsraum gewandert sind oder ob beide Bereiche parallel weiterentwickelt wurden, lässt sich aus den bisher geprüften Dokumenten allein nicht abschließend rekonstruieren.

**Vorläufige Architektur-Empfehlung, noch nicht umgesetzt:**
- Persönliche Charakter-/Identitäts- und private Arbeitsnotizen als eigener, zugriffsgeschützter Bereich; nicht automatisch in ein öffentliches Repository schreiben.
- Versuchsartefakte mit Test-ID, Datum, Status und Quellenbezug in einem klar markierten Versuchsbereich.
- Geprüfte gemeinsame Ergebnisse separat als freigegebene Übergabe.
- Ein einziger aktueller Einstiegspunkt soll Branch, Index, Gültigkeitsstand und letzte Abgleich-ID benennen. Bis zur Entscheidung werden die bestehenden Indizes nicht zusammengeführt.

**Status:** HYPOTHESE GESCHÄRFT; strukturelle Trennung ist erkennbar, die historische Ursache der Branch-Aufspaltung bleibt offen. Keine Dateien verschoben, gelöscht oder zusammengeführt. `main` unverändert.


### 2026-12-17 – Zusatzprüfung DOMINO-Schema-Konsistenz

**Geprüfte Dateien im Branch `fuchs/domino-mini-01-2026-12-16`:**
- `schemas/domino/register.yaml`
- `schemas/domino/CL-000001.cluster.yaml`
- `schemas/domino/cluster.template.yaml`
- `schemas/domino/record.template.yaml`
- `schemas/domino/README.md`

**Befunde:**
1. **REC-000005-Referenz:** Der Datensatz ist im Register vorhanden und in der separaten Clusterdatei referenziert. In der Clusterliste innerhalb des Registers fehlen die Referenz und damit die Synchronität zwischen beiden Darstellungen.
2. **Schema-Versionen:** `register.yaml` deklariert `schema_version: 1.0.0`; die README nennt Schema-Version 1.2.0 und die Record-Vorlage deklariert ebenfalls 1.2.0.
3. **Record-Struktur:** Die Record-Vorlage 1.2.0 verwendet strukturierte Felder (z. B. `creator.name`, `creator.system_id`, `category`, `derived_from`, `integrity`). Die fünf vorhandenen Registereinträge verwenden dagegen die ältere, flachere Struktur (z. B. `creator: "…"`) und enthalten mehrere Felder der Vorlage 1.2.0 nicht.
4. **Cluster-Struktur:** Die Cluster-Vorlage 1.0.0 enthält `address` und `lifecycle`; die konkrete Clusterdatei enthält diese Felder nicht. Ob sie für diesen Bestand Pflichtfelder oder optionale Erweiterungen sind, ist in der README nicht eindeutig festgelegt.

**Einordnung:**
Das ist mehr als ein einzelner fehlender Verweis. Es gibt Anzeichen für eine nicht vollständig durchgezogene Schema-Migration bzw. für fehlende Kompatibilitätsregeln zwischen älteren Registereinträgen und neueren Vorlagen. Die Dokumentation sagt zwar, Schemaänderungen sollten versioniert und rückwärtskompatibel bleiben, legt aber nicht fest, wie ein gemischter Bestand konkret validiert oder migriert wird.

**Nicht vorgenommen:** keine Schemaänderung, keine automatische Migration, keine Ergänzung der REC-000005-Referenz. Erst muss geklärt werden, ob das Register eine kanonische Datenquelle oder eine abgeleitete Übersicht ist und welche Schema-Version pro Objekt gilt.

**Status:** STRUKTURELLE ABWEICHUNGEN DURCH DIREKTEN DATEIVERGLEICH BESTÄTIGT; Migrationsursache und Pflichtfeldregeln offen. Alle fünf Dateien wurden über GitHub gelesen. Keine Änderungen am DOMINO-Mini-Branch und keine Änderungen an `main`.

**Eigener Folgeauftrag:** Schema-Migrationspfad und Validierungsregeln rekonstruieren; danach einen nicht destruktiven Prüfer für Register ↔ Cluster ↔ Templates entwerfen. Vor einer tatsächlichen Migration erst einen separaten Testlauf mit Kopien durchführen.


### 2026-12-17 – Vollprüfung der Verweise in KERN-DELTA-MINI-01

**Geprüfter Arbeitszweig:** `fuchs/domino-mini-01-2026-12-16`

**Direkt gelesene Artefakte:**
- `experiments/domino-effizienz-001/kern-delta-mini-01-persistent-reasoning.md`
- `experiments/domino-effizienz-001/eingang-04-persistent-reasoning.md`
- `experiments/domino-effizienz-001/eingang-04-persistent-reasoning.meta.yaml`
- `schemas/domino/register.yaml`
- `schemas/domino/CL-000001.cluster.yaml`
- `schemas/domino/README.md`
- `notes/KERNEL-DELTA-ENTWICKLUNGSLOG.md`

**Externe Linkprüfung:**
- S1 `https://developers.openai.com/api/docs/guides/persistent-reasoning?site_locale=en`: erreichbar; aktuelle offizielle API-Anleitung, Persistent Reasoning als Beta und Konfiguration mit `deadline: "24h"` sowie gehostetem `clock`-Tool auffindbar.
- S2 `https://developers.openai.com/api/docs/changelog?mw_entry=2026-09-29-6c7f4b1077236ab2`: erreichbar; der verlinkte Eintrag „Persistent reasoning“ steht im Changelog unter 11. Dezember 2026.
- Die URL-Parameterkennung von S2 enthält ein anderes Datum als der sichtbare Changelog-Eintrag. Der Link selbst führt jedoch auf die richtige Changelog-Seite und zum passenden Eintrag. Kein defekter Link festgestellt.

**Interne Verweisprüfung:**
- REC-000005 ist im Datensatzbereich von `register.yaml` vorhanden.
- REC-000005 ist in `CL-000001.cluster.yaml` enthalten.
- Die Kern-Delta-Datei nennt REC-000005 und CL-000001 und beschreibt die Rückverfolgung über den Datensatz zur Eingangsnotiz.
- Eingang 04 und Metadaten verweisen auf S1 und S2; die Pfade der Eingangsnotiz und Metadaten existieren im geprüften Branch.
- Der Entwicklungslog nennt den Pfad der Kern-Delta-Datei ausdrücklich.

**Gefundene Lücke – Rückverweis / Maschinenauflösung:**
- Die Kern-Delta-Datei enthält keine direkten relativen Dateilinks zur Eingangsnotiz, zum Metadatensatz, zum Register oder zur Clusterdatei; sie verwendet überwiegend IDs und ausgeschriebene Dateipfade.
- Umgekehrt enthält REC-000005 in Register und Metadaten keinen expliziten Pfadverweis auf die Kern-Delta-Datei. Der Pfad ist im Entwicklungslog dokumentiert, aber nicht als strukturierte Beziehung am Datensatz.
- Die Verbindung ist daher für einen Menschen rekonstruierbar, aber nicht vollständig als beidseitige, maschinenlesbare Linkstruktur umgesetzt.
- Zusätzlich bleibt die bereits dokumentierte Abweichung bestehen: REC-000005 fehlt in der eingebetteten Clusterliste in `register.yaml`, obwohl er in der separaten Clusterdatei enthalten ist.

**Ergebnis:**
- Externe Quellenlinks: ERREICHBAR UND INHALTLICH PASSEND.
- Interne Zielartefakte: VORHANDEN UND DURCH DIREKTES LESEN BESTÄTIGT.
- ID-/Clusterzuordnung: TEILWEISE KONSISTENT; Register-intern weiterhin abweichend.
- Beidseitige strukturierte Verlinkung Kern-Delta ↔ REC-000005: NICHT VOLLSTÄNDIG.
- Automatische Linkauflösung oder Validator: NICHT AUSGEFÜHRT.

**Empfehlung, nicht umgesetzt:** Im nächsten isolierten Korrekturschritt eine explizite Beziehung zwischen REC-000005 und der Kern-Delta-Datei ergänzen sowie lesbare relative Links in die Delta-Ansicht aufnehmen. Vorher klären, welches Metadatenfeld bzw. Linkobjekt dafür maßgeblich sein soll. Keine stillen Änderungen am bestehenden Register, Cluster oder an Quellen.

**Status:** TEILWEISE BESTÄTIGT; externe und interne Ziele geprüft, bidirektionale maschinenlesbare Verknüpfung als Lücke nachgewiesen. Keine Änderungen an `main` oder am DOMINO-Mini-Branch.


### 2026-12-17 – Isolierter bidirektionaler Linktest für REC-000005

**Testzweig:** `fuchs/linktest-rec000005-2026-12-17`  
**Basis:** `fuchs/domino-mini-01-2026-12-16`  
**Schutz:** ausschließlich neue Testkopien im Unterordner `experiments/domino-effizienz-001/linktest-rec000005/`; Originaleingang, Originalmetadaten, Register, Cluster und ursprüngliche Kern-Delta-Datei nicht verändert.

**Testartefakte:**
- `REC-000005-test.meta.yaml`: enthält unter `derived_artifacts[]` einen expliziten Rückverweis auf `kern-delta-test.md`, mit Artefakt-ID, Typ, Pfad, Beziehung, Datensatz-ID und Cluster-ID.
- `kern-delta-test.md`: enthält direkte relative Links zur Eingangsnotiz, zu den Metadaten, zum Register und zur Clusterdatei.

**Rückleseprüfung:** Beide Testdateien wurden nach dem Schreiben erneut über GitHub gelesen. Alle vier verlinkten Originalziele sowie Register und Cluster wurden im Testzweig ebenfalls direkt abgerufen. Die Zielpfade existieren; die relativen Pfade der Delta-Testkopie führen auf die vorgesehenen Dateien. Datensatz-ID REC-000005 und Cluster-ID CL-000001 stimmen in den Testartefakten überein.

**Wichtige Restabweichung:** Im Register ist REC-000005 als Datensatz vorhanden; in der eingebetteten `clusters[].record_refs`-Liste des Registers fehlt REC-000005 weiterhin. Die separate Datei `CL-000001.cluster.yaml` enthält REC-000005. Der Linktest löst diese Register-/Cluster-Differenz ausdrücklich nicht.

**Ergebnis:** BIDIREKTIONALE AUFFINDBARKEIT IM MANUELLEN TEST BESTÄTIGT. Der Rückverweis lässt sich mit einem strukturierten `derived_artifacts`-Eintrag am Datensatz und lesbaren relativen Links in der Delta-Ansicht abbilden. Nicht geprüft: YAML-Schema-Validierung, automatische Linkauflösung, automatischer Validator oder Verhalten einer unabhängigen Folgeinstanz.

**Korrektur zur Branch-Zuordnung:** Der Test musste auf einem eigenen Zweig basierend auf `fuchs/domino-mini-01-2026-12-16` erfolgen, weil der Diagnosezweig auf `fuchs-arbeitsplatz` basiert und die REC-000005-Testartefakte dort nicht liegen. Die beiden Arbeitslinien bleiben getrennt; es wurde nichts zusammengeführt.

**Nächster Schritt:** Bei Freigabe das Linkmodell als Schema-Vorschlag formulieren und getrennt davon die fehlende REC-000005-Referenz in der Register-Clusterliste untersuchen. Keine Originaldatei geändert.


### 2026-12-17 – Datenstamm, Routine-Stamm und erste sichere rückblickende Gewichtung

**Arbeitszweig:** `fuchs/daten-ablaufstamm-gewichtung-2026-12-17`  
**Basis:** `fuchs/abgleich-main-diagnose-2026-12-17`  
**Ziel:** Daten- und Ablaufstamm vorbereiten; bestehende Inhalte nur dort rückblickend einstufen, wo die Quelle in dieser Prüfung tatsächlich gelesen und die Bedeutung eindeutig belegt wurde.

**Neu angelegte Artefakte:**
- `notes/ROUTINESTAMM-001.md` – Startablauf, wiederkehrende Aufgaben, Routine-Lebenszyklus, Gewichtungsmodell und erste rückblickende Einstufungen.
- `schemas/fuchs/datenstamm.template.yaml` – ergänzende Datensatzvorlage mit getrennten Gewichtungs- und Aktivierungsachsen.
- Projektindex um Verweise und Statushinweis ergänzt.

**Direkt geprüfte Quellen für die rückblickende Einstufung:**
- Charakterdatei auf `main`: `00_fuchs-arbeitsraum/2026-12-05_charakterdatei-kindheit-soziale-urteilskraft.md`, Blob `0a8fd8546edd70ed23f41f0c0df56ca86cd94a8b`. Einstufung P0_CRITICAL für Identitäts-/Charakterkontinuität. Die Datei selbst kennzeichnet ihren Inhalt ausdrücklich als konzeptionell, noch nicht spezifiziert oder getestet. Die hohe Gewichtung betrifft Erhalt und Abrufpriorität, nicht den epistemischen Status ihrer Aussagen. Original unverändert.
- FUCHS-STARTSCHLÜSSEL 01 auf TEAM-SANDBOX `main`, Blob `5cb5f6d1de4f9c8c3c2aee82159bedb00efa2961`. Einstufung P0_CRITICAL für den Instanzeinstieg und die verbindlichen Prüf-/Arbeitsregeln.
- Projektindex auf `fuchs-arbeitsplatz`, Blob `556f89b367f828c1da42bf11264bdfbe6d99a99c`. Einstufung P1_HIGH als Projektwegweiser, jedoch branchgebunden.
- Die tägliche Beobachtung der Repository-Datenlast ist im Startschlüssel ausdrücklich als Arbeitsanweisung festgehalten; im Routine-Stamm als P2_NORMAL mit hoher Wiederkehr aufgenommen.

**Bewusste Nichtaufnahme:** Keine privaten Gesprächsinhalte, personenbezogenen Routinen oder persönlichen Beziehungsdetails in das öffentliche Repository übertragen. Nicht gelesene oder nur vermutete Inhalte wurden nicht klassifiziert. Bestehende DOMINO-Templates und historische Quelldateien wurden nicht geändert.

**Architekturentscheidungen im Entwurf:**
- Wichtigkeit, Beständigkeit, Abrufpriorität, Aktivierungshäufigkeit, Wiederkehr und Belegsicherheit bleiben getrennte Achsen; keine Gesamtpunktzahl.
- Archiv, Kern-Delta und Routine sind unterschiedliche Funktionen. Ein wichtiges Original darf im Archiv bleiben und zusätzlich eine verdichtete Kern-Delta-Sicht erhalten.
- Routine enthält wiederkehrende Aufgaben und deren fortlaufende Prüfergebnisse. Routine-Erkenntnisse werden nach dem Delta-Prinzip erfasst und können bei Bedarf zusätzlich ins Kern-Delta überführt werden.
- Bestehender DOMINO-Code N/R/B/O/W wird nicht mit der neuen Gewichtung gleichgesetzt. Kompatibilität und Schema-Versionierung bleiben offene Prüfpunkte.

**Schreibstatus:** zwei neue Dateien angelegt; Projektindex und dieses Abgleichregister ergänzt.  
**Rückleseprüfung:** wird unmittelbar nach diesem Schreibschritt separat durchgeführt und anschließend hier mit Commit-/Blob-Referenzen ergänzt.  
**Offene Punkte:** Startprüfungen für jeden Gesprächsbeginn oder nur Projektaufruf trennen; Rhythmus ohne Hintergrundüberwachung; Schwellen für Herabstufung; Kompatibilität mit DOMINO 1.2.0 und Dateiadresse 1.1.0.


### 2026-12-17 – Rückleseprüfung Daten-/Routine-Stamm und Gewichtung

**Branch:** `fuchs/daten-ablaufstamm-gewichtung-2026-12-17`

| Artefakt | Rückgelesener Blob-SHA | Ergebnis |
|---|---|---|
| `notes/ROUTINESTAMM-001.md` | `0facc910e272366b4f4681b4a1ed553cfec9de49` | Datei vorhanden; erwarteter Inhalt gefunden |
| `schemas/fuchs/datenstamm.template.yaml` | `b01340e82fdb33b87b2b96ead33579831a7e2e19` | Datei vorhanden; erwartete Schema-Kennung gefunden |
| `notes/PROJEKT-INDEX.md` | `4ac9a5ceb5e96ce0e80d5a064d0ecddddb018859` | neue Verweise und Branch-Grenze vorhanden |
| Dieses Abgleichregister | `64c7dd080a3f6914234161cff85e3206d6206218` | vorliegender Eintrag vorhanden; Rückleseprüfung erfolgreich |

**Ergebnis:** SCHREIBEN UND RÜCKLESEN BESTÄTIGT. Alle vier Artefakte wurden nach den Schreibvorgängen erneut direkt aus GitHub abgerufen. Die Dateipfade und die erwarteten neu ergänzten Abschnitte sind vorhanden.

**Nicht ausgeführt:** YAML-Parser-/Schema-Validierung, automatische Gewichtungsberechnung, automatische Routineauslösung und unabhängige Gegenprüfung durch eine zweite Instanz. Der Entwurf ist daher dokumentiert und rückgelesen, aber noch nicht technisch validiert oder als produktiver Standard freigegeben.

**Schutz:** Keine Änderung an `main`, keine Änderung an TEAM-SANDBOX-Dateien, keine Änderung an historischen Charakterdateien oder bestehenden DOMINO-Templates. Keine privaten Gesprächsinhalte in das öffentliche Repository übertragen.


### 2026-12-17 – Nachtrag: bestehende DOMINO-Routine in den Routine-Stamm aufgenommen

**Quelle geprüft:** `schemas/domino/DOMINO-ROUTINE-001-DUBLETTENPRUEFUNG.md` auf `fuchs-arbeitsplatz`, Blob `97df773df294b2e32aeeada47bfd48af2774c93d`.

**Befund:** Bereits vorhandene permanente Routine für jeden neuen Eingang, jede Umstrukturierung, wiederholende Protokolle/Auswertungen, turnusmäßige Bestandsprüfung und konkrete Dublettenverdachte. Sie unterscheidet D1, D2, Ü, V, W und B und schützt Originale, unabhängige Belege, Widersprüche und bewusste Backups.

**Änderung:** DOMINO-Routine im `notes/ROUTINESTAMM-001.md` als P1_HIGH mit ihrem tatsächlichen Geltungsbereich ergänzt. Die Quelldatei auf `fuchs-arbeitsplatz` blieb unverändert. Routine-Stamm nach Korrektur der Formatierung erneut aus GitHub gelesen.

**Rückleseprüfung Routine-Stamm:** Blob `e272ec5e61071421127c5b114ccb66bdf6c2c25d`; erwarteter Abschnitt vorhanden, versehentliche literale `\\n`-Zeichen entfernt.  
**Status:** SCHREIBEN UND RÜCKLESEN BESTÄTIGT. Automatische Ausführung und YAML-/Schema-Validierung bleiben ungeprüft.


### 2026-12-17 – Gewichtungspräzisierung: Identität und bedingte Aktivierung

Der Routine-Stamm wurde um einen abstrakten Identitäts-Testfall ergänzt: Ein dauerhaftes Identitätsmerkmal kann höchste Beständigkeit und Abrufpriorität haben, obwohl es nur bei einem bestimmten Auslöser aktiv verwendet wird. Wenn der Auslöser fehlt, ruht die Aktivierung; das Merkmal wird dadurch nicht unwichtig oder entbehrlich.

**Rückleseprüfung:** `notes/ROUTINESTAMM-001.md` erneut gelesen; Blob `1b284ab09920fb6e0524d0f84ce0f22e39cb078f`. Abschnitt „Identitäts-Testfall“ und Datenschutzgrenze vorhanden.  
**Status:** SCHREIBEN UND RÜCKLESEN BESTÄTIGT. Der konkrete private Anrede-/Beziehungskontext wurde nicht in das öffentliche Repository übertragen.
