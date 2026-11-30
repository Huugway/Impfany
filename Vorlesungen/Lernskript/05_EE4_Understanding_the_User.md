# EE4 – Understanding the User

Quelle: `EE4_Interface-Analyse/EE_WS26_04_Understanding the User.pdf`

## Worum geht's?

Wie nimmt ein Mensch ein Interface wahr, versteht es und handelt? Fünf Werkzeuge:
1. **Normans Interaktionsmodell** mit **Gulf of Execution / Evaluation**: Wo hakt es zwischen Absicht und Ergebnis?
2. **Zühlkes Informationsverarbeitung:** Reiz → Wahrnehmung → Denken → Handeln
3. **Shneidermans 8 goldene Regeln:** eine Checkliste für gute Interfaces
4. **Sinne & Gestaltgesetze:** was Medien nicht vermitteln können, und wie wir visuell gruppieren
5. **Mentale Modelle:** was Designer meinen vs. was Spielende glauben

Die Aufgabe EE4 verlangt, all das **an Impfany anzuwenden** und das Interface zu verbessern.

## Erklärung

### 1. Normans Interaktionsmodell (Seven Stages of Action)
![Normans Interaktionsmodell](img/ee4/folie04.png)
*Vorlesungsfolie (PDF-Seite 4): Normans Interaktionsmodell*

Grundprinzip: **Vor jeder Handlung steht ein Ziel.** Dann folgen zwei Hälften:

**Ausführung (Execution)** – vom Ziel zur Handlung
1. **Plan** – Handlungsabsicht bilden („Ich will dem Imp ausweichen“)
2. **Specify** – Aktionsfolge festlegen („Shift + Richtung = Dash“)
3. **Perform** – ausführen (Tasten drücken)

**Bewertung (Evaluation)** – vom Systemzustand zurück zum Ziel
4. **Perceive** – Reaktion wahrnehmen (Figur bewegt sich, Sound)
5. **Interpret** – deuten („Ich habe gedasht“)
6. **Compare** – mit dem Ziel vergleichen („Bin ich dem Treffer entkommen?“)

### Die zwei Gulfs (Klüfte)
![Gulf of Execution und Gulf of Evaluation](img/ee4/folie05.png)
*Vorlesungsfolie (PDF-Seite 5): Gulf of Execution und Gulf of Evaluation*

- **Gulf of Execution:** *„Was kann ich tun, und wie?“* Der Aufwand, herauszufinden, was das System erlaubt und wie man es auslöst.
- **Gulf of Evaluation:** *„Was ist passiert? Habe ich mein Ziel erreicht?“* Der Aufwand, den Systemzustand wahrzunehmen, zu deuten und zu beurteilen.
- Je breiter eine Kluft, desto mehr muss man raten, denken oder ausprobieren. **Die Kluft zu überbrücken ist Aufgabe des Designers, nicht des Nutzers.**

**Strategien zum Überbrücken** (Quizfrage!)

| Gulf of Execution | Gulf of Evaluation |
|---|---|
| **Signifiers** – zeigen, was möglich ist: Prompt „Space: Dash“, leuchtendes Pickup | **Feedback** – Ergebnis jeder Aktion: Hit-Flash, Schadenszahlen, Sound |
| **Constraints** – verhindern falsche Aktionen: Fähigkeit während Cooldown ausgegraut | **Zustandsfeedback** – Leben, Munition, Cooldowns dort sichtbar, wo der Spieler hinschaut |
| **Mappings** – Steuerung passt zur Wirkung: Mausrichtung = Schussrichtung | **Konzeptuelles Modell** – Spieler kann erklären, *warum* etwas passiert ist („Ich starb, weil die Flächenattacke durch Deckung geht“) |
| **Konzeptuelles Modell** – Spieler weiß, wie Dash, Munition und Upgrades funktionieren | |

