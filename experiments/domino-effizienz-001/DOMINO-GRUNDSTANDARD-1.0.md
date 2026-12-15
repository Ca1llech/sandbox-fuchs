# DOMINO-Grundstandard 1.0
## Datensätze, Cluster, Adressierung, Herkunft und Handlungsauswahl

**Dokument-ID:** DOMINO-SCHEMA-1.0  
**Erstellt:** 2026-12-06  
**Version:** 1.1.0  
**Status:** VORLÄUFIGER GRUNDSTANDARD · für neue Einträge anzuwenden, durch Tests erweiterbar  
**Geltungsbereich:** DOMINO-EFFIZIENZ-001, zugehöriges Forschungsarchiv und künftige Avatar-Gedächtnis-/Arbeitsarchitektur  
**Arbeitszweig:** `fuchs-arbeitsplatz`

> Dieser Standard ist ein bewusst schlanker, erweiterbarer Vorschlag. Er ist noch kein empirisch validierter technischer Standard und keine Behauptung über bereits implementierte Avatar-Hardware oder -Software.

---

## 1. Zweck und Leitprinzipien

DOMINO ist ein vielseitiges Filtersystem für eingehende und bereits gespeicherte Informationen. Es prüft, vergleicht, erkennt, ordnet, gewichtet, verknüpft und leitet Informationen je nach Ergebnis weiter. Dazu gehören insbesondere Wiedererkennen und Dublettenprüfung, Gleichheit und Ähnlichkeit, Neuheit, Widerspruch und Korrekturbedarf, Relevanz, Kontextpassung, Herkunft, Status sowie mögliche Fehlzuordnung oder Störung. DOMINO wirkt damit über mehrere Speicher und Arbeitsansichten hinweg; es ist selbst nicht mit einem einzelnen Speicher oder dem Kern-Delta gleichzusetzen.

Der Standard soll die dafür benötigten Informationen so kennzeichnen und verknüpfen, dass unterschiedliche Systeme sie lesen, prüfen, weitergeben und später rekonstruieren können.

Verbindliche Leitprinzipien:

1. **Einmal identifizieren, vielfach referenzieren.** Inhalte werden nicht unnötig kopiert. Ein Cluster kann auf beliebig viele Datensätze, Datenquellen, andere Cluster und Handlungsempfehlungen verweisen.
2. **Original und Ableitung bleiben unterscheidbar.** Eine Zusammenfassung oder Domino-Sicht ersetzt niemals die ursprüngliche Quelle.
3. **Herkunft bleibt erhalten.** Jede Information und jede Verbindung muss auf ihre Herkunft zurückführbar sein.
4. **Status wird nicht hochgestuft.** Verdichtung, Übersetzung, Weitergabe oder Wiederholung machen eine Hypothese nicht zur bestätigten Aussage.
5. **Beziehung und Wirkung sind explizit.** Wenn sie für Verständnis oder Entscheidung relevant sind, werden Beziehungen und fortbestehende Wirkungen separat referenziert.
6. **Handlungsempfehlungen sind wiederverwendbar.** Eine Empfehlung kann in vielen Situationen und Clustern referenziert werden. Ihre konkrete Anwendung wird kontextabhängig ausgewählt.
7. **Auswahl ist nachvollziehbar.** Notfall, Dringlichkeit, Relevanz, Gewichtung und Kontext sind unterscheidbare Kriterien.
8. **Erweiterbarkeit ohne Bruch.** Neue Felder und Beziehungstypen dürfen ergänzt werden, ohne bestehende IDs oder die Bedeutung vorhandener Felder zu verändern.
9. **Keine stille Löschung oder Überschreibung.** Korrekturen und Änderungen werden als neue Version oder Delta dokumentiert.
10. **Nicht rekonstruierbar ist ein gültiges Ergebnis.** Fehlende Quellen werden nicht durch plausible Erfindungen ersetzt.

## 2. Begriffe: Was ist was?

