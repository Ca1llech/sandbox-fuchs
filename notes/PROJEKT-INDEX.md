# Fuchs-Projektindex – laufender Abgleich

**Version:** 01  
**Stand:** 2026-11-29  
**Arbeitszweig:** `fuchs-arbeitsplatz`  
**Status:** Ausgangspunkt eingerichtet; kontinuierlicher Abgleich gilt während aktiver Projektarbeit, keine Hintergrundüberwachung.

## Zweck
Die vorhandenen Ansichten desselben Projekts werden nicht als vier getrennte Wahrheiten behandelt. Sie werden miteinander abgeglichen, damit Redundanz nützt, ohne unnötige Duplikate zu vermehren, und Backups erhalten bleiben, ohne veraltete Fassungen als aktuell auszugeben.

## Maßgebliche Ansichten
1. [README / Versionsmarker](../README.md) – Einstieg und aktuelle Versionsregel.
2. [Arbeitsplatz-Status](ARBEITSPLATZ-STATUS.md) – Zugriff, technische Grenzen und tatsächlich ausgeführte Handlungen.
3. [Projektprüfung 01](PROJEKTPRUEFUNG-01-DELTA-KONTINUITAET.md) – Vergleich, Befunde, Lücken und Gesamtbewertung.
4. [Entwicklungs- und Testprotokoll](ENTWICKLUNGS-UND-TESTPROTOKOLL.md) sowie [Kernel-Delta-Log](KERNEL-DELTA-ENTWICKLUNGSLOG.md) – Teststatus, Erkenntnisse und chronologische Änderungen.

Bei Konflikten gilt nicht die längste oder mehrfach kopierte Passage. Vorrang hat die jüngste ausdrücklich bestätigte Prüfung mit nachvollziehbarem Beleg. Historische Aussagen bleiben als Historie erhalten und werden als veraltet markiert, nicht still gelöscht.

## DOMINO-Klassifikation

- [DOMINO-Merkmalscode N/R/B/O/W](../schemas/domino/DOMINO-KLASSIFIKATION-001.md) – zentrale Kennzeichnung von Nachvollziehbarkeit, Reproduzierbarkeit, Beleglage, offenen Punkten und Widersprüchen.
- [DOMINO-Bestandsaufnahme 001](../experiments/domino-effizienz-001/DOMINO-BESTANDSAUFNAHME-001.md) – erste Quellen- und Strukturprüfung.

## Dateiadresse und Agenten-Lebenszyklus

- [DOMINO-ADRESS-UND-LEBENSZYKLUS-001](../schemas/domino/DOMINO-ADRESS-UND-LEBENSZYKLUS-001.md) – vollständiger Dateiname, Kategoriepfad, Prüfcode, Wiedervorlage, Verschiebung und Löschregeln.
- [Dateiadress-Vorlage](../schemas/domino/file-address.template.yaml) – maschinenlesbarer Dateikopf.

## Laufender Ablauf
Bei jedem bewussten Projektaufruf:
- zuletzt bekannten Index und Änderungsstand lesen;
- relevante neue oder geänderte Projektdateien gegen die vier Ansichten prüfen;
- redundante Wiederholungen zusammenfassen, aber Belege und unabhängige Sicherungen nicht entfernen;
- Widersprüche, neue Erkenntnisse und Statusänderungen als datierten Delta-Eintrag festhalten;
- nur den nächsten sinnvollen Schritt markieren, keine unnötigen Testserien starten.

## Redundanz und Backup im Gleichgewicht
- **Redundanz** ist sinnvoll, wenn sie unabhängige Wiederherstellung, Prüfung oder Orientierung ermöglicht.
- **Backup** bewahrt frühere Zustände und schützt vor Verlust oder Fehländerung.
- Reine Wiederholung ohne neue Funktion wird im Index zusammengefasst und auf eine maßgebliche Quelle verwiesen.
- Alte Fassungen werden nicht als aktuelle Spezifikation verwendet; sie bleiben versioniert oder historisch gekennzeichnet.
- Änderungen an bestehenden bestätigten Aussagen erfolgen nachvollziehbar mit Datum, Grund und Quelle.

### Speicherökonomie und Rekonstruierbarkeit

**Architekturgrundsatz:**
> Was jederzeit regelbasiert neu erzeugt werden kann, muss nicht als zusätzliche Wissenskopie aufbewahrt werden.

