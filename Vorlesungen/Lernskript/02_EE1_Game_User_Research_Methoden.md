# EE1 – Game User Research & Methoden der Evaluation

Quelle: `EE1_Beobachtung-Offene-Fragen/EE_WS26_01_IntroGameUserResearch.pdf`

## Worum geht's?

**Game User Research (GUR)** prüft, ob Spielende das Erlebnis haben, das man ihnen geben will. Dafür gibt es **fünf Methodenfamilien**: Psychophysiologie, Usage Metrics, Beobachtung, Selbstauskunft/Fragebögen und Wizard of Oz. Jede hat Stärken und Schwächen. Deshalb empfiehlt der Prof, sie zu **kombinieren**. Den Schwerpunkt bilden **standardisierte Fragebögen** (SUS, ISONORM, UEQ, NASA-TLX): wie man sie benutzt, auswertet und warum man sie **nicht verändern** darf.

## Erklärung

### Game User Research und Game Experience
![Zweigleisiger Ansatz: kreatives Game Design + wissenschaftliche User Research](img/ee1/folie02.png)
*Vorlesungsfolie (PDF-Seite 2): Zweigleisiger Ansatz: kreatives Game Design + wissenschaftliche User Research*

- **GUR** ist interdisziplinär (Game Design, Psychologie, Technik, Wissenschaft). Ziel: optimale **Game Usability** und **Game UX**.
- Unterschied zu **QA/Testing**: QA sucht Bugs. GUR beobachtet **Spielende**, analysiert ihre Daten und sammelt **empirische Evidenz durch Experimente**. Untersucht wird alles, womit Spielende in Kontakt kommen: Controller, Steuerung, Menüs, Audio, Artwork, Spielsysteme, Branding, Support.
- **Game Experience (GX) / Player Experience (PX)** = Kognitionen, Emotionen und körperliche Aktivität **während und direkt nach** dem Spielen. Sie **entsteht aus der Interaktion** von Spieler und Spiel (Input → Output → innere Verarbeitung) und ist (Bernhaupt 2012):
  1. erfahrungsbezogen (experiential)
  2. emotional/affektiv
  3. hedonisch, ganzheitlich, ästhetisch

### Die Methoden im Überblick

**1. Psychophysiologische Messungen** – Körpersignale messen

| Signal | Gerät | Sagt etwas über |
|---|---|---|
| Herzaktivität | EKG, Pulsoximeter | Erregung (Arousal), Aufmerksamkeit, Stress |
| Hautleitfähigkeit (EDA) | Fingersensoren | Erregung, Stress |
| Gesichts-EMG | Elektroden im Gesicht | **Valenz** (positiv/negativ) von Emotionen |
| EEG | Hirnstrom-Haube | kognitive Prozesse, mentale Ressourcen, Aufmerksamkeit |
| Atmung | Brustgurt | Entspannung, Stress, negative Emotionen |
| Eye Tracking | Kamera | Was wird angeschaut? Wie viel kognitiver Aufwand? |

Kombiniert ergeben EKG + EDA + EMG **Valenz und Arousal** einer Emotion.
- ✅ objektiv, unverfälscht, automatisch, in Echtzeit, ohne bewusste Reflexion
- ❌ verrauscht, teure und aufwendige Geräte, entfremdend, **mehrdeutig**: Ein hoher Puls kann Angst oder Begeisterung bedeuten (Biometrie → psychischer Zustand ist nicht 1:1 übersetzbar)

**2. Usage Metrics (Nutzungsmetriken, Telemetrie)** – das Spiel loggt, was passiert
- Zahlen über das **tatsächliche Verhalten**: Klicks, Tode, Zeit pro Welle, genutzte Waffen
- Vorgehen laut Folie: alle Events mit **Zeitstempel** in eine Rohdatei schreiben, danach **eine Zeile pro Nutzer** zusammenfassen (`user#, variant#, button1_clicks, …`)
- ✅ objektiv, genau, unterstützt die Interpretation anderer Daten (Korrelation mit Events)
- ❌ verrät **nicht das Warum**, muss programmiert werden
- *Impfany:* Zeit bis zum ersten Tod, Anzahl Wellen, Waffenwechsel pro Minute

**3. Beobachtung** – Gestik, Mimik, Körpersprache, Äußerungen
- Video (stört kaum, viele Details) oder **teilnehmende Beobachtung** (Beobachter ist im Raum und stört evtl.)
- ✅ wertvolle Einsichten, hilft Daten zu deuten (z. B. „schlechter Wert, weil das Handy klingelte“)
- ❌ sehr zeitaufwendig (Video muss **kodiert** werden), anfällig für **Bias/Fehlinterpretation**, braucht mehrere Beobachter und **Inter-Rater-Reliabilität**
- Genau das habt ihr in **EE1** gemacht.