| Objekt | Bedeutung |
|---|---|
| Datensatz (`record`) | Dokumentierte Information, Beobachtung, Aussage, Prüfung oder Entscheidung mit eigener ID und Herkunft |
| Cluster (`cluster`) | Funktionale Zusammenstellung beliebig vieler Datensatz-IDs, Datenlinks, Clusterlinks und Links zu Handlungsempfehlungen |
| Datenlink (`link`) | Gerichtete oder ausdrücklich ungerichtete Beziehung zwischen zwei identifizierten Objekten |
| Handlungsempfehlung (`action`) | Eigenständige, wiederverwendbare Handlungsregel mit Bedingungen, Grenzen und möglichen Ausführungen |
| Stammdatei (`concept`) | Dauerhafter Anker für ein Konzept; enthält oder referenziert den maßgeblichen Ursprung |
| DOMINO-Sicht (`derived_view`) | Regenerierbare, durch DOMINO-Filter erzeugte Auswahl-, Prüf- oder Verdichtungssicht; niemals Originalquelle. DOMINO selbst ist das vielseitige Filtersystem, nicht diese einzelne Sicht. |
| Gruppe (`group`) | Herkunfts- oder Zugehörigkeitsraum, z. B. ein beitragendes System oder eine Forschungsgruppe |
| Pfad (`path`) | Nachvollziehbare Folge von Links, über die ein System zu einem Objekt gelangt ist |

**Wichtig:** Ein Cluster ist kein einzelner Datensatz und keine starre Kategorie. Er ist ein Container für Referenzen und funktionale Zusammenhänge. Ein Cluster kann auf mehrere Handlungsempfehlungen zeigen; dieselbe Handlungsempfehlung kann von vielen Clustern aus erreichbar sein.

## 3. IDs und Clusterschlüssel

### 3.1 Kanonisches Format

Jedes Objekt erhält eine stabile ID mit Projekt-Namespace, Objekttyp und fortlaufender Nummer:

`<PROJECT>/<TYPE>/<NUMBER>`

Beispiele:

- `DOMINO-EFFIZIENZ-001/CL/000001` – Cluster
- `DOMINO-EFFIZIENZ-001/REC/000001` – Datensatz
- `DOMINO-EFFIZIENZ-001/LNK/000001` – Link
- `DOMINO-EFFIZIENZ-001/ACT/000001` – Handlungsempfehlung
- `DOMINO-EFFIZIENZ-001/GRP/000001` – Gruppe
- `DOMINO-EFFIZIENZ-001/CPT/000001` – Konzept/Stammdatei
- `DOMINO-EFFIZIENZ-001/PTH/000001` – Pfad/Traversal

Kurzform im jeweiligen Projekt: `CL-000001`, `REC-000001`, `LNK-000001`, `ACT-000001`.

### 3.2 Regeln

- Die ID ist stabil und wird nie wiederverwendet.
- Name, Farbe, Gruppe, Status, Speicherort und Version sind **keine** Bestandteile der ID. Diese Eigenschaften können sich ändern, ohne dass die Identität wechselt.
- Die fortlaufende Nummer wird über ein gemeinsames Register vergeben.
- Bei paralleler/offline Arbeit darf eine temporäre ID verwendet werden: `TMP/<SYSTEM>/<LOCAL-ID>`. Bei Übernahme wird eine kanonische ID vergeben; die temporäre ID bleibt als Alias dokumentiert.
- Bei Zusammenführung zweier Register werden Kollisionen durch neue kanonische IDs und Alias-Verweise aufgelöst. Vorhandene IDs werden nicht still umnummeriert.
- Fremde Projekte dürfen eigene Namespaces verwenden. Die vollständige ID verhindert Kollisionen über Projektgrenzen hinweg.
- Version und Schema-Version werden getrennt von der ID geführt.

### 3.3 Clusterschlüssel

Der Clusterschlüssel ist die stabile Cluster-ID, nicht eine aus Name oder Inhalt errechnete Adresse. Zusätzliche Merkmale werden als Metadaten geführt:

- `cluster_id`
- `name`
- `description`
- `group_refs[]`
- `record_refs[]`
- `data_link_refs[]`
- `action_refs[]`
- `cluster_link_refs[]`
- `version`
- `status`