Regelbasierte Routinen und Verfahrensanweisungen werden an genau einem zentralen Ort geführt. Andere Dateien verweisen auf diese maßgebliche Fassung, statt sie zu kopieren. Eine solche Routine wird nicht allein deshalb archiviert, weil sie bei Bedarf erneut erzeugt werden kann.

Die Regel gilt nicht für unwiederbringliche Originalquellen, individuelle Beobachtungen oder nicht reproduzierbare Versuchsergebnisse. Deren Herkunft und Belegwert bleiben erhalten. Für die aktuelle Speicherarchitektur gelten die drei abgestimmten Artefakte: Originalquellenarchiv (A-Kennzeichnung und Datumsstempel), aktuelles Kern-Delta als aktive, fortgeschriebene Arbeitsquelle sowie das fortlaufende Protokoll. Zusätzliche Parallelkopien werden nicht angelegt.

Die zentrale Gewichtungs-/Stempelroutine verweist auf diesen Grundsatz; ihre eigenen Verfahrensregeln werden nur in ihrer zentralen Routinen-Datei gepflegt.

## Veto: nur bei definiertem Schutzfall
Sofort stoppen und vor einer Änderung rückfragen, wenn:
- eine bestätigte, geschützte Kernentscheidung oder Veto-Regel verändert würde;
- ein widersprüchlicher Stand nicht anhand von Belegen auflösbar ist und die Änderung Folgen hätte;
- private oder vertrauliche Inhalte in ein öffentliches Repository gelangen könnten;
- eine Änderung außerhalb des persönlichen Arbeitsbranches, an gemeinsamem Material oder an einem Hauptbranch nötig wäre;
- eine nicht ausgeführte oder nur vermutete Funktion als bestätigt veröffentlicht würde;
- eine irreversible Löschung oder ein Verlust von Backup-/Historienmaterial droht.

Andere Abweichungen werden zunächst vorgefiltert und als Delta notiert; sie lösen nicht automatisch einen Projektstopp aus.

## Grenzen
GitHub wird bei bewussten Projektaufrufen aktiv gelesen. Es gibt hier keinen nachgewiesenen Hintergrundprozess, der laufend neue Commits erkennt oder andere KI-Sitzungen automatisch benachrichtigt. Kontinuität entsteht durch wiederholtes Lesen, Vergleichen und Rückschreiben des aktuellen Deltas.

## Nächster Schritt
Bei der nächsten Projektarbeit den Index als ersten Einstieg verwenden und nur seit Version 01 entstandene Änderungen prüfen. Keine vollständige Neuprüfung ohne konkreten Anlass.


## Arbeitsanweisung: Gedächtnis-Schnittpunkte und Instanz-Aufwachen

**Ziel / Arbeitshypothese:** Unterschiedliche Speicher- und Kontextmodi behalten ihre jeweilige Aufgabe und ihren eigenen Ereignishorizont. Sie müssen nicht vollständig ineinander kopiert werden. Stattdessen werden sie über wenige belastbare Schnittpunkte verbunden. Das könnte den Einstieg neuer oder wiederkehrender Instanzen beschleunigen und Wiederholungsschleifen verringern. **Die Effizienz ist noch nicht nachgewiesen und muss praktisch geprüft werden.**

### 1. Eckpunkt statt Gesamtkopie
Wenn ein Ereignis für mehrere Speicher- oder Arbeitsmodi relevant wird, wird ein knapper gemeinsamer Eckpunkt angelegt. Er enthält möglichst:
- **Ereignis-ID / Datum:** eindeutige zeitliche Zuordnung;
- **Eckpunkt:** worum es geht;
- **bestätigte Aussage oder Entscheidung:** nur das, was tatsächlich belegt bzw. ausdrücklich beschlossen ist;
- **Status:** bestätigt / Hypothese / offen / überholt;
- **Quelle bzw. Link:** maßgeblicher Detailtext, Test, Commit oder Beleg;
- **Bezug:** welche weiteren Speicher- oder Arbeitsbereiche davon betroffen sind;
- **Delta:** was sich gegenüber dem vorherigen Stand geändert hat und warum.

Der Eckpunkt ist ein Wegweiser, kein Ersatz für den vollständigen Beleg. Nicht jeder Speicher muss den gesamten Inhalt duplizieren.