**4. Selbstauskunft (Self-Report): Interview & Fragebogen**
- **Interview:** qualitativ, leicht zu organisieren, schwer auszuwerten
- **Fragebogen:** quantitativ, aufwendiger vorzubereiten, leicht auszuwerten
- ✅ individuelle Erfahrung, Motive, Gefühle
- ❌ kognitiv gefiltert und subjektiv, bildet evtl. nicht das echte Erleben ab, Bias durch Vorwissen und Vorlieben, Fragen lenken auf Dinge, an die vorher niemand dachte, **rückblickend** (Gedächtnisfehler)
- Lösung: **standardisierte Fragebögen**

**5. Wizard of Oz** – siehe unten

### Vergleichstabelle (Folie 36, prüfungsrelevant)

![Zusammenfassung: Methoden im Vergleich](img/ee1/folie31.png)
*Vorlesungsfolie (PDF-Seite 31): Zusammenfassung: Methoden im Vergleich*

| | Psychophysiologie | Usage Metrics | Beobachtung | Self-Report |
|---|---|---|---|---|
| Objektivität | hoch | hoch | mittel | niedrig |
| Unmittelbarkeit (Echtzeit) | hoch | hoch | hoch | niedrig |
| Risiko, die Nutzung zu stören | hoch | niedrig | mittel | mittel |
| Kosten | hoch | mittel | mittel | niedrig |
| Auswertungsaufwand | hoch | mittel | mittel | niedrig |

**Fazit des Profs:** objektive und subjektive Werkzeuge kombinieren (z. B. Beobachtung + Metriken + Fragebogen) und Befragungszeit kurz halten: *„Less data, more quality.“*

### Standardisierte Fragebögen
Ein **validiertes Forschungsinstrument**, das Erleben **quantifizierbar und vergleichbar** macht:
- feste Items in festgelegter Reihenfolge (oder fragebogenspezifisch zufällig)
- feste Antwortskala (z. B. 1–5), meist **alle** Items Pflicht, keine Option „keine Angabe“
- Gesamtwert über eine **fragebogenspezifische Formel**
- jede Person beantwortet **genau denselben** Fragebogen → vergleichbar **zwischen Personen und mit anderen Studien**
- **wissenschaftlich validiert** für ein bestimmtes Konstrukt (z. B. Usability), oft mit offizieller Interpretationshilfe

**Warum darf man nichts ändern oder Teile mischen?** Die Validierung gilt nur für **genau diese** Items, Skala und Reihenfolge. Ändert man Wortlaut oder Skala oder kombiniert man Teile verschiedener Fragebögen, misst das Instrument nicht mehr nachweislich, was es messen soll. Die Ergebnisse sind dann **bedeutungslos und nicht mehr vergleichbar**.

### SUS – System Usability Scale (Brooke 1986)
![Die 10 SUS-Items](img/ee1/folie20.png)
*Vorlesungsfolie (PDF-Seite 20): Die 10 SUS-Items*

![SUS auswerten: Rechenweg mit Beispiel](img/ee1/folie21.png)
*Vorlesungsfolie (PDF-Seite 21): SUS auswerten: Rechenweg mit Beispiel*

![SUS interpretieren: 68 als Durchschnitt, Schulnoten-Skala](img/ee1/folie22.png)
*Vorlesungsfolie (PDF-Seite 22): SUS interpretieren: 68 als Durchschnitt, Schulnoten-Skala*

- **10 Items**, abwechselnd **positiv (ungerade)** und **negativ (gerade)** formuliert, **5-stufige Likert-Skala**
- „System“ darf durch „Spiel“, „App“ usw. ersetzt werden (das einzige erlaubte Anpassen!)
- direkt nach der Nutzung ausfüllen, **vor** jedem Gespräch, spontan; im Zweifel 3 ankreuzen

**Berechnung:**
1. ungerade Items (1, 3, 5, 7, 9): **Wert − 1**
2. gerade Items (2, 4, 6, 8, 10): **5 − Wert**
3. Summe (0–40) **× 2,5** → **SUS-Score 0–100**

Beispiel von der Folie: Summe 22 → 22 × 2,5 = **55**.

