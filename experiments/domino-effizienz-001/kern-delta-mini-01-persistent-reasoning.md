# KERN-DELTA-MINI-01 – Persistent Reasoning

**Stand:** 2026-12-16  
**Status:** MANUELL ERSTELLTE ABGELEITETE TESTANSICHT; KEIN AUTOMATISCHER FUNKTIONSTEST  
**Datensatz-ID:** `DOMINO-EFFIZIENZ-001/REC/000005`  
**Cluster:** `DOMINO-EFFIZIENZ-001/CL/000001`

## Ereignis-/Aussagekern

Die offizielle OpenAI-Dokumentation beschreibt Persistent Reasoning in der Responses API als Beta-Funktion mit einer maximalen Turn-Frist von 24 Stunden. Dokumentierte Konfiguration: `reasoning.experimental.persistent.deadline: "24h"`; zusätzlich wird das gehostete `clock`-Tool genannt.

- **Quellengeltung:** Aussage über den Inhalt der offiziellen API-Dokumentation.
- **Nicht daraus ableitbar:** tatsächliche Verfügbarkeit in dieser ChatGPT-Sitzung, erfolgreiche Ausführung, automatische Wiederaufnahme oder instanzübergreifende Identitätskontinuität.
- **Erkenntnisstatus:** BESTÄTIGT innerhalb des eng begrenzten Dokumentationsumfangs.
- **Prüfstatus der technischen Funktion:** NICHT AUSGEFÜHRT.

## Herkunft und Beziehungen

| Knoten | Inhalt | Beziehung |
|---|---|---|
| S1 | Offizielle Anleitung Persistent Reasoning | Primärquelle der Konfigurationsaussage |
| S2 | OpenAI API-Changelog, Eintrag 11.12.2026 | Datierung des Beta-Eintrags |
| REC-000005 | Eingang 04 – abgeleitete Kurznotiz | Erfasst S1 und S2 |
| CL-000001 | DOMINO-ARCHITEKTUR-GRUNDLAGEN | Enthält REC-000005 |
| Diese Datei | Kern-Delta-Mini-Ansicht | Abgeleitet von REC-000005; ersetzt weder Quelle noch Eingangsnotiz |

Quellen:
- S1: https://developers.openai.com/api/docs/guides/persistent-reasoning?site_locale=en
- S2: https://developers.openai.com/api/docs/changelog?mw_entry=2026-09-29-6c7f4b1077236ab2

## Rückverfolgung

**Vorwärts:** S1/S2 → Eingang 04 → REC-000005 → CL-000001 → diese Delta-Ansicht.

**Rückwärts:** Diese Delta-Ansicht → REC-000005 → Eingang 04 → unveränderte externe Primärquelle S1.

## Ergebnis der manuellen Strukturprobe

- Quellen-URL und Erfassungsnotiz sind getrennt.
- Datensatz-ID ist im Register und im Cluster referenziert.
- Die Delta-Ansicht enthält dieselbe atomare Kernaussage und verweist auf REC-000005.
- Die ursprüngliche externe Quelle bleibt unverändert.
- Unbekannte Hashwerte wurden nicht ergänzt.
- Der Status der Quelle wurde nicht auf einen technischen Funktionsnachweis übertragen.

**Befund:** Der manuelle Dokumentations- und Referenzpfad lässt sich in diesem Einzelbeispiel abbilden. Nicht geprüft sind automatische Filterung, Gewichtung, Dublettenerkennung, Hash-Integrität, automatische Delta-Erzeugung oder unabhängige Gegenprüfung durch eine Folgeinstanz.

## Nächster Schritt

Eine Folgeinstanz prüft unabhängig, ob sie aus dieser Delta-Ansicht ohne Zusatzwissen zur richtigen Eingangsnotiz und Primärquelle gelangt und ob sie die Aussage samt Grenzen korrekt rekonstruieren kann. Erst danach kann dieser Teilversuch als gegen geprüft gelten.