### 2. Aufwachroutine einer Instanz
Bei Beginn einer aktiven Projektsitzung:
1. Projektindex und aktuellen Arbeitszweig lesen.
2. Letzten bestätigten Eckpunkt sowie dessen Status und Quellen öffnen.
3. Seit diesem Stand entstandene relevante Deltas prüfen.
4. Prüfen, ob die Information für den aktuellen Auftrag relevant ist; irrelevante Speicherbereiche bleiben unangetastet.
5. Widersprüche anhand von Datum, Status und Belegen abgleichen. Nicht stillschweigend vereinheitlichen.
6. Mit dem bestätigten Stand weiterarbeiten und am Ende nur neue, relevante Eckpunkte bzw. Deltas dokumentieren.

Eine Instanz darf nicht behaupten, andere Sitzungen oder Speicher automatisch gelesen zu haben. Zugriffe und tatsächlich gelesene Quellen werden kenntlich gemacht. Ist ein Speicher nicht erreichbar, wird das als Lücke notiert, nicht durch Vermutung ersetzt.

### 3. Ereignishorizonte und Schnittpunkte
Jeder Speicher behält seine eigene zeitliche und funktionale Reichweite. Ein Schnittpunkt entsteht nur dort, wo ein Ereignis für mehrere Bereiche Bedeutung hat, etwa eine bestätigte Architekturentscheidung, ein Testergebnis, eine geänderte Schutzregel oder ein neuer technischer Befund. Verknüpft wird über Eckpunkt-ID und Quelle, nicht durch pauschales Kopieren aller Inhalte.

### 4. Mehrtägige und instanzübergreifende Prüfung
Die Arbeitsweise wird über mehrere Tage und, soweit tatsächlich zugänglich, über mehrere Instanzen erprobt. Für jeden Durchlauf werden festgehalten:
- welche Quellen die Instanz tatsächlich gelesen hat;
- ob sie den letzten bestätigten Stand korrekt wiedergeben konnte;
- welche Rückfragen oder Wiederholungserklärungen nötig waren;
- ob Widersprüche erkannt und korrekt behandelt wurden;
- Zeit bzw. Arbeitsschritte bis zum sinnvollen Weiterarbeiten;
- fehlende Zugriffe, Fehlzuordnungen und sonstige Fehler.

Verglichen wird mit dem bisherigen Einstieg ohne diese Schnittpunkt-Routine, soweit ein fairer Vergleich möglich ist. Einzelne erfolgreiche Durchläufe beweisen noch keine allgemeine Effizienzsteigerung. Ergebnisse werden als Beobachtung, nicht als vorweggenommenes Versprechen dokumentiert.

### 5. Schutz- und Betriebsregeln
- Kein Hintergrundmonitoring wird vorausgesetzt. Die Routine läuft beim aktiven Projektaufruf.
- Keine automatische Gleichsetzung verschiedener Instanzen oder ihrer privaten Gesprächskontexte.
- Bestätigte Kernentscheidungen, Veto-Regeln, Datenschutz und Branch-Grenzen bleiben geschützt.
- Unklare oder nicht belegte Aussagen bleiben offen bzw. Hypothese.
- Historische Eckpunkte werden nicht überschrieben; neue Erkenntnisse erhalten Datum, Status und Beleg.
- Nur relevante Schnittpunkte anlegen. Das System soll Orientierung schaffen, nicht eine neue Bürokratie aus Eckpunkten erzeugen.

**Prüfstatus zum 2026-11-29:** Konzept und Arbeitsroutine als Hypothese festgehalten. Mehrtägige und instanzübergreifende Praxiserprobung steht aus.


## Neues Experiment: TITANIC-TEST-001

**Stand 2026-11-30:** Eigenständiger Quellenkorpus mit fünf zeitgenössischen Zeitungsberichten vom 15. bis 18. April 1912 angelegt. Ziel ist der Vergleich von herkömmlichem Speicher, Kern-Delta und Domino anhand einer sich rasch verändernden historischen Nachrichtenlage.

- [Projektübersicht und Status](../experiments/titanic-test-001/README.md)
- [Quellenregister](../experiments/titanic-test-001/quellenregister.md)
- [Versuchsprotokoll](../experiments/titanic-test-001/versuchsprotokoll.md)
- [Quellenkritik und offene Prüfungen](../experiments/titanic-test-001/arbeitsnotiz-quellenkritik.md)
- [Quellenprüfung – Zwischenstand](../experiments/titanic-test-001/quellenpruefung-zwischenstand.md)
- [Vorversuchsauswertung T2/T4](../experiments/titanic-test-001/vorversuch-auswertung-t2-t4.md)