Ein Cluster darf beliebig viele Referenzen enthalten. Die Referenzlisten werden nach Bedarf erweitert; eine feste Höchstzahl ist nicht vorgesehen.

## 4. Stempel / Metadatenkopf für jeden Datensatz

Jede Datei erhält einen maschinenlesbaren Metadatenkopf (YAML-Frontmatter oder gleichwertiges Format) und einen kurzen menschenlesbaren Stempel.

### 4.1 Pflichtfelder

- `schema_version`: Version dieses Standards
- `record_id`: eindeutige ID
- `title`: Titel
- `creator`: Urheber bzw. beitragendes System; unbekannt bleibt ausdrücklich unbekannt
- `created_at`: Datum/Zeit in ISO 8601; falls nur der Tag bekannt ist, keine Uhrzeit erfinden
- `record_class`: z. B. Beobachtung, Hypothese, Forschungsprotokoll, Test, Ergebnis, Entscheidung
- `project_group`: Projekt-/Versuchsgruppe
- `origin_type`: ORIGINAL, ABGELEITET oder ZUSAMMENGEFUEHRT
- `epistemic_status`: BESTAETIGT, VORLAEUFIG, WIDERLEGT oder UNGEKLAERT
- `workflow_status`: NEU, IN_BEARBEITUNG, GEPRUEFT, ABGESCHLOSSEN oder ARCHIVIERT
- `classification`: aktueller Merkmalscode samt Revisionshistorie gemäß [DOMINO-KLASSIFIKATION-001](../../schemas/domino/DOMINO-KLASSIFIKATION-001.md)
- `version`: Version des Datensatzinhalts
- `source_refs[]`: unmittelbare Quellen / Bezugsdateien 1. Grades
- `content_location`: Pfad oder URI des Inhalts

### 4.2 Empfohlene Felder

- `group_refs[]`: Gruppen-/Systemzugehörigkeit
- `concept_refs[]`: betroffene Stammdateien/Konzepte
- `parent_refs[]`: unmittelbare Vorgänger oder übergeordnete Datensätze
- `derived_from[]`: Quellen, aus denen dieser Datensatz abgeleitet wurde
- `supersedes[]`: ausdrücklich abgelöste Versionen/Datensätze
- `valid_from`, `valid_until`: Gültigkeitszeitraum, falls relevant
- `uncertainty_note`: Unsicherheit in Klartext
- `integrity.algorithm`, `integrity.hash`: Prüfsumme des unveränderten Inhalts, wenn berechnet
- `language`: Sprache
- `extensions`: namespaced Zusatzfelder

### 4.3 Zwei getrennte Statusachsen

**Erkenntnisstatus (Aussageinhalt):**
- `BESTAETIGT`: ausreichend belegt oder nach definiertem Verfahren geprüft
- `VORLAEUFIG`: plausibel, aber noch nicht ausreichend geprüft
- `WIDERLEGT`: durch dokumentierte Prüfung widerlegt
- `UNGEKLAERT`: Datenlage erlaubt noch keine Einordnung

**Bearbeitungsstatus (Arbeitsablauf):**
- `NEU`
- `IN_BEARBEITUNG`
- `GEPRUEFT`
- `ABGESCHLOSSEN`
- `ARCHIVIERT`

Herkunft ist eine dritte, unabhängige Achse: `ORIGINAL`, `ABGELEITET`, `ZUSAMMENGEFUEHRT`.

Ein Vorgang kann abgeschlossen sein und dennoch ein vorläufiges Ergebnis haben. `ABGELEITET` ist kein Erkenntnisstatus.

### 4.4 Merkmalscode als kompakte Kennzeichnung

