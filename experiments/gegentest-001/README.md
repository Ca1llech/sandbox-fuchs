# GEGENTEST-001 – Synthetischer Architektur-Gegentest

**Ziel:** Quellenkritik, Widerspruchserhalt, Zeitbezug, Quellenabhängigkeit, Redundanzkontrolle und ergänzende Zusammenarbeit von Verarbeitungsmodi prüfen.

Der Korpus ist vollständig erfunden, damit vorbestehendes Weltwissen möglichst wenig Einfluss auf das Ergebnis hat.

## Dateien

- [Korpus und identische Prüfaufgaben](korpus.md)
- [Versuchsprotokoll, Fairnessprüfung und Auswertungsregeln](versuchsprotokoll.md)

## Trennung der Untersuchung

1. **Speicher-/Domino-Ablation:** A konventioneller Speicher, B Kern-Delta ohne Domino, C Kern-Delta mit Domino.
2. **Modus-Ergänzung:** M1 Vollprotokoll, M2 fester Kernel-Filter, M3 adaptiver Filter, M4 Pause/Selbstprüfung; erst Einzelprofile, dann Kopplung bei gleichem Gesamt-Prüfbudget.

Die beiden Untersuchungen werden getrennt ausgewertet. Kein Modus ist vorab als Sieger oder Chefmodus festgelegt.

## Vertraulichkeit der Lösung

Die Lösungsliste wird bewusst **nicht in diesem Repository-Zweig abgelegt**. Alle Testarme dürfen nur den Korpus und die für alle identischen Aufgaben erhalten. Wer die Lösung kennt, darf nicht als Prüfling oder verblindeter Bewerter eingesetzt werden.

## Status

Korpus und Protokoll sind erstellt und einer logischen Fairnessprüfung unterzogen. Noch kein A/B/C- oder M1–M4-Lauf wurde durchgeführt. Es gibt daher noch keine Testergebnisse und keinen Leistungsnachweis.


## Erster Pilotlauf (01.12.2026)

Ein manueller Struktur- und Informationserhalt-Pilot wurde dokumentiert: [Pilotlauf und Befund](pilotlauf-2026-12-01.md). Ergebnis: Kern-Delta erhält die geprüften Konflikte; Domino macht einzelne Beziehungen sichtbarer, aber ein Zuverlässigkeits- oder Effizienzgewinn ist noch nicht nachgewiesen. Unabhängige A/B/C-Läufe stehen aus.
