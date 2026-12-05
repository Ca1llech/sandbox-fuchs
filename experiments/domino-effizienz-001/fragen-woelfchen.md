# Unabhängige Prüfung – Wölfchen

**Schwerpunkt:** Logik, Sicherheit, Fehlerquellen und Gegenprüfung  
**Status:** Fragenkatalog; Antworten noch nicht eingegangen.

Bitte lies zuerst das gemeinsame [Grundbriefing](briefing.md). Prüfe anschließend besonders kritisch:

1. Ist die Domino-Logik in sich widerspruchsfrei? Welche Begriffe, Übergänge oder Annahmen sind nicht ausreichend definiert?
2. Wo könnte beim Filtern, Umordnen oder Übersetzen Information verloren gehen, obwohl die Ausgabe zunächst plausibel wirkt?
3. Wie lassen sich stille Bedeutungsverschiebungen, falsche Schlussfolgerungen und verlorene Abhängigkeiten erkennen?
4. Wie verhindert man, dass eine Hypothese durch Verdichtung wie eine bestätigte Tatsache erscheint?
5. Welche Angriffs- und Fehlerflächen entstehen durch Referenzen, Versionswechsel, veraltete Quellen, fehlerhafte Zuordnungen oder manipulierte Eingaben?
6. Wie könnte ein Fehler Domino dazu bringen, Folgeinformationen systematisch falsch zu behandeln? Welche Kaskaden- oder Dominoeffekte wären besonders gefährlich?
7. Welche Schutzmechanismen braucht es gegen unbemerkte Überschreibung, Löschung, Korruption und nicht nachvollziehbare Rekonstruktion?
8. Welche Informationen müssen aus Sicherheits- oder Beweisgründen unverändert erhalten bleiben?
9. Welche Kontrollgruppe und welche Negativtests würden Schwächen sichtbar machen?
10. Welche Beobachtung würde dich davon überzeugen, dass Domino in einem Teilbereich schlechter oder unsicherer ist als die Baseline?

**Bitte liefere:**
- die stärksten Gegenargumente zur Domino-Methode;
- mindestens fünf konkrete Fehler- oder Missbrauchsszenarien, nach Schwere und Erkennbarkeit geordnet;
- geeignete Negativ- und Grenztests;
- notwendige Invarianten und Stop-Regeln;
- eine Einschätzung, welche Risiken durch Tests messbar sind und welche strukturell abgesichert werden müssen.

Bitte nicht nur nach Fehlern suchen: Benenne auch, welche Risiken durch die Architektur tatsächlich reduziert werden könnten. Trenne Beobachtung, Schlussfolgerung und Vermutung.