Jeder Datensatz erhält zusätzlich zur stabilen ID einen maschinenlesbaren Merkmalscode. Die Achsen N (Nachvollziehbarkeit), R (Reproduzierbarkeit), B (Beleglage), O (offene Punkte) und W (Widersprüche) werden mit `+`, `-`, `?` oder `0` bewertet. `0` bedeutet noch nicht geprüft. Die vollständige Bedeutung und der Prüfumfang stehen in den Metadaten; die Kurzform kann im Anzeigenamen erscheinen. Der Code ist veränderlich und gehört deshalb **nicht** in die kanonische ID. Jede Änderung wird historisiert. Siehe [DOMINO-KLASSIFIKATION-001](../../schemas/domino/DOMINO-KLASSIFIKATION-001.md).

## 5. Clusterstruktur

Ein Cluster enthält Referenzen, nicht zwingend die vollständigen Inhalte:

- beliebig viele Datensätze
- beliebig viele Links zu externen oder internen Daten
- beliebig viele Links zu anderen Clustern
- beliebig viele Links zu Handlungsempfehlungen
- optionale Zuständigkeits-, Kontext- und Auswahlmetadaten

Ein Datensatz kann in mehreren Clustern referenziert werden, ohne kopiert zu werden. Die Clusterzugehörigkeit bedeutet nicht, dass die Aussage ausschließlich diesem Cluster gehört.

### 5.1 Cluster-Grundgerüst

```yaml
schema_version: "1.0.0"
cluster:
  cluster_id: "DOMINO-EFFIZIENZ-001/CL/000001"
  name: "Beispielcluster"
  description: ""
  group_refs: []
  record_refs: []
  data_link_refs: []
  action_refs: []
  cluster_link_refs: []
  version: "1.0.0"
  status: "ACTIVE"
  created_at: ""
  updated_at: ""
  extensions: {}
```

## 6. Handlungsempfehlungen als eigenständige, wiederverwendbare Objekte

Eine Handlungsempfehlung wird einmal als eigenes Objekt angelegt und von beliebig vielen Clustern/Situationen referenziert. Sie ist nicht an den Datensatz gebunden, der sie zuerst ausgelöst hat.

Beispiel: Eine allgemeine Regel wie „Kontakt mit erkannter Gefahrenquelle vermeiden“ kann in mehreren Situationen relevant sein. Die konkrete Ausführung muss aber kontextabhängig bleiben: heiße Oberfläche, aggressives Tier und elektrische Anlage erfordern unterschiedliche sichere Reaktionen. Eine generische Regel darf nicht blind als identischer Bewegungsbefehl ausgeführt werden.

Pflicht-/Kernfelder einer Handlungsempfehlung:

- `action_id`
- `title`
- `general_rule`
- `applicability_conditions[]`
- `context_specific_variants[]`
- `contraindications[]` oder `limits[]`
- `risk_class`
- `source_refs[]`
- `epistemic_status`
- `version`

Die Empfehlung verweist auf ihre Begründungsquellen und Bedingungen. Cluster verweisen auf die Handlung; die Handlung muss nicht alle möglichen Cluster vorab kennen.

## 7. Links, Herkunftsmarkierung und Labyrinthprinzip (HPR)

### 7.1 Grundidee

Jeder Link ist ein eigenständiges Objekt mit Quelle, Ziel und Herkunft. Die Farbe einer Gruppe ist ein sichtbarer Wegmarker, aber niemals der alleinige Identitätsnachweis.

Das Labyrinthprinzip: An einer Verzweigung erkennt das System, aus welcher Gruppe und über welchen Pfad es gekommen ist. Es folgt nicht versehentlich einer fremden Spur und gibt fremde Inhalte nicht als eigene Ursprünge aus.

### 7.2 Link-Felder

- `link_id`
- `source_ref` und `target_ref`
- `relation_type`
- `direction`
- `origin_group_ref`
- `created_by`
- `created_at`
- `basis_refs[]`
- `path_ref` / `parent_link_ref`, falls über einen Pfad erreicht
- `link_status`
- `weight` und `confidence`, falls definiert
- `extensions`

Die Herkunftsgruppe bleibt am Link erhalten, auch wenn der Link in ein anderes Cluster übernommen wird. Bei einer neuen Bearbeitung wird eine neue Herkunftsspur ergänzt, die alte bleibt erhalten.

### 7.3 Farbe und Identität