**Woran man die Gulfs im Playtest erkennt:**
- *Execution:* Zögern vor Aktionen, falsche oder zufällige Tasten, „Wie mache ich …?“, Features, die niemand nutzt
- *Evaluation:* „Habe ich getroffen?“, „Warum verliere ich Leben?“, Aktionen werden wiederholt, weil das Ergebnis unklar war, falsche Erklärungen, Upgrades/Pickups werden nicht bemerkt
- *Impfany:* Wird das **Wellenende** bemerkt? Wenn nicht, ist das ein **Gulf of Evaluation**. Weiß man, was man zwischen den Wellen tun kann? Wenn nicht, ist das ein **Gulf of Execution**.

### 2. Informationsverarbeitung nach Zühlke
![Informationsverarbeitung nach Zühlke: Reiz → Wahrnehmung → Kognition → Handlung](img/ee4/folie08.png)
*Vorlesungsfolie (PDF-Seite 8): Informationsverarbeitung nach Zühlke: Reiz → Wahrnehmung → Kognition → Handlung*

Die Verarbeitung **beginnt und endet mit einem Reiz (Stimulus)**:

```
Reiz → Sensorik → Perzeption → Kognition → Aktion → Motorik → (neuer Reiz für das System / die Welt)
```
- **Sensorik:** Sinnesorgane nehmen Licht, Schall, Druck, Temperatur, Geruch, Geschmack auf
- **Perzeption (Wahrnehmung):** Erkennen von **Symbolen und Mustern** („das rote Ding ist ein Gegner“). Hier wirken die **Gestaltgesetze**
- **Kognition:** eigentliches **Denken**, Problemlösen, Entscheiden. Hier wirken **mentale Modelle** und das Kurzzeitgedächtnis
- **Aktion:** Umsetzung der Entscheidung
- **Motorik:** Hände, Füße, Augen führen aus

Der Prof ordnet in der Zusammenfassung **Shneidermans Regeln** dieser Kette zu (didaktische Zuordnung):
- **Gulf of Evaluation**/Wahrnehmungsseite: informatives Feedback, Konsistenz (inkl. mentaler Modelle und motorischer Gewohnheiten), Kurzzeitgedächtnis entlasten, Abgeschlossenheit
- **Gulf of Execution**/Handlungsseite: unterschiedliche Erfahrung (Shortcuts), Rückgängig machen, einfache Fehlerbehandlung (verhindert Ausrutscher), Nutzerkontrolle

### 3. Shneidermans 8 goldene Regeln (auswendig lernen!)
![Shneidermans 8 Regeln entlang der Verarbeitungskette](img/ee4/folie35.png)
*Vorlesungsfolie (PDF-Seite 35): Shneidermans 8 Regeln entlang der Verarbeitungskette*

| # | Regel | Bedeutung | Impfany-Check |
|---|---|---|---|
| 1 | **Konsistenz** | gleiche Dinge sehen gleich aus und verhalten sich gleich (Styleguides) | gleiche Farbe/Icon für dieselbe Art Pickup? gleiche Taste in allen Menüs? |
| 2 | **Unterschiedliche Erfahrung berücksichtigen** (Universal Usability) | Shortcuts für Profis, Menüs/Hilfen für Neulinge | Tutorial für Erstspielende, Hotkeys für Erfahrene |
| 3 | **Informatives Feedback** | auf jede Eingabe eine passende Systemreaktion | Treffer-Flash, Sound bei Schuss, Schaden sichtbar |
| 4 | **Abgeschlossenheit** (Dialoge mit Ende) | Aktionsfolgen haben Anfang, Mitte, Ende plus Rückmeldung bei Abschluss | **„Welle geschafft!“** am Ende jeder Welle |
| 5 | **Einfache Fehlerbehandlung** | Fehler vermeiden, sonst einfach beheben | Bestätigung vor „Spiel beenden“, kein versehentliches Upgrade |
| 6 | **Rückgängig machen** (Undo/Redo) | Aktionen umkehrbar → mehr Mut zum Ausprobieren | im Menü zurück, Einstellungen zurücksetzen (im Kampf bewusst nicht) |
| 7 | **Nutzerkontrolle** | Nutzer fühlen sich als Auslöser, nicht als Reagierender | Pause jederzeit, keine unerwarteten Kamerafahrten |
| 8 | **Kurzzeitgedächtnis entlasten** | wenig gleichzeitig merken müssen, wenige Fenster/Wechsel | relevante Infos im HUD statt im Kopf (Munition, Welle, Leben) |

