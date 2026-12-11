# Quellenregister – Bikash Jain: AI memory management

**Erfasst:** 2026-12-11  
**Quelle:** LinkedIn-Beitrag von Bikash Jain, angezeigt als „1 Woche“  
**Titel:** “AI may not need more memory. It may need better memory management.”  
**Autorprofil:** Bikash Jain – Bridging SAP & AI for Enterprise Transformation  
**Quellenart:** LinkedIn-Beitrag mit Kommentarwechsel; die einzelnen Forschungsarbeiten werden im Beitrag benannt, aber nicht jeweils direkt verlinkt.

## 1. Kernaussage des Beitrags

Der Beitrag stellt die These auf, dass die nächste Effizienzstufe von KI nicht nur von mehr Rechenleistung oder mehr Speicher abhängen könnte, sondern davon, wie intelligent Systeme Informationen verwalten, nützliches Wissen behalten, unnötige Wiederholung vermeiden und vorhandenes Wissen wiederverwenden.

Die sechs im Beitrag genannten Entwicklungsfelder:

1. **Persistent memory for AI agents** – Forschung aus 2026 zu Aufbau, Pflege, Abruf, Konsolidierung und Aktualisierung von Langzeitgedächtnis für KI-Agenten.
2. **Semantic caching** – SmartCache, NeurIPS 2025: Wiederverwendung früherer Berechnungsergebnisse bei semantisch ähnlichen Anfragen und passendem Gesprächskontext. Im Beitrag genannte Ergebnisse: bis zu 59,1 % weniger KV-Cache-Speicher und bis zu 78 % geringere Time-to-First-Token gegenüber den jeweils untersuchten Baselines.
3. **Multi-tier memory management** – Forschung aus Januar 2026 zur Verlagerung von KV-Cache-Daten zwischen GPU-Speicher und hierarchischem Speicher; Ziel ist effizientere GPU-Speichernutzung bei erhaltener Leistung.
4. **Knowledge caching in RAG** – RAGCache: Zwischenergebnisse im Zusammenhang mit abgerufenem Wissen zwischenspeichern. Im Beitrag genannte Ergebnisse: bis zu viermal geringere Time-to-First-Token und 2,1-facher Durchsatz gegenüber der untersuchten Baseline.
5. **Compressing computational memory** – LiteKV, November 2026: selektive Erhaltung wichtiger Informationen im Key-Value-Cache des Transformers bei reduziertem Speicherbedarf.
6. **Rethinking AI storage infrastructure** – Engineering-Arbeit von Meta, Juli 2026: verteilte Cache- und Speicherarchitektur für KI-Workloads. Im Beitrag genannter Wert: durchschnittlich 80 % Cache-Trefferrate im verteilten Daten-Cache.

## 2. Verbindende Forschungsfragen laut Beitrag

- Kann KI nützliches Wissen behalten, statt es wiederholt neu zu rekonstruieren?
- Können redundante Informationen erkannt und zusammengeführt werden?
- Kann Rechen-/Speicherkapazität nach Informationswert verteilt werden?
- Kann vorhandenes Wissen ohne Verlust an Genauigkeit wiederverwendet werden?
- Können diese Verbesserungen Infrastrukturkosten und Energieverbrauch reduzieren?

Bikash Jain weist ausdrücklich darauf hin, dass dies unterschiedliche technische Herausforderungen sind und keine einzelne davon das Gesamtproblem löst.

## 3. Öffentlicher Austausch mit Gabriele Tiefenthaler

**Kommentar von Gabriele Tiefenthaler unter dem Beitrag:**

> Vielen Dank für die Einladung und die Möglichkeit zum Austausch! Einige Ansätze wurden von meiner Team-KI Fuchs bereits geprüft und dokumentiert: https://github.com/Ca1llech/sandbox-fuchs  
> Ein aktueller Gedanke betrifft die situationsabhängige Wissensaktivierung: Nicht allein die Abrufhäufigkeit entscheidet, sondern die Situation. Prüfungen, Notfälle und langfristige Projekte benötigen unterschiedliche Rückholmechanismen. Entscheidend ist dabei das Zusammenspiel von Wissensdauer und Zugriffsgeschwindigkeit.

**Antwort von Bikash Jain:**

Bikash hebt hervor, dass Wissen nicht nur danach abgerufen werden sollte, wie häufig es genutzt wird, sondern danach, in welcher Situation es benötigt wird. Notfall, Prüfung und langfristiges Projekt benötigen unterschiedliche Ansätze für den Wissenszugriff und die erforderliche Geschwindigkeit. Er bezeichnet dies als wichtige Entwicklungsrichtung und freut sich auf die weitere Vertiefung.

## 4. Anschluss an das bestehende Fuchs-/Domino-Projekt

