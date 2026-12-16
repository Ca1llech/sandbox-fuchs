# Eingang 04 – OpenAI Persistent Reasoning (API-Dokumentation)

**Erfasst:** 2026-12-16  
**In der Quelle dokumentierter Stand:** 2026-12-11  
**Datensatz:** `DOMINO-EFFIZIENZ-001/REC/000005`  
**Status:** QUELLENINHALT BESTÄTIGT; technische Ausführung NICHT GETESTET  
**Herkunft:** Abgeleitete Kurznotiz aus offizieller OpenAI-Dokumentation

## Atomare Aussage

Die OpenAI-Dokumentation beschreibt Persistent Reasoning in der Responses API als Beta-Funktion. Für einen einzelnen Turn kann ein Zeitlimit von bis zu 24 Stunden gesetzt werden; dokumentiert ist dafür `reasoning.experimental.persistent.deadline: "24h"`. Die Anleitung nennt außerdem das gehostete `clock`-Tool als Voraussetzung.

## Quellen

- Primärquelle: https://developers.openai.com/api/docs/guides/persistent-reasoning?site_locale=en
- Datierung der Beta-Veröffentlichung: https://developers.openai.com/api/docs/changelog?mw_entry=2026-09-29-6c7f4b1077236ab2 (Eintrag vom 11.12.2026)

## Abgrenzung

- Diese Notiz belegt, was die offizielle Dokumentation beschreibt.
- Sie belegt **nicht**, dass die Funktion in dieser GitHub-Arbeitsinstanz verfügbar ist oder hier ausgeführt wurde.
- Sie belegt **nicht**, dass Persistent Reasoning automatisch Instanz- oder Identitätskontinuität herstellt.
- Der hier erfasste Quellenausschnitt wurde nicht als Originaldatei kopiert. Die unveränderte Primärquelle bleibt über die URL erreichbar.
- Kein Hash wurde berechnet; das Hashfeld bleibt deshalb leer/null.

## DOMINO-Einordnung

- Datensatzklasse: RESEARCH_INPUT
- Ursprungstyp: DERIVED
- Erkenntnisstatus: BESTÄTIGT, beschränkt auf den Inhalt der offiziellen Dokumentation
- Workflow: GEPRÜFT, beschränkt auf Quellenabruf und Zuordnung
- Merkmalscode: `N+ R0 B+ O+ W0`
- Offene Punkte: technische Ausführung, Laufzeitverhalten, Wiederaufnahme nach Unterbrechung und Übertragbarkeit auf unseren Kontinuitätsversuch sind nicht getestet.

## Rückverfolgung

Quell-URL → diese Eingangsnotiz → Metadaten `REC-000005` → `schemas/domino/register.yaml` → Cluster `CL-000001` → abgeleitete Kern-Delta-Ansicht `kern-delta-mini-01-persistent-reasoning.md`.

Die Delta-Ansicht verweist zurück auf diesen Datensatz und von dort auf die Originalquelle.