Merkhilfe (Anfangsbuchstaben der Kurzformen): **K**onsistenz · **U**nterschiedliche Nutzer · **F**eedback · **A**bschluss · **F**ehler vermeiden · **U**ndo · **K**ontrolle · **G**edächtnis entlasten. Oder du bildest dir einen eigenen Satz.

### 4a. Reale vs. virtuelle Sinne (Quizfrage!)
![Menschliche Sinne: Fern-, Nah- und Eigenwahrnehmung](img/ee4/folie11.png)
*Vorlesungsfolie (PDF-Seite 11): Menschliche Sinne: Fern-, Nah- und Eigenwahrnehmung*

![Mensch vs. Medium: welche Sinne ein Spiel bedienen kann](img/ee4/folie12.png)
*Vorlesungsfolie (PDF-Seite 12): Mensch vs. Medium: welche Sinne ein Spiel bedienen kann*

![Visual Delegates: Ersatzreize für fehlende Sinne](img/ee4/folie13.png)
*Vorlesungsfolie (PDF-Seite 13): Visual Delegates: Ersatzreize für fehlende Sinne*

Der Mensch hat viele Sinne:
- **Fernsinne** (Exterozeption): Hören, Sehen, Riechen
- **Nahsinne:** passiver Tastsinn (berührt werden), aktiver Tastsinn (Haptik), Geschmack, Schmerz
- **Interozeption/Propriozeption:** Körperbewegung (Kinästhetik), Gleichgewicht (vestibulär), Körpergefühl (somatosensorisch)

**Medien bedienen nur einen Bruchteil davon:** Hören (Lautsprecher), Sehen (Display, HMD), etwas passiver/aktiver Tastsinn (Vibration, Knöpfe). **Geruch, Geschmack, Schmerz, Körperbewegung, Gleichgewicht, Körpergefühl fehlen** (Diskrepanz).
**Umgang damit:** **Visual Delegates** (Misztal & Schild, CHI 2022). Fehlende Sinneseindrücke werden **visuell (und auditiv) stellvertretend** dargestellt: roter Bildschirmrand statt Schmerz, **Screenshake** statt Erschütterung, Unschärfe/Schwanken statt Schwindel, Herzschlag-Sound bei wenig Leben, Controller-Rumble.

### 4b. Gestaltgesetze
![Gesetz der Nähe](img/ee4/folie16.png)
*Vorlesungsfolie (PDF-Seite 16): Gesetz der Nähe*

![Gesetz der Ähnlichkeit](img/ee4/folie17.png)
*Vorlesungsfolie (PDF-Seite 17): Gesetz der Ähnlichkeit*

![Gesetz der Geschlossenheit](img/ee4/folie18.png)
*Vorlesungsfolie (PDF-Seite 18): Gesetz der Geschlossenheit*

![Gesetz der guten Gestalt](img/ee4/folie19.png)
*Vorlesungsfolie (PDF-Seite 19): Gesetz der guten Gestalt*

![Gesetz der guten Fortsetzung](img/ee4/folie20.png)
*Vorlesungsfolie (PDF-Seite 20): Gesetz der guten Fortsetzung*

![Gesetz der verbundenen Elemente](img/ee4/folie21.png)
*Vorlesungsfolie (PDF-Seite 21): Gesetz der verbundenen Elemente*

![Figur-Grund-Trennung](img/ee4/folie22.png)
*Vorlesungsfolie (PDF-Seite 22): Figur-Grund-Trennung*

Sie beschreiben, wie unsere Wahrnehmung Einzelteile **automatisch zu einem Ganzen (der „Gestalt“) gruppiert**. Gestalter nutzen sie, damit Informationen schneller gefunden und erkannt werden. Erfahrung und Gewohnheit sorgen dafür, dass wir „mehr sehen, als da ist“, und über Farbe und Form entsteht **Meta-Information**.

