# EE3 – Game User Data Analysis (deskriptive Statistik)

Quelle: `EE3_Auswertung-T1/EE_WS26_03_Game User Data Analysis.pdf`

## Worum geht's?

Ihr habt Fragebogendaten. Jetzt müsst ihr sie **beschreiben** (deskriptive Statistik) und mit euren **Hypothesen** vergleichen. Dafür braucht man: **Skalenniveaus** (was darf ich rechnen?), **Häufigkeiten**, **Lagemaße** (wo ist die Mitte?), **Streumaße** (wie verteilt?) und **Diagramme** (Histogramm, Boxplot, Balken mit Fehlerbalken). Inferenzstatistik (Signifikanztests) wird nur angerissen.

## Erklärung

### Deskriptive Statistik vs. Inferenzstatistik
- **Deskriptiv:** beschreibt die **beobachteten** Daten: Häufigkeiten, Mittelwert, Median, Varianz …
- **Inferenz (schließend):** prüft, ob die Daten zu den **Hypothesen** passen, und schließt von der **Stichprobe auf die Grundgesamtheit**: Signifikanz, Konfidenzintervall, Standardfehler. Hängt davon ab, wie gut die Stichprobe die Population abbildet (Größe!)
- Ihr macht hauptsächlich deskriptiv. Bei n = 10 sagt ihr ehrlich: „deskriptiv stützt das die Hypothese **für diese Gruppe**“.

### Häufigkeiten
- **Absolute Häufigkeit:** gezählte Anzahl (z. B. 160 Plätze in Berlin). Leicht zu lesen, aber **schlecht vergleichbar**
- **Relative Häufigkeit:** absolute Häufigkeit ÷ Gesamtzahl (z. B. 378/533.800 = 0,000708)
- **Skalierte relative Häufigkeit:** auf runde Zahlen hochgerechnet (708 pro 1 Mio.), damit Menschen vergleichen können. Ein **Ranking** erleichtert den Vergleich zusätzlich
- **Klassen bilden** bei nicht-binären Merkmalen (Alter, Score): Intervalle mit Unter- und Obergrenze, **Breite = Obergrenze − Untergrenze**, jeder Wert gehört in **genau eine** Klasse. Ziel: Die Werte sollen sich in den Klassen eher mittig verteilen, nicht an den Rändern.

### Histogramm und Verteilungsformen
![Histogramm und Verteilungsformen](img/ee3/folie06.png)
*Vorlesungsfolie (PDF-Seite 6): Histogramm und Verteilungsformen*

Ein **Histogramm** zeigt die **Häufigkeitsverteilung** eines Merkmals: x-Achse = Klassen/Intervalle, y-Achse = Häufigkeit, die Balken liegen **direkt aneinander** (anders als beim Balkendiagramm für Kategorien).
Formen:
- **Normalverteilung:** symmetrische Glocke
- **multimodal:** mehrere Gipfel (z. B. zwei Spielertypen)
- **schief:** linksschief/rechtssteil oder rechtsschief/linkssteil (lange Ausläufer auf einer Seite)

### Skalenniveaus (Quizfrage!)
![Skalenniveaus: nominal → ordinal → metrisch](img/ee3/folie08.png)
*Vorlesungsfolie (PDF-Seite 8): Skalenniveaus: nominal → ordinal → metrisch*

Das Skalenniveau bestimmt, **welche Rechnungen erlaubt** sind.

| Niveau | Was geht? | Beispiele | Lagemaß |
|---|---|---|---|
| **Nominal** | nur unterscheiden/zählen, **keine Rangfolge** | Familienstand, Augenfarbe, Organspender ja/nein, Lieblingsgenre. Zahlen nur als Codes (1 = Bachelor, 2 = Master) | Modus |
| **Ordinal** (Rangskala) | **ordnen** (größer/kleiner), aber **Abstände unbekannt** | Schulnoten (Anne 2,0 ist besser als Bernd 4,0, aber nicht „doppelt so gut“), „Wie oft spielst du?“ täglich/mehrmals pro Woche/selten/nie, **Altersgruppen** | Median, Modus |
| **Intervall** (metrisch) | gleiche **Abstände** sinnvoll, **kein natürlicher Nullpunkt**, also keine Verhältnisse | Temperatur in °C (20 °C ist nicht doppelt so warm wie 10 °C), viele Ratings | Mittelwert, Median, Modus |
| **Verhältnis/Ratio** (metrisch) | Abstände **und** Verhältnisse, **natürlicher Nullpunkt** | **Alter in Jahren**, Gewicht, Länge, Geschwindigkeit, Geld, Kelvin, Spielzeit, Anzahl Klicks | alle |

