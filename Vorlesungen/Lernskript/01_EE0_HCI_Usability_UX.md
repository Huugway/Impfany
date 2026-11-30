# EE0 – HCI, Usability, User Experience, ISO 9241-210

Quelle: `00_Organisation/EE_WS26_00_Organization and HCI Definitions.pdf`, Folien 29–41 (davor Orga)

## Worum geht's?

Bevor man etwas misst oder verbessert, braucht man saubere Begriffe. Was untersucht die **HCI**? Was ist **Usability**, was ist **User Experience (UX)**, und wie hängen sie zusammen? Und mit welchem **Prozess** (ISO 9241-210) entwickelt man nutzerzentriert? Diese Definitionen sind im Bewertungsraster ein eigenes Kriterium („Definitions and basic foundations“).

## Erklärung

### Human-Computer Interaction (HCI)
Ein **interdisziplinäres Forschungsfeld**: Es untersucht, wie Menschen mit softwarebasierten Systemen interagieren. Beteiligt sind Informatik, kognitive Psychologie, Design und Pädagogik. Im Mittelpunkt steht **der Mensch mit seinen Bedürfnissen**, und Systeme werden an ihn angepasst, nicht umgekehrt. Typische Themen sind neue Interaktionsformen sowie Ein- und Ausgabemedien (VR-Controller, Gamepad, Touch). Die größte Konferenz ist die **ACM CHI**.

Folie 30 zeigt drei Blickwinkel:
- **Usability** → man analysiert die **Anwendung**
- **User Experience** → man analysiert den **Nutzer**
- **HCI** → man analysiert die **Beziehung** zwischen beiden

### Usability (Gebrauchstauglichkeit)
- Wie **effizient und effektiv** kann jemand die Funktionen einer Anwendung nutzen, um ein **Ziel** zu erreichen?
- Messbar ist sie **nur bei der Nutzung**.
- Kurzform des Profs: *„eine Anwendung, die nicht frustriert, tut, was sie soll, und Aufwand spart.“*
- Denkmodell: Die Anwendung hat ein Ziel, und die Nutzung ist eine **Aufgabe (Task)**, um es zu erreichen.
- Die ISO 9241-11 definiert Usability über **Effektivität, Effizienz und Zufriedenheit** in einem bestimmten Nutzungskontext. Das steht nicht auf den Folien, ist aber die Standarddefinition und macht in der Prüfung Eindruck.

### User Experience (UX)
- Alles, was jemand **vor, während und nach** der Nutzung **denkt, fühlt und tut**.
- ISO-Definition (EE1, Folie 4): *„A person's perceptions and responses that result from the use or anticipated use of a product, system or service.“* Wichtig ist **„anticipated use“**: UX beginnt schon vor der Nutzung, etwa beim Trailer oder Store-Bild.
- UX ist **dynamisch, kontextabhängig und subjektiv** (Law et al. 2009).
- UX umfasst mehr als die Bedienung: Marke, Kommunikation, Service und Grafikdesign gehören dazu.

### Der Zusammenhang: Usability ist ein Teil der UX
![Usability als Teil der UX: vor, während und nach der Nutzung](img/ee0/folie35.png)
*Vorlesungsfolie (PDF-Seite 35): Usability als Teil der UX: vor, während und nach der Nutzung*

![Schichtenmodell: Utility → Usability → Appeal → Brand Experience](img/ee0/folie36.png)
*Vorlesungsfolie (PDF-Seite 36): Schichtenmodell: Utility → Usability → Appeal → Brand Experience*

Nach Jacobsen & Meyer (Praxisbuch Usability & UX) setzt sich die UX aus vier Teilaspekten zusammen:

| Aspekt | Leitfrage | Impfany-Beispiel |
|---|---|---|
| **Utility / Nützlichkeit** | Ist es nützlich? | Bietet das Spiel überhaupt ein Ziel (Wellen überleben)? |
| **Usability / Gebrauchstauglichkeit** | Ist es leicht und intuitiv bedienbar? | Versteht man WASD + Maus sofort? (PXI *Ease of Control*) |
| **Appeal / Attraktivität** | Sieht es gut aus, fühlt es sich gut an? | Pixel-Look, Treffer-Feedback (PXI *Audiovisual Appeal*) |
| **Brand Experience / Markenwahrnehmung** | Ist der Gesamteindruck stimmig? | Passen Name, Thema (Impfen vs. Imps), Font, Sound zusammen? |

**Merksatz:** *Usability = „Kann ich es gut benutzen?“ (aufgabenbezogen, eher objektiv messbar). UX = „Wie erlebe ich es insgesamt?“ (emotional, subjektiv, auch vor/nach der Nutzung). Usability ist ein Teil der UX.*

### Human-/User-Centered Design (HCD/UCD) und ISO 9241-210
![ISO 9241-210: der UCD-Zyklus (Analyse → Anforderungen → Lösungen → Evaluation)](img/ee0/folie39.png)
*Vorlesungsfolie (PDF-Seite 39): ISO 9241-210: der UCD-Zyklus (Analyse → Anforderungen → Lösungen → Evaluation)*

![Methoden je Phase des UCD-Zyklus](img/ee0/folie40.png)
*Vorlesungsfolie (PDF-Seite 40): Methoden je Phase des UCD-Zyklus*

