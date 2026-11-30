# Lernskript Experience Engineering – Übersicht & Lernplan

Dieses Skript ersetzt den Vortrag, den die Folien von Prof. Schild voraussetzen. Pro Vorlesung gibt es eine Datei mit:

1. **Worum geht's?** – das große Bild in zwei, drei Sätzen
2. **Erklärung** – die Folieninhalte ausformuliert, mit Beispielen aus Impfany (Top-Down-Shooter, Wellen, Imps). Die wichtigen Grafiken der Vorlesung (Modelle, Diagramme, Tabellen) sind als Folienbild direkt beim passenden Abschnitt eingebunden (Ordner `img/`).
3. **Merksätze / Prüfungsfallen** – was man sicher sagen können muss
4. **Quizfragen mit Musterantworten** – die Originalfragen des Profs (siehe `Quiz/Quizfragen.md`)
5. **Videos** – auf YouTube geprüfte Links (alle existieren, Stand 30.11.2026). ⭐ = zuerst schauen, der Rest ist zur Vertiefung.

> **Ehrlicher Hinweis zu den Videos:** Ich habe die Videos nach Titel, Kanal und Beschreibung ausgewählt und geprüft, dass sie existieren. Angeschaut habe ich sie nicht. Bevorzugt habe ich seriöse Quellen: NN/g (Nielsen Norman Group), GDC-Talks, Game Maker's Toolkit, Extra Credits und numiqo. numiqo (früher DATAtab) ist die Seite, aus der der Prof seine Statistik-Grafiken hat. Wenn ein Video nichts taugt, nimm das nächste aus der Liste.

## Die Dateien

| Nr. | Vorlesung (PDF) | Kernthemen | Datei |
|---|---|---|---|
| 00 | Organization and HCI Definitions | HCI, Usability vs. UX, ISO 9241-210 (UCD-Zyklus) | [01_EE0_HCI_Usability_UX.md](01_EE0_HCI_Usability_UX.md) |
| 01 | Intro Game User Research | GUR, 4 Messmethoden, standardisierte Fragebögen, SUS, UEQ, NASA-TLX, Wizard of Oz | [02_EE1_Game_User_Research_Methoden.md](02_EE1_Game_User_Research_Methoden.md) |
| 02 | Evaluating Experiences | Fun, Flow, Immersion, Präsenz, GEQ, PXI, kontrollierte Experimente | [03_EE2_Game_Experience_Experimente.md](03_EE2_Game_Experience_Experimente.md) |
| 03 | Game User Data Analysis | Skalenniveaus, Häufigkeiten, Lage- & Streumaße, Boxplot, Histogramm | [04_EE3_Datenanalyse_Statistik.md](04_EE3_Datenanalyse_Statistik.md) |
| 04 | Understanding the User | Norman-Gulfs, Zühlke, Shneiderman, Sinne, Gestaltgesetze, mentale Modelle | [05_EE4_Understanding_the_User.md](05_EE4_Understanding_the_User.md) |
| 05 | Information Balancing | Entscheidungen, Consequences-Pyramide, Decision Scope & Pacing, Partial Predictability, Starvation/Glut | [06_EE5_Decisions_Information_Balancing.md](06_EE5_Decisions_Information_Balancing.md) |
| 06 | Feedback Systems | 4 Linsen, Juice, Feedback Loops, SDT, CET, 12 Motivationseffekte, Ethik | [07_EE6_Feedback_Reward_Systems.md](07_EE6_Feedback_Reward_Systems.md) |

## Wie die Themen zusammenhängen

Der Kurs folgt einem Kreislauf, und genau den erzählt auch eure Präsentation:

```
Messen (EE1–EE3)                 →  Verstehen & Verbessern (EE4–EE6)       →  Wieder messen (EE7)
Beobachten, Fragen, Hypothesen      Interface (Gulfs, Shneiderman, Gestalt)     T2 mit Build B
Kontrolliertes Experiment (PXI)     Entscheidungen & Information Balancing      A vs. B vergleichen
Statistik: Mittelwert, Boxplot      Feedback & Belohnung (Motivation)           Reflexion
```

Dahinter steckt der **UCD-Zyklus aus ISO 9241-210** (EE0): Kontext verstehen → Anforderungen → Lösung → Evaluation → von vorn. Den Satz solltest du in der Prüfung sofort parat haben.

## Lernplan bis zur Präsentation (Do 03.12.)

Laut Orga-Folie 28 können **alle Quizfragen und alles, was auf den Folien steht**, in der Präsentation bzw. der Fragerunde (15–20 Min.) drankommen. Während der Präsentation ist **keine KI erlaubt**: Du musst es frei erklären können.

| Wann | Was | Ziel |
|---|---|---|
| **Tag 1** (Mo) | EE0 + EE1 + EE2 lesen, je die ⭐-Videos | Begriffe sitzen: Usability/UX, UCD, Methoden, SUS, Flow, Immersion vs. Präsenz, PXI, H0/H1, between/within |
| **Tag 1 abends** | EE3 Statistik + numiqo-Videos | Boxplot an euren eigenen EE3-Daten erklären können |
| **Tag 2** (Di) | EE4 + EE5 + EE6 lesen, ⭐-Videos | Gulfs, 8 Regeln, Gestalt, Decision Scope, Starvation/Glut, 4 Linsen, SDT, 3 Effekte |
| **Tag 2 abends** | Alle Quizfragen **ohne Unterlagen** laut beantworten, Lücken nachlesen | In `Quiz/Quizfragen.md` abhaken |
| **Tag 3** (Mi, Abgabe) | Jede Theorie an **einem Impfany-Beispiel** üben (steht in jeder Datei) | Der Prof bewertet, wie gut ihr Entscheidungen „to the content of this course“ in Bezug setzt |

**Lerntipp:** Die Folien des Profs sind Stichworte. Prüfe dich deshalb immer mit der Frage „Kann ich das in 3 Sätzen erklären **und** ein Beispiel aus unserem Spiel nennen?“. Wenn ja, sitzt es.

## Bewertung in einem Satz

Laut Folie 21–24 gibt die Note „+“, wer Begriffe **reflektiert** auf das eigene Spiel anwendet, **mehrere** Verbesserungen begründet (Shneiderman, die **meisten** Gestaltgesetze, Feedback mit Frequenz/Rhythmus/Design, Decision Walkthrough mit Glut/Starvation) und **alle Fragen richtig** beantwortet. Wer mehr als ein Teilkriterium schlechter als „–“ hat, fällt durch. Zu spät kommen = 5.

Weiterführend: [Docs/Impfany/EE-Lerngraph.md](../../Docs/Impfany/EE-Lerngraph.md) (was für Impfany schon da ist und was fehlt).