Intervall- und Verhältnisskala zusammen heißen **kardinal/metrisch**.
**„Welches Skalenniveau hat das Alter?“** → **Verhältnisskala** (metrisch, mit echtem Nullpunkt: 40 ist doppelt so alt wie 20). **Aber:** Fragt man Altersgruppen ab (18–24, 25–34 …), ist es **ordinal**.

### Likert-Skala
Die meistgenutzte Fragebogenskala (UEQ, SUS, SSQ, MEC-SPQ, PXI): Zustimmung zu einer Aussage von „stimme gar nicht zu“ bis „stimme voll zu“, oder Wahl zwischen zwei Gegensätzen (dunkel–hell).
- 4–10 Stufen. **Ungerade** Zahl → neutrale Mitte. **Gerade** Zahl → **Forced Choice**, man muss sich für eine Seite entscheiden
- positive Items („Tomaten sind lecker“) und negative Items („CoCo ist langweilig“) mischen
- Antwortverhalten: Leute bleiben in der Mitte, meiden Extreme, antworten sozial erwünscht („guter Proband“)
- **Eigentlich ordinal, darf aber als Intervallskala behandelt werden**, wenn die Abstände grafisch gleich sind und die Endpunkte beschriftet sind. Deshalb dürft ihr beim PXI Mittelwerte bilden.

### Lagemaße (Maße der zentralen Tendenz)
![Modus, Median, Mittelwert und das passende Skalenniveau](img/ee3/folie15.png)
*Vorlesungsfolie (PDF-Seite 15): Modus, Median, Mittelwert und das passende Skalenniveau*

Sie geben an, **wo die Mitte** der Daten liegt.

**Arithmetisches Mittel (x̄, μ, M):** Summe aller Werte ÷ Anzahl
x̄ = (x₁ + x₂ + … + xₙ) / n
- braucht **metrische** Daten (Sonderfall: Bei binär kodierten Daten ergibt der Mittelwert einen Anteil, z. B. 0,6 = 60 % weiblich)
- gut bei Normalverteilung, **empfindlich gegen Ausreißer**: Alter 21, 22, 23, 85 → Mittelwert **37,75**. Die Folie nennt 34,6, ihr Beispiel hat offenbar andere Einzelwerte. Das Prinzip ist dasselbe: Der eine 85-Jährige zieht den Mittelwert stark nach oben.

**Median (x̃, Md):** der Wert **in der Mitte** der **sortierten** Daten; 50 % liegen darunter, 50 % darüber
- **n ungerade:** der ((n+1)/2)-te Wert
- **n gerade:** Mittelwert aus dem (n/2)-ten und dem (n/2 + 1)-ten Wert
- geht bei **ordinalen und metrischen** Daten
- **robust gegen Ausreißer:** 21, 22, 23, 85 → Median = (22 + 23)/2 = **22,5**

**Modus:** der **häufigste** Wert (geht schon bei nominalen Daten)

**Wann Median, wann Mittelwert?** (Quizfrage)
- **Mittelwert:** metrische Daten, ungefähr symmetrisch/normalverteilt, keine starken Ausreißer
- **Median:** ordinale Daten, **schiefe Verteilung**, **Ausreißer**, kleine Stichproben
- Faustregel: Liegen Mittelwert und Median weit auseinander, ist die Verteilung schief. Dann ist der Median ehrlicher.
- *Impfany T1:* *Ease of Control* M = 1,30, Median = 2,17. Der Median liegt deutlich höher, weil zwei Personen sehr negativ bewertet haben und den Mittelwert nach unten ziehen (linksschief).

### Streumaße (Dispersion)
![Standardabweichung, Spannweite, Quartilsabstand](img/ee3/folie17.png)
*Vorlesungsfolie (PDF-Seite 17): Standardabweichung, Spannweite, Quartilsabstand*

![Quartile und Interquartilsabstand](img/ee3/folie18.png)
*Vorlesungsfolie (PDF-Seite 18): Quartile und Interquartilsabstand*

![Varianz und Standardabweichung](img/ee3/folie19.png)
*Vorlesungsfolie (PDF-Seite 19): Varianz und Standardabweichung*

Sie geben an, **wie weit die Daten auseinanderliegen**: nah am Mittelwert, weit gestreut, mit Ausreißern?

- **Spannweite (Range):** Maximum − Minimum. Einfach, aber von Ausreißern bestimmt
- **Quartile:** teilen die sortierten Daten in **4 gleich große Teile**
  - Q1 (25 %-Quantil, unteres Quartil), **Q2 = Median** (50 %), Q3 (75 %-Quantil, oberes Quartil)