**HCD** ist ein Ansatz zur Entwicklung interaktiver Systeme: Man stellt **Nutzer, ihre Anforderungen, Aufgaben und Ziele schon in frühen Phasen** in den Mittelpunkt. Man betrachtet Abläufe aus Nutzersicht (**mentales Modell**, siehe EE4) und entscheidet, **welche Usability-Methode zu welchem Zeitpunkt** eingesetzt wird.

ISO 9241-210 („Human-centred design for interactive systems“) beschreibt dafür einen **iterativen Zyklus mit 4 Phasen**:

```
          ┌─────────────────────────────┐
          ▼                             │
  1. Analyse: Nutzungskontext verstehen │
          ▼                             │
  2. Nutzungsanforderungen festlegen    │   wird so lange wiederholt,
          ▼                             │   bis das Produkt die
  3. Gestaltungslösungen entwickeln     │   Anforderungen erfüllt
          ▼                             │
  4. Evaluation: Lösung testen ─────────┘
```

| Phase | Was passiert | Typische Methoden (Folie 40) | Bei Impfany |
|---|---|---|---|
| 1 Analyse | Wer spielt, wo, mit welchem Ziel? | Interviews, Feldstudien, Contextual Inquiry, Fragebögen, Fokusgruppen, Konkurrenzanalyse, Szenarien | EE1: Leute beim Spielen beobachten |
| 2 Anforderungen | Was muss das System dafür können? | Personas, User Stories, User Journey Map, Card Sorting, Storyboards | Offene Fragen + Hypothesen (EE1) |
| 3 Lösungen | Entwürfe bauen | UI-Konzept, Use Cases, Mockups, (Paper-)Prototypen, Styleguides | Build A, dann Build B nach EE4–EE6 |
| 4 Evaluation | Erfüllt die Lösung die Anforderungen? | Nutzerstudien, Fragebögen, Usability-Tests, Heuristiken, Walkthroughs, Expertenreviews | T1 (EE2/EE3) und T2 (EE7) |

Laut ISO soll HCD **Effektivität und Effizienz** steigern, Wohlbefinden, Zufriedenheit, Barrierefreiheit und Nachhaltigkeit verbessern und negativen Folgen für Gesundheit, Sicherheit und Leistung entgegenwirken.

### Warum User Research schwierig ist (Folie 42)
„Telling designers that their babies are ugly“: Entwickler lieben ihre Ideen. Deshalb braucht man **Fakten und Daten** statt Bauchgefühl. Gleichzeitig ist Game Design kreativ und intuitiv. Der Kurs verlangt beides (Folie 8: *Games User Research is contradictive… requires a two-fold approach*):
- **Evidenzbasiert:** Design-Hypothesen in jeder Phase testen (früh, Prototyp, nach Launch)
- **Kreativ:** schnell iterieren bei Mechanik, Feedback, Entscheidungen und Information Balancing

## Prüfungsfallen
- Usability und UX **nicht** gleichsetzen: Usability ist ein **Teil** der UX.
- Die vier ISO-Phasen in der **richtigen Reihenfolge** nennen und betonen, dass es ein **Zyklus** ist (Iteration).
- Bei „Usability“ das Wort **Ziel/Aufgabe** verwenden, bei „UX“ das Wort **vor/während/nach**.

## Quizfragen mit Musterantworten

**What is the difference between Usability and User Experience?**
Usability beschreibt, wie effektiv, effizient und zufriedenstellend man mit einem System eine Aufgabe erledigen kann. Sie ist nur während der Nutzung messbar und betrifft vor allem Funktionalität und GUI. UX ist breiter: Sie umfasst alle Wahrnehmungen und Reaktionen vor, während und nach der (auch erwarteten) Nutzung, also Emotionen, Ästhetik und Marke. Usability ist ein Teil der UX, neben Utility, Appeal und Brand Experience. Beispiel: Impfany kann gut steuerbar sein (Usability) und trotzdem langweilen (schlechte UX).

**Name the 4 phases of ISO 9241-210 (UCD) and explain them roughly.**
(1) Nutzungskontext analysieren: wer, wo, wozu. (2) Nutzungsanforderungen ableiten. (3) Gestaltungslösungen entwickeln (Prototypen). (4) Lösungen mit Nutzern evaluieren. Erfüllt das Ergebnis die Anforderungen nicht, beginnt die Schleife erneut; das Verfahren ist iterativ.

## Videos

- ⭐ [User Experience (UX) vs. Usability – kurz erklärt in 100 Sekunden](https://www.youtube.com/watch?v=QcO2fPAXp-k) – SIC! Software · 🇩🇪 · der Kernunterschied in unter 2 Minuten
- ⭐ [Human Centered Design ISO 9241-210 / Menschzentrierte Gestaltung interaktiver Systeme](https://www.youtube.com/watch?v=4c2TvEQgk3Q) – hci-lecture · 🇩🇪 · Vorlesungsvideo genau zu dieser Norm
- [Principles of Human Centred Design, ISO 9241:210](https://www.youtube.com/watch?v=e9otGlvKdPc) – Guidelines with Jonathan Copeland · 🇬🇧 · die Prinzipien hinter dem Zyklus, falls du tiefer willst
- [What is User Experience (UX)? What is Usability?](https://www.youtube.com/watch?v=6SCdXIK9d_I) – Elementive · 🇬🇧 · zweite Erklärung mit Web-Beispielen
- [Don Norman: The Term "UX"](https://www.youtube.com/watch?v=9BdtGjoIN4E) – NN/g · 🇬🇧 · der Erfinder des Begriffs erklärt, was er damit meinte (kurz)