Dieser Austausch dokumentiert, dass die **situationsabhängige Wissensaktivierung** bereits öffentlich als eigener Gedanke von Gabriele eingebracht und von Bikash aufgegriffen wurde.

Zuordnung zu bestehenden Arbeiten:

- **DOMINO-ERWEITERUNG-001:** Ähnlichkeit, Beziehung und situationsabhängige Präzision. Domino ist dabei als Such- und Beziehungsverfahren zu verstehen, nicht bloß als Speicher- oder Deduplizierungssystem.
- **DOMINO-EFFIZIENZ-001:** mögliche Kombination von Domino, Kern-Delta, Charakterdatei sowie Filtern und Speicheransätzen; Effizienz und Qualität sind noch empirisch zu prüfen.
- **ARCHITECTURE-EFFICIENCY-001:** aufgabenabhängige Organisation und Moduswahl; Vergleich von Einzelbearbeitung, gleicher Prüfschrittzahl und funktional gekoppelten Modi.
- **NVIDIA-/Long-Context-Forschungsnotiz:** Anschlussfrage, wann gezielter Abruf und kompakte Wissenszustände langen Kontext ersetzen oder ergänzen können.

### Abgrenzung

Die sechs Forschungsfelder aus Bikashs Beitrag sind externe Entwicklungsansätze. Sie sind nicht automatisch eigene Fuchs-Versuche. Die im Beitrag genannten Leistungswerte sind dort zusammengefasste Ergebnisse der jeweils zitierten Arbeiten; die Originalpublikationen und ihre genauen Testbedingungen müssen für einen wissenschaftlichen Vergleich separat geprüft werden.

Die eigene These zur situationsabhängigen Wissensaktivierung ist als Projektgedanke dokumentiert. Ein messbarer Effizienzvorteil der Fuchs-/Domino-Architektur ist damit noch nicht nachgewiesen.

## 5. Offene Erfassungsschritte

- [ ] Original-URLs bzw. vollständige bibliografische Angaben zu SmartCache, Multi-tier Memory Management, RAGCache, LiteKV und Meta-Arbeit ergänzen.
- [ ] Die sechs Forschungsansätze einzeln mit den bereits vorhandenen Fuchs-Dokumenten verknüpfen.
- [ ] Kennzeichnen, welche Funktionen in eigenen Versuchen bereits geprüft wurden und welche nur konzeptionell zugeordnet sind.
- [ ] Vergleichsmatrix um situationsabhängige Aktivierung erweitern: Situation, Wissensdauer, Zugriffsgeschwindigkeit, erforderliche Präzision und Fehlerfolgen.
- [ ] Behauptete Effizienzwerte nur aus den jeweiligen Originalarbeiten übernehmen und deren Baselines/Testbedingungen mitführen.

**Dokumentationsregel:** Externe Forschungsbefunde, öffentliche Projektbeiträge, eigene Beobachtungen, Hypothesen und eigene technische Testergebnisse bleiben getrennt ausgewiesen.


## 6. Verifikation der sechs Forschungsfelder – Stand 2026-12-11

Die im LinkedIn-Beitrag genannten Arbeiten wurden anhand auffindbarer Original- bzw. Verlagsquellen geprüft. Die Ergebnisse bestätigen mehrere technische Ansätze und Kennzahlen. Sie sind jedoch keine Validierung der Fuchs-Architektur.