**Interpretation:**
- **> 68 = überdurchschnittlich/gute Usability** (68 ist der Durchschnitt vieler getesteter Systeme)
- 55 ist also **„low marginal acceptable“** (Bangor et al. 2009, Adjektiv-/Notenskala A–F)
- Achtung, das ist **kein Prozentwert**!
- **Nur der Gesamtscore zählt**, einzelne Items werden nicht interpretiert.
- Ein Wert von einer Person sagt wenig. Man berichtet Verteilung, Minimum und Maximum und wie viele Personen schlechte Usability erleben.
- **SUS sagt nicht, *warum*** → mit Interview- oder Beobachtungsdaten verbinden.

### ISONORM 9241/110-S (Prümper)
Prüft die **7 Gestaltungsanforderungen** der Norm: Aufgabenangemessenheit, Selbstbeschreibungsfähigkeit, Steuerbarkeit, Erwartungskonformität, Fehlertoleranz, Individualisierbarkeit, Lernförderlichkeit. Kurzversion mit 25 Items, **semantisches Differential mit 7 Stufen** (−3 bis +3). Ab einem Mittelwert von **+1** gilt die Anwendung in der Praxis als „gut“.

### UEQ – User Experience Questionnaire
![UEQ: 6 Skalen mit 26 Items](img/ee1/folie25.png)
*Vorlesungsfolie (PDF-Seite 25): UEQ: 6 Skalen mit 26 Items*

![UEQ-Auswertung: Werte zwischen −0,8 und +0,8 sind neutral](img/ee1/folie27.png)
*Vorlesungsfolie (PDF-Seite 27): UEQ-Auswertung: Werte zwischen −0,8 und +0,8 sind neutral*

- **26 Items, 6 Dimensionen:** Attraktivität, Durchschaubarkeit (Perspicuity), Effizienz, Steuerbarkeit/Verlässlichkeit (Dependability), Stimulation, Originalität (Novelty)
- **semantisches Differential**, 7 Stufen (z. B. „langweilig ○○○○○○○ spannend“)
- ⚠️ Die Pole sind **gemischt** (positiv mal links, mal rechts) → bei der Auswertung umpolen!
- Auswertung: Mittelwert pro Dimension auf −3…+3 (Excel-Tool der Autoren)
  - **−0,8 bis +0,8 = neutral**, **> 0,8 positiv**, **< −0,8 negativ**
  - Werte über +2 oder unter −2 sind fast unmöglich (Menschen meiden Extreme, Mittelung über Personen). **+1,5 ist also schon richtig gut**, auch wenn es auf der −3…+3-Achse unscheinbar aussieht.

### NASA-TLX (Task Load Index, 1988)
![NASA-TLX: 6 Subskalen und Skala](img/ee1/folie29.png)
*Vorlesungsfolie (PDF-Seite 29): NASA-TLX: 6 Subskalen und Skala*

Misst die **subjektive Arbeitsbelastung** mit **6 Subskalen**:
1. **Mental Demand** – geistige Anforderung
2. **Physical Demand** – körperliche Anforderung
3. **Temporal Demand** – Zeitdruck
4. **Performance** – eigene Leistung (wie erfolgreich?)
5. **Effort** – Anstrengung
6. **Frustration**

Original mit 21-Punkte-Skala (0–20, man markiert **Linien**, keine Kästchen), 7 Stufen sind ebenfalls valide. **Score = Mittelwert der 6 Subskalen**, immer auf **0–100** umgerechnet: bei 7 Stufen (kodiert 0–6) × 100/(7−1).
*Games:* gut, um zu prüfen, ob ein schweres Spiel noch spielbar ist, oder um den Effekt von Zeitdruck zu messen (Subskala *Temporal Demand*).

### Wizard of Oz
![Wizard of Oz: ein Mensch spielt heimlich das System](img/ee1/folie32.png)
*Vorlesungsfolie (PDF-Seite 32): Wizard of Oz: ein Mensch spielt heimlich das System*

- **Moderierte** Methode: Die Person interagiert mit einem scheinbar autonomen System, das **heimlich (ganz oder teilweise) von einem Menschen gesteuert** wird.
- Sinnvoll bei **neuen Interfaces mit aufwendiger Technik** (Sprachassistent, KI, AR), die man mit statischen Prototypen nicht sinnvoll testen kann. Beispiel: Mobile-AR-Prototyp als vorab geschnittenes Video, das man passend zur Handybewegung abspielt.
- Wizard nur aufdecken, wenn der Person sonst Schaden droht. Wird der Trick erkannt: „verhalte dich, als wäre es echt“.
- **Ethik:** Weil getäuscht wird, ist ein **Debriefing** Pflicht.

## Prüfungsfallen
- SUS > 68 heißt **nicht** „68 %“. Und **keine einzelnen SUS-Items** auswerten.
- Beim UEQ an die **gemischten Pole** denken.
- Bei jeder Methode **ein Pro und ein Contra** parat haben (die Frage kommt garantiert).