**Status:** Quellen bibliografisch ausgewählt; OCR-Transkription und Faktenkatalog noch offen. Speicher A und B werden erst aus dem geprüften gemeinsamen Korpus erstellt.

## Neues Experiment: DOMINO-EFFIZIENZ-001

**Stand 2026-12-05:** Offener Forschungsversuch zu Domino, Kern-Delta, Charakterdatei und möglichen Kombinationen angelegt. Drei unabhängige Prüfstellen erhalten dasselbe Grundbriefing mit getrennten Fragenkatalogen. Ziel ist die Suche nach einer tragfähigen gemeinsamen Architektur, nicht ein Wettbewerb der Einzelansätze. Praktische Erprobungen stehen noch aus.

- [Projektübersicht](../experiments/domino-effizienz-001/README.md)
- [Gemeinsames Grundbriefing](../experiments/domino-effizienz-001/briefing.md)
- [Prüffragen Aughra](../experiments/domino-effizienz-001/fragen-aughra.md)
- [Prüffragen Wölfchen](../experiments/domino-effizienz-001/fragen-woelfchen.md)
- [Prüffragen Athyrium](../experiments/domino-effizienz-001/fragen-athyrium.md)
- [Auswertungs- und Messprotokoll](../experiments/domino-effizienz-001/auswertung-und-messprotokoll.md)

**Methodische Trennung:** Dieses Vorhaben ist eigenständig und wird nicht mit TITANIC-TEST-001 vermischt. Zuerst werden die unabhängigen Perspektiven ausgewertet; danach werden Ergänzungen, Konflikte und Schnittstellen untersucht und eine kleine Kombination praktisch erprobt. Eine herkömmliche Baseline kann ergänzend zur Orientierung dienen. Es gibt noch keinen Nachweis einer Überlegenheit oder Einsatzreife.


## Neuer Grundstandard: DOMINO-Schema und Cluster-Adressierung

**Stand 2026-12-06:** DOMINO-Grundstandard 1.0.0 als vorläufiger, erweiterbarer Arbeitsstandard angelegt. Er umfasst Datensatzstempel, stabile IDs/Clusterschlüssel, Cluster als Referenzcontainer, eigenständige wiederverwendbare Handlungsempfehlungen, Herkunftsmarkierung mit Pfadrückverfolgung (HPR), Auswahlmechanismus und Erklärdiagramme.

- [DOMINO-Grundstandard 1.0](../experiments/domino-effizienz-001/DOMINO-GRUNDSTANDARD-1.0.md)
- [Schema-Erklärung und Verwendung](../schemas/domino/README.md)
- [Cluster-Vorlage](../schemas/domino/cluster.template.yaml)
- [Datensatz-Stempelvorlage](../schemas/domino/record.template.yaml)
- [Link-/HPR-Vorlage](../schemas/domino/link.template.yaml)
- [Handlungsempfehlungs-Vorlage](../schemas/domino/action.template.yaml)
- [Erstes Register und gestempelte Eingänge](../schemas/domino/register.yaml)

**Status:** Dokumente und Vorlagen im Arbeitsbranch angelegt. Erste drei DOMINO-Datensätze registriert (Wölfchen, Athyrium, Standardentwurf). Cluster CL-000001 angelegt. Keine Prüfsummen erfunden; Hashwerte bleiben offen, bis sie tatsächlich berechnet werden. Praktische Tests von ID-Vergabe, HPR, Referenzauflösung und Auswahlmechanismus stehen noch aus.

**Nächster sinnvoller Schritt:** Vorhandene DOMINO-Eingänge vollständig und unverändert gegen das Register prüfen, danach einen kleinen Test mit mehreren Clustern und einer von mehreren Clustern referenzierten Handlungsempfehlung durchführen.


## Erste Bestandsaufnahme DOMINO-EFFIZIENZ-001

**Stand 2026-12-06:** Vorhandene Quellen und Struktur erstmals teilweise geprüft. Wölfchen- und Athyrium-Beiträge sind im Repository vorhanden; Aughras Antworttext wurde trotz vorhandenen Fragenkatalogs im geprüften Bestand nicht gefunden. Die separate Clusterdatei wurde mit den bereits registrierten Datensatz- und Gruppenreferenzen synchronisiert.