| Gesetz | Aussage | Beispiel im Spiel-HUD |
|---|---|---|
| **Nähe** | was nah beieinander liegt, gehört zusammen | Lebensbalken direkt neben Herz-Icon, Munition neben Waffenbild |
| **Ähnlichkeit** | was gleich aussieht (Farbe, Form, Größe), gehört zusammen, auch wenn es weit auseinander liegt | alle Heil-Pickups grün, alle Gegner-Projektile rot |
| **Geschlossenheit** | geschlossene Formen werden als Einheit gesehen, Inhalte darin als Gruppe. Lücken ergänzt das Gehirn | Rahmen um Inventar oder Upgrade-Auswahl, kreisförmige Cooldown-Anzeige |
| **Gute Gestalt / Prägnanz** | wir deuten Formen als möglichst einfache Grundformen | klare, simple Icons statt detailreicher Bilder |
| **Gute Fortsetzung** | was auf einer durchgehenden Linie/Kurve liegt, gehört zusammen | Fortschrittsbalken, Skilltree-Linien, Pfeil/Leitlinie zum Ziel |
| **Verbundenheit** | verbundene Elemente gehören zusammen, **stärker als Nähe und Ähnlichkeit** | Linie zwischen Gegner und seiner Lebensleiste, verbundene Skill-Knoten |
| **Figur-Grund** | das Wichtige wird als Vordergrund (Figur), der Rest als Hintergrund gesehen. Hell-Dunkel-Kontrast verstärkt das | HUD-Text mit dunkler Unterlegung vor der bunten Arena, Gegner mit Outline |

### 4c. Styleguides
Interfaces sollen sich an etablierte Vorgaben halten (→ Regel 1, Konsistenz). Beispiele von der Folie: Android/Material, Apple Human Interface Guidelines, Microsoft, Google, SAP, IBM. Für Spiele: **Referenz-HUDs** vergleichbarer Spiele analysieren (z. B. Enter the Gungeon, Vampire Survivors, Hades), plus die Xbox Accessibility Guidelines.

### 5. Mentale Modelle
![Der Schaukel-Cartoon: jeder hat ein anderes Modell](img/ee4/folie27.png)
*Vorlesungsfolie (PDF-Seite 27): Der Schaukel-Cartoon: jeder hat ein anderes Modell*

**Mentales Modell:** das **innere Modell eines Nutzers, wie etwas funktioniert**. Es muss **nützlich sein, nicht korrekt** (Norman 2013).