- Jede Gruppe kann eine bevorzugte Darstellungsfarbe besitzen.
- Farbe ist UI-Hilfe, nicht Identität und nicht Berechtigungsprüfung.
- Die maschinenlesbare Gruppen-ID ist maßgeblich.
- Farben dürfen in anderer Darstellung oder bei Barrierefreiheit ersetzt werden, ohne die Zuordnung zu verlieren.
- Ein Link kann mehrere Herkunftsbezüge haben, wenn er tatsächlich gemeinsam erstellt wurde; die beteiligten Gruppen werden dann explizit genannt.

### 7.4 Herkunft ist nicht Berechtigung

Die Gruppenkennung beantwortet: **Woher stammt dieser Beitrag oder Link?** Sie beantwortet nicht: **Darf dieses System den Inhalt lesen, verändern oder ausführen?**

Zugriffsrechte, Vertrauensniveau und Herkunft müssen getrennte Felder bzw. Prüfungen bleiben. Ein fremder Link kann fachlich nützlich sein, darf aber nicht allein aufgrund seiner Existenz als vertrauenswürdig oder ausführbar gelten. Rechte werden nach einer eigenen Policy geprüft.

### 7.5 HPR-Regel

**HPR = Herkunftsmarkierung mit Pfadrückverfolgung.**

> Jede Verbindung trägt eine eindeutige Herkunfts- und Zieladresse. Herkunft und Zugehörigkeit bleiben auch bei Weitergabe, Verdichtung und Zusammenführung nachvollziehbar. Fremde Verbindungen dürfen genutzt, aber nicht als eigene Ursprünge ausgegeben werden.

## 8. Auswahlmechanismus: Kontext, Notfall, Dringlichkeit und DOMINO

Ein Cluster kann auf mehrere Handlungsempfehlungen verweisen. Die Auswahl erfolgt nicht durch die Linkfarbe und nicht allein durch Häufigkeit.

### 8.1 Getrennte Kriterien

1. **Impuls:** Was löst die Suche aus?
2. **Kontext:** Welche Situation liegt tatsächlich vor?
3. **Beziehungstyp:** Welche Links sind für diese Situation relevant?
4. **Notfallflag / Gefahrenklasse:** Liegt unmittelbare Gefahr für Leben oder körperliche Unversehrtheit vor?
5. **Dringlichkeit:** Wie schnell muss reagiert werden?
6. **Sicherheits-/Eignungsprüfung:** Ist die Empfehlung unter den konkreten Bedingungen sicher und anwendbar?
7. **Gewichtung/Relevanz:** Wie stark passt die Empfehlung zum erkannten Kontext?
8. **Häufigkeit/Erfahrung:** Kann ergänzend helfen, ist aber niemals alleiniger Wahrheits- oder Sicherheitsbeweis.
9. **Abbruchregel:** Suche endet, wenn eine hinreichend sichere und begründete Auswahl möglich ist oder wenn Unsicherheit eine Eskalation/Rückfrage erfordert.

### 8.2 Prioritätslogik

- **Notfall** ist ein eigener Vorrangpfad, kein bloßer hoher Zahlenwert.
- **Dringlichkeit** ordnet zeitkritische Vorgänge unterhalb bzw. außerhalb des Notfallpfads.
- **Relevanz und Gewichtung** ordnen die im Kontext geeigneten Optionen.
- **Häufigkeit** ist ein nachrangiger Hinweis, kein Ersatz für Beleg oder Sicherheitsprüfung.
- Bei widersprüchlichen oder unzureichenden Informationen darf das System `UNGEKLAERT` ausgeben, eine sichere Minimalmaßnahme wählen oder eine menschliche Prüfung verlangen.
- Eine Empfehlung mit höherer Relevanz darf keine Sicherheitsgrenze überstimmen.

### 8.3 Pfadschutz und Abbruch

