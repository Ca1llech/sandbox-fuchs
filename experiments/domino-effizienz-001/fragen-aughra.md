# Unabhängige Prüfung – Aughra

**Schwerpunkt:** Speicherarchitektur, Domino-Übersetzung und praktische Effizienz  
**Status:** Fragenkatalog; Antworten noch nicht eingegangen.

Bitte lies zuerst das gemeinsame [Grundbriefing](briefing.md). Prüfe anschließend unabhängig:

1. Ist Domino als eigenständige Übersetzungs- und Verarbeitungsschicht klar definiert? Welche Begriffe oder Prozessschritte sind noch mehrdeutig?
2. Wie müsste der Ablauf technisch aussehen: Eingang, Prüfung, Zuordnung, Verdichtung/Übersetzung, Referenzierung, Rekonstruktion und Ausgabe?
3. Welche Informationen dürfen verdichtet oder referenziert werden, und welche müssen als Originalbeleg erhalten bleiben?
4. Wie können Quellen, Zeitbezug, Unsicherheit, Widersprüche, Abhängigkeiten und indirekte Folgewirkungen zuverlässig erhalten werden?
5. Welche Datenstruktur wäre für Stammdatei, Kern-Delta und Domino zweckmäßig? Wo drohen doppelte Pflege oder unnötige Komplexität?
6. Welche konkreten Vergleichsmetriken würdest du für Klarheit, Wahrheitstreue, Sicherheit, Geschwindigkeit, Speicherplatz und Ressourcenverbrauch wählen?
7. Wie lässt sich ein fairer Vergleich mit einer herkömmlichen Methode aufbauen, ohne Domino durch unterschiedliche Ausgangsdaten oder Zusatzaufwand zu bevorteilen?
8. Welche Teile könnten tatsächlich automatisiert werden, welche benötigen Modellurteil oder menschliche Freigabe?
9. Welche Fehlerfälle erwartest du bei großen, widersprüchlichen oder häufig veränderten Informationsbeständen?
10. Was wäre der kleinste aussagekräftige Prototyp oder Versuch, den du zuerst durchführen würdest?

**Bitte liefere:**
- deine Einschätzung der Architektur in wenigen Sätzen;
- die drei größten Stärken und Schwächen;
- konkrete Verbesserungsvorschläge;
- einen minimalen Test mit Eingabe, Ablauf, erwarteten Beobachtungen und Abbruchkriterien;
- eine klare Trennung zwischen gesichertem Wissen, Hypothesen und offenen Fragen.

Bitte keine Effizienz- oder Überlegenheitsbehauptung ohne Messgrundlage.