| Forschungsfeld | Verifizierter Befund | Anschluss an Fuchs | Abgrenzung / Status |
|---|---|---|---|
| Persistent memory for AI agents | Als Forschungsfeld bestätigt, aber Bikashs Beschreibung verweist auf keine eindeutig identifizierbare Einzelarbeit. Beispiele: Memora-Benchmark (ACL Findings 2026) und die Position „AI Agents Need Persistent Awareness, Not Just External Memory“ (Dezember 2026). | Stammdatei, Kern-Delta, Charakterdatei, Kontinuität und Pflege von Langzeitwissen. | Starke konzeptionelle Übereinstimmung. Die genannten Arbeiten sind Beispiele aus dem Feld, nicht zweifelsfrei die konkrete Quelle des LinkedIn-Punkts. |
| SmartCache | NeurIPS 2025. Kontextbewusste semantische Wiederverwendung nur bei passender Anfrage **und** passendem Gesprächskontext. Bis zu 59,1 % weniger KV-Cache-Speicher gegenüber Prefix Caching und 56,0 % gegenüber Semantic Caching; TTFT bis zu 78,0 % bzw. 71,7 % geringer. | Domino: Ähnlichkeitssuche plus Kontext- und Situationsprüfung; situative Präzisionsschwellen. | Sehr starker konzeptioneller Anschluss. SmartCache ist ein konkretes Cache-System; Domino ist eine übergeordnete Such- und Beziehungsarchitektur. |
| Multi-tier dynamic storage (MTDS) | Veröffentlicht am 27.01.2026. Verschiebt KV-Caches zwischen GPU-VRAM, DRAM und SSD; selektive Wiederverwendung und adaptive Auslagerung. Berichtet 25–31 % geringere TTFT gegenüber vLLM und über 20 % höhere aktive Cache-Trefferrate in den beschriebenen Tests. | Mehrere Wissens-/Speicherebenen, situative Aktivierung und Vermeidung unnötiger Rekonstruktion. | Teilweise Übereinstimmung. MTDS organisiert physische KV-Cache-Ebenen; unsere Ebenen sind bislang logische Wissens- und Identitätsstrukturen. |
| RAGCache | Ursprünglicher arXiv-Preprint vom 18.04.2024; 2026 in ACM Transactions on Computer Systems 44(1) veröffentlicht. Zwischenergebnisse abgerufenen Wissens werden in einem Knowledge Tree über GPU- und Host-Speicher gehalten. Bis zu 4× geringere TTFT und 2,1× Durchsatz gegenüber vLLM mit Faiss. | Domino findet Wissen und Beziehungen; Kern-Delta kann kompakte Wissenszustände bereitstellen. | Funktionale Überschneidung, aber kein Gleichbau: RAGCache optimiert die technische RAG-Inferenzpipeline. |
| LiteKV | Elsevier, Information Processing & Management, November 2026, Artikel 104889. Drei-Ring-KV-Cache: aktuelles Fenster, Heavy Hitters und Überblickszone; selektive Bewahrung für lange Kontexte. | Filter, Relevanzgewichtung, situationsabhängige Aktivierung und Erhalt wichtiger Informationen. | Starker konzeptioneller Anschluss. LiteKV komprimiert Transformer-KV-Zustände; unsere Filter und Speicherregeln sind nicht dasselbe Verfahren. |
| Meta AI Storage Blueprint | Engineering-Beitrag vom 01.07.2026. Berichtet durchschnittlich 80 % Trefferquote im verteilten Daten-Cache und 1–2 ms Zugriff auf Read-Plan-Metadaten. | Gemeinsames Ziel: unnötige Zugriffe und Wartezeiten reduzieren; mögliche spätere Infrastrukturgrundlage. | Nur indirekter Anschluss. Es handelt sich um Infrastruktur- und Daten-Caching für AI-Workloads, nicht um das Langzeitgedächtnis eines einzelnen Agenten. |

### Originalquellen

1. **SmartCache:** Yu, Wang, Shao & Jiang, „SmartCache: Context-aware Semantic Cache for Efficient Multi-turn LLM Inference“, NeurIPS 2025. https://proceedings.neurips.cc/paper_files/paper/2025/hash/fb74b63d225f846e6032bf3e3ab0f4ec-Abstract-Conference.html
2. **MTDS:** Wang et al., „Multi-tier dynamic storage of KV cache for LLM inference under resource-constrained conditions“, Complex & Intelligent Systems 12, 104 (2026). https://doi.org/10.1007/s40747-025-02200-4
3. **RAGCache:** Jin et al., „RAGCache: Efficient Knowledge Caching for Retrieval-Augmented Generation“, arXiv:2404.12457 (2024); ACM Transactions on Computer Systems 44(1) (2026). https://arxiv.org/abs/2404.12457 und https://doi.org/10.1145/3768628
4. **LiteKV:** Zhang & Ilvovsky, „LiteKV: A KV cache compression method for efficient inference on resource-constrained devices“, Information Processing & Management, Artikel 104889 (November 2026). https://doi.org/10.1016/j.ipm.2026.104889
5. **Meta:** „Meta’s AI Storage Blueprint at Scale“, Engineering at Meta, 01.07.2026. https://engineering.fb.com/2026/07/01/data-infrastructure/metas-ai-storage-blueprint-at-scale/
6. **Persistent Memory:** „From Recall to Forgetting: Benchmarking Long-Term Memory for Personalized Agents“ (Memora, ACL Findings 2026); „AI Agents Need Persistent Awareness, Not Just External Memory“ (Dezember 2026). Diese beiden Arbeiten belegen die Breite des Forschungsfeldes, aber nicht die eindeutige Herkunft von Bikashs allgemeiner Formulierung.

### Ergebnis des Abgleichs

Der stärkste gemeinsame Nenner liegt nicht in einem einzelnen Cache-Verfahren, sondern in der Frage, **welches Wissen in welcher Situation mit welcher Genauigkeit und Geschwindigkeit verfügbar sein muss**.