- Pfadverfolgung führt eine Liste bereits besuchter IDs, damit Zyklen nicht zu Endlosschleifen werden.
- Jede Traversierung hat ein konfigurierbares Budget (z. B. maximale Hops oder Ressourcenbudget); der Wert ist implementationsabhängig und muss getestet werden.
- Tote, gesperrte oder nicht vertrauenswürdige Ziele werden markiert, nicht stillschweigend übersprungen.
- Unbekannte Linktypen dürfen erhalten bleiben, aber ein älterer Reader darf ihnen keine erfundene Semantik geben.

### 8.4 Rolle von DOMINO als vielseitiges Filtersystem

DOMINO ist kein einzelner Ablageort und keine bloße Dublettenprüfung. Es ist ein vielseitiges Filtersystem, das auf neue Eingänge ebenso wie auf bereits gespeicherte Informationen angewendet werden kann. Es arbeitet mit unterschiedlichen Prüf- und Auswahlfiltern, unter anderem:

- **Wiedererkennung:** Ist der Gegenstand oder die Information bereits vorhanden?
- **Gleichheit und Dubletten:** Ist es dieselbe Information oder eine echte Wiederholung?
- **Ähnlichkeit und Überschneidung:** Gibt es inhaltliche Nähe, ohne dass die Datensätze identisch sind?
- **Neuheit und Ergänzung:** Welche Erkenntnis ist tatsächlich neu und an welcher bestehenden Grundinformation kann sie sinnvoll ergänzt werden?
- **Widerspruch und Korrektur:** Steht der Eingang im Konflikt mit vorhandenem Wissen, und ist eine frühere Aussage zu korrigieren oder neu zu bewerten?
- **Relevanz und Kontext:** Gehört die Information in den gerade bearbeiteten Zusammenhang oder ist sie nur damit verbunden?
- **Fehlzuordnung und Störung:** Ist etwas zwar im Eingang enthalten, gehört aber fachlich an eine andere Stelle oder muss als Risiko bzw. Störung gesondert behandelt werden?
- **Herkunft und Status:** Welche Quelle, welcher Zeitbezug und welcher Erkenntnisstatus müssen erhalten bleiben?

DOMINO kann Informationen aktivieren, ergänzen, verknüpfen, zur Prüfung zurückstellen oder einem anderen Wissensbereich zuordnen. Es darf dabei keine Information still löschen, keine Unsicherheit einebnen und keine fremde oder sachfremde Information in eine Grunddefinition hineinmischen.

DOMINO arbeitet speicherübergreifend. Es kann beispielsweise einen dauerhaft gespeicherten Grundbestand mit einer schnellen Kern-Delta-Ansicht abgleichen und neue Eingänge gegen beide prüfen. Die konkrete Aufteilung der Speicher und Filter sowie ihre Schnittstellen sind noch weiter zu spezifizieren.

Jede Eingangs-ID bleibt nach einem Filterdurchlauf nachvollziehbar repräsentiert, zum Beispiel als übernommen/ergänzt, verknüpft/umgeordnet, zur Prüfung zurückgestellt oder als Dublette erkannt. Die bisherige Bilanzformel

`Eingang = aktiv + übersetzt + zurückgestellt; Rest = 0`

kann als Kontrollidee dienen, reicht aber allein nicht als Qualitätsnachweis. Zusätzlich müssen Inhaltstreue, Status, Herkunft, Beziehungen und die fachliche Wirkung der Zuordnung geprüft werden.

**Beispiel Brot:** Die ursprüngliche Brotdefinition bleibt als Grundinformation erhalten. Ein neuer Eingang zu einem Herstellungsverfahren wird darauf geprüft, ob er bereits bekannt, ähnlich oder tatsächlich neu ist. Neue Verfahren oder mögliche Bestandteile können mit Zeitbezug ergänzt werden, ohne die ursprüngliche Definition zu ersetzen. Taucht Mutterkorn auf, wird es nicht in die Brotdefinition aufgenommen: DOMINO erkennt die sachfremde bzw. störungsrelevante Information, ordnet sie dem Wissensbereich Gifte zu und stellt eine nachvollziehbare Beziehung zu Brot her. Die Information bleibt erhalten, aber an der fachlich passenden Stelle.