- **Interquartilsabstand (IQR) = Q3 − Q1** → Streuung der **mittleren 50 %** der Daten, **robust gegen Ausreißer**
- **Varianz (s², σ²):** mittlere **quadrierte** Abweichung vom Mittelwert
  s² = Σ(xᵢ − x̄)² / (n − 1)
  Das Quadrieren **betont Ausreißer**, eine hohe Varianz deutet auf Ausreißer hin. Die Einheit ist quadriert (schwer zu deuten). **n − 1** gilt für Stichproben.
- **Standardabweichung (s, SD, σ):** **Wurzel aus der Varianz**, also die „durchschnittliche“ Abweichung vom Mittelwert, in der **Originaleinheit**
  *Impfany:* *Ease of Control* SD = 2,02 auf einer Skala von −3 bis +3 → die Meinungen gehen stark auseinander.

### Normalverteilung
![Normalverteilung mit kleiner und großer Streuung](img/ee3/folie20.png)
*Vorlesungsfolie (PDF-Seite 20): Normalverteilung mit kleiner und großer Streuung*

Symmetrische **Glockenkurve**, nähert sich der x-Achse asymptotisch. **Modus = Median = Mittelwert** fallen in einen Punkt (den Hochpunkt). Die **Standardabweichung** ist der Abstand vom Mittelwert zu den **Wendepunkten** der Kurve: kleine SD = schmale, hohe Glocke, große SD = breite, flache Glocke.

### Boxplot (Box-Whisker-Plot)
![Aufbau eines Boxplots](img/ee3/folie21.png)
*Vorlesungsfolie (PDF-Seite 21): Aufbau eines Boxplots*

Die kompakte Darstellung von Lage **und** Streuung, die ihr für den PXI verwenden sollt:

```
  Ausreißer    Whisker        Box (mittlere 50 %)        Whisker
     o      |──────────[  Q1   |  Median(Q2)  |   Q3  ]──────────|
            min*        25 %          50 %         75 %         max*
                        └──────────── IQR ─────────────┘
  * Whisker reichen bis zum letzten Datenpunkt innerhalb von 1,5 × IQR
    von der Box; alles darüber hinaus wird als Ausreißer (Punkt) gezeigt.
```
- **Box** = Q1 bis Q3 = mittlere 50 %, **Strich** = Median, oft zusätzlich ein **×** für den Mittelwert
- **Whisker** = bis maximal **1,5 × IQR** (ohne Ausreißer)
- **Ausreißer** = alles jenseits der Whisker
- So liest du ihn: Wo liegt der Median (über/unter 0 bei PXI)? Wie breit ist die Box (Einigkeit)? Ist der Median mittig (symmetrisch) oder verschoben (schief)? Gibt es Ausreißer?

**Histogramm vs. Boxplot:** Das Histogramm zeigt die **ganze Form** der Verteilung (z. B. zwei Gipfel). Der Boxplot fasst sie in **5 Kennwerten** zusammen und eignet sich besser, um **mehrere Gruppen/Konstrukte nebeneinander zu vergleichen** (Build A vs. B). Zwei Gipfel sieht man im Boxplot **nicht**.

### Balken mit Fehlerbalken
![Balkendiagramm mit Fehlerbalken](img/ee3/folie22.png)
*Vorlesungsfolie (PDF-Seite 22): Balkendiagramm mit Fehlerbalken*

Die Balken zeigen **Mittelwerte**, die Fehlerbalken wahlweise **Standardabweichung**, **Standardfehler** oder **95 %-Konfidenzintervall**. Immer dazuschreiben, **was** der Fehlerbalken zeigt!

### Werkzeuge & Aufgaben
Excel, SPSS, R oder **Jamovi** (kostenlos, Alternative zu SPSS). EE3/EE7: Scores nach Fragebogenvorschrift berechnen (SUS, PXI), deskriptive Statistik, **Boxplots**, Ergebnisse mit den Erwartungen/Hypothesen vergleichen, Konsequenzen für die Entwicklung ziehen. In EE7 kommt „wenn möglich Inferenzstatistik“ dazu (z. B. t-Test oder Mann-Whitney-U für A vs. B, Letzterer bei kleinen, nicht normalverteilten Gruppen).

## Prüfungsfallen
- Alter in **Jahren** = **Verhältnisskala**, Alters**gruppe** = **ordinal**.
- Median bei **gerader** Anzahl = Mittelwert der beiden mittleren Werte, und **vorher sortieren**!
- IQR = **Q3 − Q1** (nicht Max − Min, das ist die Spannweite).
- Der Boxplot-Strich ist der **Median**, nicht der Mittelwert.

## Quizfragen mit Musterantworten

**What is a histogram?** Ein Diagramm der Häufigkeitsverteilung eines (meist metrischen) Merkmals: Die Werte werden in Klassen/Intervalle eingeteilt, und die aneinanderliegenden Balken zeigen, wie viele Werte in jede Klasse fallen. Man erkennt die Form der Verteilung (normal, schief, multimodal).