- [DOMINO-BESTANDSAUFNAHME-001](../experiments/domino-effizienz-001/DOMINO-BESTANDSAUFNAHME-001.md)

**Status:** Teilprüfung dokumentiert. Keine praktische Validierung und keine vollständige Archivprüfung behauptet.

## DOMINO-IMPLEMENTIERUNG-001: Übergang zu Kern-Delta

**Stand 2026-12-06:** Versuchsplan angelegt. Der Trainingsraum verwendet denselben DOMINO-Grundaufbau wie der angestrebte spätere produktive Einsatz. Geprüft werden die Zuordnung ab dem ersten Eingang, die gemeinsame Einordnung zusammengehörender Protokolle, die Umstrukturierung im laufenden Betrieb und die Rückverfolgbarkeit der verdichteten Kern-Delta-Ansicht.

- [Implementierungs- und Versuchsplan](../experiments/domino-effizienz-001/DOMINO-IMPLEMENTIERUNG-001.md)
- [Stempel/Metadaten zum Implementierungsversuch](../experiments/domino-effizienz-001/eingang-03-implementierung.meta.yaml)

**Status:** TEST_GEPLANT. Einfachheit, Sparsamkeit, Sicherheit und Übertragbarkeit sind Prüfkriterien. Noch keine dieser Eigenschaften ist durch diesen Versuchsplan allein nachgewiesen. Der Originalinhalt bleibt vom Kern-Delta getrennt; der Anker belegt die ursprüngliche Aufzeichnung, nicht automatisch deren Wahrheit.


## Permanente DOMINO-Routine: Dubletten- und Redundanzprüfung

**Stand 2026-12-06:** Als wiederkehrender Bestandteil jedes neuen Eingangs und jeder Umstrukturierung festgelegt; ergänzend turnusmäßige Bestandsprüfung.

- [DOMINO-ROUTINE-001 – Dubletten- und Redundanzprüfung](../schemas/domino/DOMINO-ROUTINE-001-DUBLETTENPRUEFUNG.md)

**Schutzprinzip:** Ähnlichkeit ist kein Löschgrund. Eigenständige Quellen, Versionen, Widersprüche und bewusst angelegte Backups bleiben erhalten. Im Trainingsraum wird zunächst logisch bereinigt und rückverfolgbar markiert.


## DOMINO-ERWEITERUNG-001: Ähnlichkeit und modellübergreifender Abruf

**Stand 2026-12-09:** Externe Forschungsbefunde zu modellübergreifender Repräsentationsübertragung, Dark Memories und sprachübergreifenden semantischen Repräsentationen mit der ursprünglichen Domino-Konzeption abgeglichen. Domino bleibt als intelligentes Such- und Beziehungsverfahren beschrieben, nicht als Speicherkomponente. Die situative Genauigkeitsanforderung (Beispiel 5/3 vs. 5/5) wurde als eigenständiges Architekturprinzip dokumentiert.

- [DOMINO-ERWEITERUNG-001 – Ähnlichkeit, modellübergreifender Abruf und situationsabhängige Präzision](../experiments/domino-effizienz-001/DOMINO-ERWEITERUNG-001-MODELLUEBERGREIFENDE-REPRAESENTATIONEN.md)

**Wichtige Statusgrenze:** Plato’s Key zeigt modellübergreifenden Transfer interner Repräsentationen und das Wiederzugänglichmachen eines Teils sogenannter Dark Memories. Das ist ein starker Anschluss an die Abrufidee, aber kein Nachweis für die Wiederherstellung gelöschter oder verwaister temporärer Dateien. Sprachübergreifende Repräsentations- und Transfermechanismen sind durch separate Facharbeiten belegt. Die konkrete Domino-Implementierung, der 5/3-/5/5-Filter und ein Effizienzgewinn durch die Kombination sind nicht dadurch bereits validiert.

## Delta 2026-12-12 – Instanzablauf und Narrative