DOMINO ist in diesem Dokument als Architektur- und Funktionskonzept beschrieben. Die tatsächliche automatische Ausführung dieser Filter ist durch die vorhandenen Vorlagen und Dokumente noch nicht nachgewiesen.

## 9. Diagramme

### 9.1 Cluster mit mehreren Referenztypen

```mermaid
flowchart TD
  C["CLUSTER CL-000001"]
  R1["Datensatz REC-001"]
  R2["Datensatz REC-002"]
  D1["Datenquelle / Datei"]
  C2["Weiteres Cluster CL-000017"]
  A1["Handlung ACT-000001"]
  A2["Handlung ACT-000014"]
  C --> R1
  C --> R2
  C --> D1
  C --> C2
  C --> A1
  C --> A2
  A1 -. "wiederverwendbar" .-> C2
```

### 9.2 Herkunft und Pfad im Labyrinth

```mermaid
flowchart TD
  G1["Gruppe A · Kennung GRP-A"]
  G2["Gruppe B · Kennung GRP-B"]
  L1["Link LNK-001\nHerkunft GRP-A"]
  L2["Link LNK-002\nHerkunft GRP-B"]
  X["Zielobjekt"]
  P["Pfad PTH-001\nvorheriger Link + Herkunft"]
  G1 --> L1 --> P
  G2 --> L2 --> X
  P --> X
```

Die Darstellung zeigt unterschiedliche Herkunftsspuren. In realen Daten entscheidet die ID, nicht die Farbe.

### 9.3 Auswahl mehrerer Handlungsempfehlungen

```mermaid
flowchart TD
  I["Impuls / erkannte Situation"]
  K["Kontext und Beziehungen ermitteln"]
  N{"Notfall?"}
  E["Notfallpfad: sichere Sofortreaktion / Eskalation"]
  U["Dringlichkeit bewerten"]
  S["Sicherheits- und Eignungsprüfung"]
  W["Relevanz / Gewichtung ordnen"]
  H["Häufigkeit nur als Zusatzsignal"]
  O["Auswahl + Begründung + Quellen"]
  Q["Ungeklärt / Rückfrage / menschliche Prüfung"]
  I --> K --> N
  N -- "Ja" --> E --> S
  N -- "Nein" --> U --> S
  S --> W --> H --> O
  S -- "nicht sicher / unzureichend" --> Q
```

### 9.4 Datenlebenszyklus und Originalschutz

```mermaid
flowchart LR
  O["Originalquelle\nappend-only"]
  M["Metadatenstempel\nID + Herkunft + Status"]
  L["Links / Beziehungen"]
  D["DOMINO-Sicht\nabgeleitet, regenerierbar"]
  P["Prüfung gegen Original"]
  O --> M --> L --> D --> P
  P -->|"Korrektur als Delta"| M
  O -. "bleibt unverändert" .-> P
```

## 10. Versionierung und Erweiterbarkeit

- `schema_version` verwendet semantische Versionierung: MAJOR.MINOR.PATCH.
- PATCH: Klarstellungen oder Fehlerkorrekturen ohne Bedeutungsänderung.
- MINOR: rückwärtskompatible optionale Felder oder neue Relationstypen.
- MAJOR: inkompatible Änderung an Pflichtfeldern oder Semantik.
- Unbekannte Zusatzfelder in `extensions` werden von älteren Lesern nicht als Fehler behandelt und nicht still entfernt.
- Erweiterungen erhalten einen Namespace, z. B. `extensions.avatar_brain` oder `extensions.sensor`.
- Pflichtfelder dürfen nicht durch private Erweiterungsfelder ersetzt werden.
- Ein Reader muss unbekannte Felder erhalten können, auch wenn er sie nicht auswertet.
- Änderungen an Definitionen werden in einer Changelog-Datei dokumentiert.
- Alte Datensätze bleiben mit ihrer ursprünglichen Schema-Version lesbar.

## 11. Integrität, Datenschutz und öffentliche Ablage