## Quizfragen mit Musterantworten

**Name up to 4 methods of evaluation and discuss pros and cons of each.**
Siehe Methoden oben. Kurzform: Psychophysiologie (objektiv/Echtzeit ↔ teuer, mehrdeutig), Usage Metrics (objektiv, echtes Verhalten ↔ kein „Warum“, muss implementiert werden), Beobachtung (reiche Einsichten, Kontext ↔ zeitaufwendig, Bias), Fragebogen (günstig, subjektives Erleben ↔ subjektiv, rückblickend, Antwortverzerrung).

**What is Wizard of Oz evaluation?**
Eine moderierte Methode: Ein Mensch steuert ein System heimlich, das für die Testperson autonom wirkt. Damit testet man teure oder noch nicht gebaute Technik früh (z. B. Sprachsteuerung). Danach ist ein Debriefing nötig, weil getäuscht wurde.

**Describe the concept of a standardized questionnaire (items, scale, comparability, validity).**
Feste Items in fester Reihenfolge, feste Skala, alle Items Pflicht, Score per definierter Formel. Weil alle dasselbe beantworten, sind die Ergebnisse zwischen Personen und Studien vergleichbar. Er ist wissenschaftlich validiert, misst also nachweislich das Zielkonstrukt, und oft gibt es eine offizielle Interpretationshilfe.

**Why is it important not to combine parts of existing questionnaires into a custom-made new one?**
Die Validität gilt nur für den Originalfragebogen als Ganzes. Mischt man Teile oder ändert Wortlaut oder Skala, ist nicht mehr belegt, was gemessen wird. Ergebnisse werden bedeutungslos und mit anderen Studien unvergleichbar.

**Discuss the interpretation of the SUS score.**
Wertebereich 0–100, kein Prozentwert. 68 ist der Durchschnitt: Darüber ist die Usability überdurchschnittlich, darunter unterdurchschnittlich (55 = „low marginal acceptable“). Interpretiert wird nur der Gesamtscore, keine Einzelitems. Man berichtet über mehrere Personen (Verteilung, Min/Max, Anteil mit schlechtem Wert). Der SUS liefert keine Gründe; die kommen aus Interview oder Beobachtung.

**What does the NASA-TLX measure?**
Die subjektiv empfundene Arbeitsbelastung (Workload) bei einer Aufgabe, über 6 Subskalen: mentale, körperliche und zeitliche Anforderung, eigene Leistung, Anstrengung, Frustration. Der Score ist der Mittelwert, auf 0–100 umgerechnet. In Spielen eignet er sich z. B., um Schwierigkeit oder Zeitdruck zu bewerten.

## Videos

- ⭐ [The Gamer's Brain: How Neuroscience and UX Can Impact Design](https://www.youtube.com/watch?v=XIpDLa585ao) – GDC, Celia Hodent (Ex-Epic UX-Chefin) · 🇬🇧 · was Games User Research/UX in der Spieleentwicklung ist
- ⭐ [The System Usability Scale (SUS)](https://www.youtube.com/watch?v=UMv_OW9__qY) – NN/g · 🇬🇧 · was der SUS ist und wann man ihn nutzt
- ⭐ [SUS score: How to Calculate & Interpret the SUS Score – in 5 Easy Steps](https://www.youtube.com/watch?v=uqV3BuIluzQ) – UXtweak · 🇬🇧 · Rechenweg Schritt für Schritt
- ⭐ [Wizard of Oz Method in UX](https://www.youtube.com/watch?v=uKMYf-UdRio) – NN/g · 🇬🇧 · kurz und genau
- [Making Your Games Better with Psychology and Playtesting, the Uncharted Way](https://www.youtube.com/watch?v=TW7T9s1nYiU) – GDC, Richard Lemarchand · 🇬🇧 · wie Naughty Dog Beobachtung und Playtests einsetzt
- [Playtesting: Avoiding Evil Data](https://www.youtube.com/watch?v=6EUeYu0aPn4) – GDC · 🇬🇧 · typische Fehler beim Beobachten und Fragen (sehr hilfreich für EE1/EE7)
- [Games UX Design: What is Playtesting?](https://www.youtube.com/watch?v=yC7N7ob8geI) – Interaction Design Foundation · 🇬🇧 · kurze Einführung
- [Playtesting 'God of War'](https://www.youtube.com/watch?v=Zr4u5Kf_CT4) – GDC · 🇬🇧 · Praxisbeispiel aus einem AAA-Studio, optional

*Zu NASA-TLX, UEQ und ISONORM gibt es keine guten Erklärvideos; die Erklärung oben reicht für die Prüfung.*