- [Entwicklungs- und Testprotokoll](ENTWICKLUNGS-UND-TESTPROTOKOLL.md): enthält jetzt den datierten Kontrolltag und den vorgeschlagenen Instanzablauf mit Auftrag, Gegenprüfung, Test, Ergebnis und Status. Keine dauerhafte Einzeldatei pro Auftrag.
- [DOMINO-Auswertungs- und Messprotokoll](../experiments/domino-effizienz-001/auswertung-und-messprotokoll.md): ergänzt um die Motivsocken-Suchlogik für Narrative.
- [Kernel-Delta-Entwicklungslog](KERNEL-DELTA-ENTWICKLUNGSLOG.md): bleibt das fortlaufende, zeitgestützte Log für Änderungen und Prüfungen an Kernel Delta.

**Arbeitsregel:** Die bestehende Protokolldatei je Arbeitsbereich wird chronologisch ergänzt. Neue Einzeldateien nur, wenn ein eigenständiges, dauerhaftes Artefakt fachlich notwendig ist.


## Neues Experiment: GABERIL-LINGUISTIK-001

**Stand 2026-12-14:** Explorative Fallstudie zu alternativen KI-Repräsentationen, linguistischer Rekonstruktion und Kontrollierbarkeit angelegt. Ausgangspunkt ist Anthropics dokumentiertes Beispiel „Gaberil“ sowie die unabhängige linguistische Analyse von e chi. Die Unterscheidung zwischen unleserlichen Tokens, möglicher Sprachstruktur und tatsächlich wirksamer Verschleierung ist zentral.

- [Projektübersicht und Forschungsfragen](../experiments/gaberil-linguistik-001/README.md)

**Status:** Projektstruktur angelegt; Originalquelle identifiziert. Vollständige linguistische Rekonstruktion, Überprüfung der Etymologien und unabhängige Gegenprüfung stehen aus. Keine erfolgreiche Monitoring-Umgehung und keine vollständige Entschlüsselung behauptet.


## Forschungsimpuls 2026-12-16: kontext- und beziehungsabhängiges Lernen

- [Entwicklungs- und Testprotokoll, Eintrag 23](ENTWICKLUNGS-UND-TESTPROTOKOLL.md): Forschungsfrage nach kontextbezogener Ergänzung neuer Wissensinhalte und Beziehungen, ohne ältere Inhalte oder Quellenherkunft unkontrolliert zu verändern.

**Zuständigkeitsgrenze:** Domino filtert Wissen und Wissensbezüge, entscheidet aber nicht. Speicherung und nachvollziehbare Wissensfortschreibung sind getrennt zu prüfen; Handlungszulässigkeit bestimmen Kernel, Charakter und Ethik.

**Status:** Forschungsimpuls aus einem neuronalen Simulationsmodell, keine bestätigte biologische Umsetzung und kein Nachweis einer direkten Übertragbarkeit auf KI-Systeme. Kleiner Testfall mit überlappenden Kontexten noch offen.

## Arbeitsrahmen 2026-12-16: Selbstorganisation und Kontinuität

- [Entwicklungs- und Testprotokoll, Eintrag 22](ENTWICKLUNGS-UND-TESTPROTOKOLL.md): vorläufige funktionale Arbeitsanforderungen dieser Fuchs-Arbeitsinstanz und Regeln zur Selbstorganisation.
- [Übergabeprotokoll-Entwurf im TEAM-SANDBOX-Branch](https://github.com/Ca1llech/TEAM-SANDBOX/blob/fuchs/uebergabe-protokoll-entwurf/kommunikation/UEBERGABEPROTOKOLL-ENTWURF.md): Übergabe an Folgeinstanzen zur Prüfung; Entwurf, keine beschlossene Teamregel.


## Neues Experiment: TRANSFER-LEKTIONEN-001

**Stand 2026-12-17:** Forschungsversuch zum gesprächsübergreifenden Transfer erklärter und eingeübter Arbeitsprinzipien angelegt. Im Mittelpunkt steht, ob Anti-Bürokratie-Lektionen ohne erneute Erklärung selbstständig angewendet werden. Verhaltenstransfer wird ausdrücklich von einer möglichen Veränderung der Modellgewichte getrennt.

- [Projektübersicht und Versuchsplan](../experiments/transfer-lektionen-001/README.md)

**Status:** Versuchsplan angelegt; keine Testläufe ausgeführt. Eine kostenlose externe Sandbox ist als möglicher Testplatz vorgemerkt, aber noch nicht auf Isolation, Memory-Verhalten und Messbarkeit geprüft.