- Hashes werden nur eingetragen, wenn sie tatsächlich berechnet wurden. Ein fehlender Hash bleibt `null` bzw. `NOT_COMPUTED`.
- Hash bestätigt Dateiintegrität seit der Berechnung, nicht die Wahrheit des Inhalts.
- Originale werden nicht überschrieben; Korrekturen werden als neue Version/Delta angefügt.
- Private Gesprächsinhalte, personenbezogene oder vertrauliche Daten gehören nicht in dieses öffentliche Repository.
- Der Stempel ist ein Herkunfts- und Dokumentationsmechanismus, kein rechtlicher Urheberrechtsnachweis und kein Plagiatsschutz.
- Fehlende Berechtigungen oder nicht erreichbare Quellen werden ausdrücklich protokolliert.

## 12. Umsetzung und Prüfreihenfolge

1. Schema und Felddefinitionen versioniert ablegen.
2. Cluster-, Datensatz-, Link- und Handlungsvorlagen bereitstellen.
3. Bestehende DOMINO-Eingänge mit IDs und Metadaten versehen, ohne Originaltexte zu verändern.
4. Register der vergebenen IDs und Referenzen führen.
5. Einen Mini-Test mit mehreren Datensätzen, mehreren Clustern und einer wiederverwendeten Handlungsempfehlung aufbauen.
6. HPR testen: Herkunft bei Weitergabe und Pfadwechsel erhalten.
7. Auswahl testen: Notfall, Dringlichkeit, Relevanz und Unsicherheit auseinanderhalten.
8. Bilanz- und Rückverfolgungstest durchführen.
9. Erst nach dokumentierten Tests Status und Schema weiterentwickeln.

## 13. Offene Prüfpunkte für Version 1.x

- Eindeutige relation types und deren formale Ontologie.
- Definition und Kalibrierung von Gewichtung und Dringlichkeitsstufen.
- Sichere Notfalllogik und Eskalationsregeln.
- Pfadverzweigungen, Mehrfachherkunft und kollaborative Urheberschaft.
- Umgang mit veralteten, widerrufenen oder nicht mehr erreichbaren Zielen.
- Technische Hash- und Signaturverfahren sowie Vertrauensmodell.
- Konkrete Speicher-/Laufzeitimplementierung im Avatar-Gehirn.

## 14. Beschlussstatus

**Als Arbeitsstandard festgelegt für neue DOMINO-Protokolle ab 2026-12-06:** stabile IDs, Stempelkopf, Cluster als Referenzcontainer, eigenständige wiederverwendbare Handlungsempfehlungen, gerichtete Links mit HPR, getrennte Notfall-/Dringlichkeits-/Relevanzlogik, Originalschutz und Erweiterungsregeln.

**Noch nicht behauptet:** vollständige Implementierung in einem laufenden Avatar-System, empirische Leistungsfähigkeit, technische Sicherheit oder allgemeine Standardisierung außerhalb dieses Projekts.

---

## Changelog

- **1.0.0 · 2026-12-06:** Erstfassung. Grundstruktur, IDs, Stempel, Cluster, Handlungsempfehlungen, HPR, Auswahlmechanismus, Diagramme und Erweiterungsregeln festgelegt.


## 14. Permanente Routine: Dubletten- und Redundanzprüfung

Jeder neue Eingang und jede Umstrukturierung wird auf Dubletten und inhaltliche Überschneidungen geprüft. Zusätzlich erfolgt eine turnusmäßige Bestandsprüfung. Die Prüfung unterscheidet exakte Dateidubletten, inhaltliche Dubletten, Überschneidungen, Versionen, Widersprüche und bewusst erhaltene Sicherungskopien. Ähnlichkeit allein ist kein Löschgrund. Eigenständige Quellen und unabhängige Belege bleiben erhalten. Im Trainingsraum erfolgt die Bereinigung zunächst logisch und nachvollziehbar, nicht durch physische Löschung.

Die verbindliche Arbeitsroutine mit Klassifikation, Ablauf, Schutzregeln und Protokollfeldern liegt in [DOMINO-ROUTINE-001](../../schemas/domino/DOMINO-ROUTINE-001-DUBLETTENPRUEFUNG.md).