**Name and explain the scale levels and give an example for each.** Nominal (nur Kategorien, keine Ordnung: Augenfarbe), ordinal (Rangfolge ohne bekannte Abstände: Schulnoten), Intervall (gleiche Abstände, kein natürlicher Nullpunkt: °C), Verhältnis (gleiche Abstände und natürlicher Nullpunkt: Alter in Jahren, Gewicht). Intervall und Verhältnis zusammen = metrisch.

**What scale level is the age of a person?** In Jahren gemessen: Verhältnisskala (metrisch, natürlicher Nullpunkt). Als Altersgruppen abgefragt: ordinal.

**What are the measures of central tendency?** Mittelwert, Median und Modus (plus Quantile). Sie beschreiben, wo die Mitte bzw. das Zentrum der Daten liegt.

**How are median and mean defined/calculated?** Mittelwert = Summe aller Werte geteilt durch n. Median = der mittlere Wert der sortierten Daten: bei ungeradem n der ((n+1)/2)-te Wert, bei geradem n der Mittelwert der beiden mittleren Werte.

**When do we use median and when mean?** Mittelwert bei metrischen, ungefähr symmetrischen Daten ohne Ausreißer. Median bei ordinalen Daten, schiefen Verteilungen oder Ausreißern, weil er robust ist (Beispiel 21, 22, 23, 85 Jahre: Median 22,5, Mittelwert 37,75).

**What are the measures of dispersion?** Spannweite, Interquartilsabstand, Varianz, Standardabweichung (auch mittlere absolute Abweichung). Sie beschreiben, wie stark die Werte um die Mitte streuen.

**What is a quartile and how is the IQR defined?** Quartile teilen die sortierten Daten in vier gleich große Teile: Q1 = 25 %, Q2 = Median = 50 %, Q3 = 75 %. IQR = Q3 − Q1, die Spannweite der mittleren 50 %, robust gegen Ausreißer. Im Boxplot entspricht er der Höhe bzw. Länge der Box.

## Videos (alle deutsch)

Tipp: **numiqo** (früher DATAtab) ist die Seite, aus der der Prof mehrere Folien-Grafiken übernommen hat. Die Videos passen deshalb besonders gut zur Darstellung in der Vorlesung.

- ⭐ [Skalenniveau – Nominal-, Ordinal-, Intervall- und Verhältnisskala](https://www.youtube.com/watch?v=XxFD2axAv-k) – numiqo · 🇩🇪
- [Skalenniveaus – Nominal, Ordinal, Metrisch – einfach erklärt](https://www.youtube.com/watch?v=_0QvZfOgaHI) – Statistikquelle · 🇩🇪 · Alternative
- ⭐ [Mittelwert, Median und Modus einfach erklärt mit Beispiel! inkl. Vor- und Nachteile](https://www.youtube.com/watch?v=XiyFoqUYv40) – AnkerWissen · 🇩🇪 · beantwortet direkt „wann Median, wann Mittelwert?“
- ⭐ [Streuungsmaße: Standardabweichung, Varianz und Spannweite](https://www.youtube.com/watch?v=Q-8yQd8QLHU) – numiqo · 🇩🇪
- ⭐ [Boxplot (Einfach erklärt und online erstellen)](https://www.youtube.com/watch?v=1I_ma7nvKQw) – numiqo · 🇩🇪 · inkl. 1,5 × IQR-Whisker und Ausreißer
- [Streuungsparameter: Spannweite, Interquartilsabstand, Box-Whiskers-Plot](https://www.youtube.com/watch?v=V37C26r3C2E) – heyprof · 🇩🇪 · Quartile und IQR ausgerechnet
- [Boxplot zeichnen und interpretieren](https://www.youtube.com/watch?v=hc6VRsNpkOw) – Frau Professor K. · 🇩🇪 · Schritt für Schritt von Hand
- ⭐ [Histogramm zeichnen – einfach erklärt](https://www.youtube.com/watch?v=6jto_CLbtYk) – Statistikquelle · 🇩🇪 · inkl. Verteilungsformen
- [Wann ist eine Verteilung links- oder rechtssteil?](https://www.youtube.com/watch?v=yAFRIrX3gAA) – Statistik mit Lennart · 🇩🇪 · Schiefe über Median vs. Mittelwert
- [Grundbegriffe der beschreibenden Statistik (Lagemaße, Streumaße, Skalenarten)](https://www.youtube.com/watch?v=82w8IKTzc58) – Tom Fischer · 🇩🇪 · alles in einem Video, gut zur Wiederholung am Ende