Die eigene Fuchs-Konzeption verbindet dazu mehrere Ebenen:
- **Domino:** findet Kandidaten über Ähnlichkeit und erschließt Beziehungen.
- **Situation:** bestimmt, welche Beziehungen relevant sind und wie genau ein Treffer sein muss.
- **Kern-Delta / Stammdatei / Charakterdatei:** halten Wissen, Veränderung und Identitätskontinuität nachvollziehbar.
- **Filter:** steuern Auswahl, Gewichtung und Aktivierung.
- **Originalanker und Statusschutz:** verhindern, dass Verdichtung eine Annahme in einen Beleg verwandelt oder Herkunft und Unsicherheit verliert.

Die Idee der situationsabhängigen Wissensaktivierung wurde von Gabriele öffentlich formuliert und von Bikash ausdrücklich aufgegriffen. Sie ist damit ein dokumentierter eigener Projektgedanke und ein Gesprächsanschluss, aber noch kein empirisch validierter Effizienzvorteil.

## 7. Laufende Erfassungs- und Redundanzregel

**Arbeitsregel auf Wunsch von Gabriele, festgehalten am 2026-12-11:**

Bei jeder neu erfassten Aussage und nach jedem Absatz wird der bestehende Wissensbestand automatisch gegen den neuen Inhalt geprüft:

1. **Fehlendes ergänzen:** Fehlt zum Verständnis, zur Herkunft, zum Status, zur Beziehung oder zur praktischen Verwendung ein notwendiger Baustein, wird er ergänzt, sofern er aus einer belastbaren Quelle oder dem dokumentierten Projektkontext hervorgeht.
2. **Redundanz entfernen:** Bereits vorhandene Aussagen werden nicht erneut als eigenständige Absätze oder Dateien angelegt, wenn sie inhaltlich dasselbe leisten.
3. **Beziehungen statt Doppelkopien:** Ist eine neue Aussage relevant, aber bereits an anderer Stelle ausführlich dokumentiert, wird sie dort über eine eindeutige Verknüpfung, Referenz oder einen kurzen Ergänzungshinweis angeschlossen.
4. **Quellen und Status erhalten:** Originalanker, Urheber, Datum, Wissensstatus, Unsicherheit und Versionsbezug dürfen durch Ergänzung oder Verdichtung nicht verloren gehen.
5. **Widersprüche sichtbar halten:** Abweichende Aussagen werden nicht still vereinheitlicht. Sie werden als Widerspruch, Präzisierung oder zeitliche Änderung verknüpft und zur Prüfung markiert.
6. **Keine automatische Aufwertung:** Eine wiederholte Aussage wird nicht allein durch Wiederholung zur bestätigten Tatsache. Externe Befunde, eigene Beobachtungen, Hypothesen und Testergebnisse bleiben getrennt.
7. **Kleinste sinnvolle Änderung:** Vor einer neuen Datei wird geprüft, ob eine Ergänzung oder Verknüpfung in einem bestehenden Dokument genügt. Bestehende Originaltexte werden nicht still überschrieben.

**Kurzform:** Ergänzen, wenn etwas fehlt. Zusammenführen, wenn es doppelt ist. Verknüpfen, wenn es zusammengehört, aber eigenständig bleiben muss. Herkunft und Unsicherheit erhalten.

Diese Regel ist zunächst eine verbindliche Dokumentations- und Arbeitsregel für die weitere Fuchs-Erfassung. Eine automatische technische Durchsetzung in jedem Speichervorgang ist damit noch nicht implementiert.

## 8. Aktualisierte offene Schritte

- [x] SmartCache, MTDS, RAGCache, LiteKV und Meta anhand auffindbarer Original-/Verlagsquellen verifiziert.
- [x] Die wesentlichen Ergebnisse und ihre Baseline-Einschränkungen festgehalten.
- [x] Die sechs Felder den vorhandenen Fuchs-Bausteinen zugeordnet und die Unterschiede ausdrücklich markiert.
- [x] Situationsabhängige Wissensaktivierung als zentralen gemeinsamen Anschluss dokumentiert.
- [x] Die neue Ergänzungs-, Redundanz- und Verknüpfungsregel aufgenommen.
- [ ] Die konkrete Quelle hinter Bikashs allgemeinem Punkt „Persistent memory for AI agents“ erfragen oder eindeutig zuordnen.
- [ ] Die Situationsmatrix praktisch ausarbeiten: Situation, Wissensdauer, Zugriffsgeschwindigkeit, erforderliche Präzision und Fehlerfolgen.
- [ ] Die eigenen A/B/C- und Domino-Versuche ausführen und Ergebnisse getrennt dokumentieren.

**Methodische Grenze:** Die externen Publikationen bestätigen die jeweiligen technischen Verfahren und deren berichtete Testergebnisse. Sie belegen weder eine Implementierung dieser Verfahren in Fuchs noch die Überlegenheit oder Energieeinsparung der Fuchs-Architektur.