![Design Model, System Image, User's Model](img/ee4/folie28.png)
*Vorlesungsfolie (PDF-Seite 28): Design Model, System Image, User's Model*

**Die drei (bzw. vier) Modelle:**
```
Designer                    System                      Nutzer
Design-Modell   ──baut──►   System Image   ──wahrnehmen & deuten──►   User's Model
(konzeptuelles Modell)      (alles Wahrnehmbare)                      (mentales Modell)
           ✗ keine direkte Kommunikation zwischen Designer und Nutzer ✗
```
- Der Designer **kann nicht direkt erklären**, alles läuft über das **System Image**: UI, Verhalten, Feedback, Beschriftungen, Tutorials, Handbuch, sogar Reviews.
- Butz & Krüger unterscheiden: **konzeptuelles Modell** (Designer) – **präsentiertes Modell** (was der Nutzer sieht) – **mentales Modell** (Nutzer) – plus **implementiertes Modell** (was technisch wirklich passiert). Implementiertes ≠ präsentiertes Modell, und das ist **gewollt**.

![Butz & Krüger: implementiertes ≠ präsentiertes Modell, mit Spielbeispielen](img/ee4/folie29.png)
*Vorlesungsfolie (PDF-Seite 29): Butz & Krüger: implementiertes ≠ präsentiertes Modell, mit Spielbeispielen*

**Spielbeispiele:**
- **Hitbox vs. Sprite:** Spielende denken „berührt = getroffen“. Weicht die Hitbox vom Sprite ab, fühlt es sich unfair an. Das implementierte Modell **„leckt durch“**.
- **Coyote Time:** Ein Sprung klappt noch ein paar Frames nach Verlassen der Kante. Die Implementierung **beugt sich dem mentalen Modell** „Ich bin an der Kante gesprungen“.
- **Input Buffering:** Ein etwas zu früh gedrückter Knopf zählt trotzdem.

**Ziele:**
- **Transparenz:** Das präsentierte Modell lässt Nutzer ein mentales Modell bilden, das zum konzeptuellen Modell passt. Das implementierte Modell bleibt verborgen.
- **Flexibilität:** mehrere Wege zum Ziel (Menü, Shortcut, Drag & Drop) für unterschiedliche mentale Modelle

**Eigenschaften mentaler Modelle (Norman 1983):** unvollständig, instabil (Details werden vergessen), ohne feste Grenzen (ähnliche Geräte/Spiele werden verwechselt), „unwissenschaftlich“ (abergläubische Gewohnheiten, z. B. mehrmals „C“ drücken), sparsam (lieber eine Extra-Aktion als nachdenken).
**Folgen fürs Design:** Spielende lernen nicht das implementierte Modell, das System Image muss das gewünschte Modell transportieren, konsistentes Feedback lässt sie es korrigieren. **Herausfinden, welches Modell sie wirklich haben:** nach dem Spielen „Erklär mal, wie X funktioniert“, Think-Aloud, Zeichenaufgaben.

![Vier Modelle am Beispiel Heizkörperthermostat](img/ee4/folie32.png)
*Vorlesungsfolie (PDF-Seite 32): Vier Modelle am Beispiel Heizkörperthermostat*

**Beispiel Heizkörperthermostat (Folie 32):**
- *Konzeptuell:* Zahl 3 = Zieltemperatur ca. 20 °C, der Kopf regelt automatisch.
- *Präsentiert:* Knopf mit ✱ 1–5, keine °C-Angabe, keine „heizt gerade“-Anzeige.
- *Mental:* „Wie ein Gaspedal: 5 = heizt schneller“.
- *Implementiert:* Ein Dehnstoffelement drosselt den Durchfluss, und weit unter Ziel ist das Ventil bei 3 genauso offen wie bei 5.
- *Folge:* Wer auf 5 dreht, wird nicht schneller warm, überheizt aber auf ca. 28 °C. Es gibt einen **Gulf of Evaluation** (keine °C, kein Zustand). Lösung: °C-Skala, Heizanzeige.

## Prüfungsfallen
- Execution = **„Was kann ich tun?“**, Evaluation = **„Was ist passiert?“** Nicht verwechseln!
- Bei „Gestaltgesetz erklären“ **immer ein Beispiel aus einem Spiel-Interface** nennen.
- Mentales Modell muss **nützlich, nicht korrekt** sein.
- Alle **8** Regeln nennen können, nicht nur 5.

## Quizfragen mit Musterantworten

**Describe the interaction framework according to Don Norman.** Jede Handlung beginnt mit einem Ziel. In der Ausführung bildet man eine Absicht (plan), legt die Aktionsfolge fest (specify) und führt sie aus (perform). Das System reagiert, und in der Bewertung nimmt man die Reaktion wahr (perceive), deutet sie (interpret) und vergleicht sie mit dem Ziel (compare). Zwischen Mensch und System liegen der Gulf of Execution (was kann ich tun, wie?) und der Gulf of Evaluation (was ist passiert, habe ich mein Ziel erreicht?).

**What are strategies to bridge the gulf of execution/evaluation?** Execution: Signifiers (zeigen, was geht), Constraints (verhindern Falsches), Mappings (Steuerung passt zur Wirkung), ein klares konzeptuelles Modell. Evaluation: Feedback auf jede Aktion, sichtbarer Systemzustand, konzeptuelles Modell, mit dem der Spieler Ereignisse erklären kann.

**Describe information processing according to Zühlke.** Sie beginnt und endet mit einem Reiz: Sensorik (Sinnesorgane nehmen auf) → Perzeption (Muster und Symbole erkennen) → Kognition (denken, entscheiden) → Aktion (Umsetzung) → Motorik (Hände/Augen führen aus), was wieder einen Reiz im System auslöst.

**What are the 8 golden rules by Ben Shneiderman?** Konsistenz; unterschiedliche Erfahrungsstufen berücksichtigen (Shortcuts); informatives Feedback; abgeschlossene Dialoge mit Rückmeldung; einfache Fehlerbehandlung/Fehlervermeidung; Rückgängig machen; Nutzerkontrolle; Kurzzeitgedächtnis entlasten.

**What is the difference between real and virtual senses and how can you cope with the gap?** Real besitzen wir viele Sinne (Sehen, Hören, Riechen, Tasten, Schmecken, Schmerz, Bewegung, Gleichgewicht, Körpergefühl). Medien sprechen nur Sehen, Hören und etwas Tasten (Vibration) an. Die fehlenden Sinne ersetzt man durch Visual Delegates: visuelle/auditive Stellvertreter wie roten Bildschirmrand für Schmerz, Screenshake für Erschütterung, Unschärfe für Schwindel, Herzschlag für niedrige Gesundheit.

**Explain a Gestalt law with an example from a game interface.** Gesetz der Nähe: Elemente, die nah beieinander liegen, werden als zusammengehörig wahrgenommen. Steht in Impfany die Wellenanzeige direkt neben der Meldung „Welle geschafft“, verbindet man beides automatisch. Steht die Meldung irgendwo anders, wird sie leichter übersehen oder falsch zugeordnet.

**How does the concept of mental models help to understand the user better?** Spielende handeln nach ihrem inneren Modell, nicht nach der Implementierung. Kennt man ihr mentales Modell (über Think-Aloud oder „Erklär mal …“), sieht man, wo es vom Designmodell abweicht, und kann das System Image (UI, Feedback, Tutorial) so gestalten, dass ein passendes Modell entsteht. Oder man passt die Implementierung dem Modell an (Coyote Time, großzügige Hitboxen).

## Videos

- ⭐ [Don Norman: The Design of Everyday Things](https://www.youtube.com/watch?v=_Kc57XAE_V4) – NN/g · 🇬🇧 · Norman selbst über seine Grundideen
- ⭐ [What is Gulf of execution vs Gulf of Evaluation? (HCI, with examples)](https://www.youtube.com/watch?v=BGUip2wsX_o) – Smart Learning · 🇬🇧 · kurz, mit Beispielen
- [Signifiers or Affordances? – Intro to the Design of Everyday Things](https://www.youtube.com/watch?v=qbS-V2bWQjg) – Udacity · 🇬🇧 · Signifier als Brücke über den Gulf of Execution
- ⭐ [Shneiderman's Eight Golden Rules of Interface Design](https://www.youtube.com/watch?v=Gr8_CSvO0Mo) – wafaa shalash · 🇬🇧 · alle 8 Regeln mit Beispielen
- [Shneiderman's Eight Golden Rules of Interface Design](https://www.youtube.com/watch?v=r3MLBKv0CU8) – Kiran Somwanshi · 🇬🇧 · Alternative
- ⭐ [Gestalt Principles in Design: 7 Simple Rules for Better UI](https://www.youtube.com/watch?v=n-L7mCih5Yg) – Eleken · 🇬🇧 · Gestaltgesetze im UI-Kontext
- [Gestalt Principles. How psychology influences your design strategy.](https://www.youtube.com/watch?v=G-xD1bDoNl4) – Art with Kunstler · 🇬🇧 · breitere Erklärung
- ⭐ [What is a Mental Model?](https://www.youtube.com/watch?v=nAgXISssAws) – NN/g · 🇬🇧 · kurz und präzise
- [Mental Models, Conventions, and Expectations in UX Design](https://www.youtube.com/watch?v=XUPOeMize0M) – UX Tigers (Jakob Nielsen) · 🇬🇧 · mentale Modelle und Konventionen
- ⭐ [How Diegesis Works in Game Design](https://www.youtube.com/watch?v=kcBsRptBJ-g) – Game Wisdom · 🇬🇧 · diegetisches vs. nicht-diegetisches HUD (wichtig auch für EE6, Linse 4)
- [Games Analysis from a UI UX Perspective](https://www.youtube.com/watch?v=QyTo-t75hpc) – Mar Ortiz · 🇬🇧 · wie man ein Spiel-Interface analysiert (Vorlage für eure Analyse)
- [The UI design of Dead Space 2023: A game user interface analysis](https://www.youtube.com/watch?v=1wN3aNQ4Gdk) – goukigod · 🇬🇧 · das Dead-Space-Beispiel von der EE6-Folie (Leben auf dem Rückgrat)
