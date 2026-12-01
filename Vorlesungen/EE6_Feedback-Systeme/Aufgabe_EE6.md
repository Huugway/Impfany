# EE6 – Feedback Systems

**Quelle:** `EE_WS26_06_FeedbackSystems.pdf`, Folie 37 · Screenshot: [Aufgabe_EE6.png](Aufgabe_EE6.png)
**Status:** 🟢 Alle Punkte bearbeitet.

## Aufgaben (Folientext)

1. After/besides concluding evaluation gulf audit (EE4) and information balancing (EE5), optimize your reward system:
   - [x] Classify each planned feedback element with the four lenses (**timescale, function, modality, diegesis**) → [Tabelle](#feedback-elemente-im-spiel-kandidaten-für-die-vier-linsen-tabelle)
   - [x] Discuss where your feedback loop is positive/negative × rewarding/punishing and how this affects flow → [Feedback-Loops](#feedback-loops)
   - [x] Discuss where your feedback is controlling/informative and how this affects intrinsic vs. extrinsic motivation → [Controlling vs. informative](#controlling-vs-informative)
   - [x] Match each feedback element with the three SDT needs (**competence, autonomy, relatedness**). Add feedback if a need is not addressed. → [Befunde](#befunde-aus-der-tabelle)
   - [x] Discuss motivational effects (suitability, expected effectiveness, **no dark patterns**) from at least two of the groups: → [Motivationseffekte](#motivationseffekte)
     Chance & timing · Progress & goal · Pull & habit · Comparison & ending
2. - [x] Add at least two feedback effects to your game accordingly → vier Effekte, siehe Liste unter der Tabelle

## Feedback-Elemente im Spiel (Kandidaten für die Vier-Linsen-Tabelle)
Build A (`ImpfanyBetaBuild1`, T1) ist der Stand vom 13.11., Build B (T2) der vom 30.11. Alle Elemente der Tabelle kamen nach Build A dazu.

| Element | Commit | Datum | Timescale | Function | Modality | Diegesis | SDT |
|---|---|---|---|---|---|---|---|
| Shop mit Items zwischen den Levels | `71056bb` | 24.11. | Long-term (innerhalb des Runs) | Evaluating | visuell | Spielwelt (Raum, Tisch, Preisschilder) | Autonomy, Competence |
| Treffer-Feedback: Knockback, Stun, White Flash | `dd719d7` | 25.11. | Micro | Informing | visuell | Spielwelt | Competence |
| PopUp-Panels / Counter („Level completed", Level- und Wellenname) | `c31ff78` | 26.11. | Loop | Evaluating („Level completed"), Informing (Namen) | visuell | Overlay | Competence |
| Death-Animationen | `8480392` | 26.11. | Micro | Informing | visuell | Spielwelt | Competence |
| Gegner umwerfen | `be3b2b8` | 26.11. | Micro | Informing | visuell | Spielwelt | Competence |
| Coins mit Magnet | `32aa17a` | 26.11. | Micro | Evaluating | visuell | Münze in der Spielwelt, Zähler als Overlay | Competence, über den Shop auch Autonomy |
| Heilraum mit Vollheilung | `ea23c96` | 27.11. | Loop | Informing | visuell | Spielwelt (pulsierendes Herz) | Autonomy |
| Herz-Anzeige | `cbf06ac` | 27.11. | Micro | Informing | visuell | Overlay (HUD) | Competence |
| Vignette | `7362581` | 27.11. | Micro (Puls bei Schaden), dauerhaft bei wenig Leben | Informing | visuell | Overlay | Competence |
| Win/Death-Screens mit erreichtem Level und Welle | `059a90c` | 27.11. | Loop (Ende des Runs) | Evaluating, Informing | visuell | Overlay | Competence |
| Hoodini (Shopkeeper) | `46e3379` | 27.11. | – (reagiert noch nicht) | – | visuell | Spielwelt | Relatedness (schwach) |

### Befunde aus der Tabelle

- **Timescale:** Micro und Loop sind gut besetzt. Long-term entsteht über das Erkunden: Der Spieler muss erst herausfinden, welcher Raum wofür da ist und dass das Verlassen die nächste Welle startet und den anderen Raum ausschließt. Dieses Wissen trägt er in den nächsten Run mit. Das Spiel selbst speichert rundenübergreifend nichts.
- **Function:** überwiegend informierend, passend zum Ergebnis unter [Controlling vs. informative](#controlling-vs-informative).
- **Modality:** nur ein Kanal. Es gibt weder Audio noch Rumble. Redundanz besteht nur innerhalb des Visuellen: Schaden zeigt sich gleichzeitig in Herz-Anzeige und Vignette.
- **Diegesis:** Kampf-Feedback sitzt in der Spielwelt, Status und Fortschritt liegen als Overlay darüber.
- **SDT:** Competence dominiert, Autonomy hängt an Shop und Heilraum.
- **Relatedness:** In Build A fehlte sie ganz. Build B hat mit Hoodini einen Shopkeeper, also einen Ansatz für „believable characters". Er ist noch nicht animiert und reagiert nicht auf den Spieler. Der erreichte Stand lässt sich bisher nur mündlich vergleichen.
- **Ausblick:** Hoodini animieren und auf Käufe reagieren lassen, den erreichten Stand vergleichbar machen, Sound als zweiten Kanal.

- [x] Tabelle ausfüllen
- [x] Festlegen, welche **zwei** Effekte als EE6-Ergänzung gelten (vorher/nachher zeigen):
  1. **Leistungsrückmeldung:** „Level completed" nach jedem Level und „You reached Level X Wave X" beim GameOver
  2. **Items als Belohnung:** Münzen kaufen im Shop Items, statt nur Heilung zu bezahlen
  3. **Treffer-Feedback am Gegner:** Knockback, Stun und weißes Aufblitzen bei jedem Treffer
  4. **Schadens-Vignette:** erscheint, wenn der Spieler Schaden nimmt oder wenig Leben hat

## Feedback-Loops

Positiv = der Abstand zwischen starken und schwachen Spielern wächst, negativ = er schrumpft.

### Build A (T1): nur ausgleichende Loops

| | Positiver Loop (verstärkt) | Negativer Loop (gleicht aus) |
|---|---|---|
| **Belohnung** | fehlt | **Comeback-Bonus:** Schaden genommen → für 10 Münzen 1 Leben zurückkaufen |
| **Bestrafung** | fehlt | **Leader-Handicap:** Level geschafft → nächstes Level mit mehr Gegnern → länger und schwerer |

Befund: Münzen ließen sich nur für Heilung ausgeben. Wer keinen Schaden nahm, konnte mit ihnen nichts anfangen, die Belohnung war also gerade für starke Spieler wertlos. Es gab keinen Loop, der den Spieler stärker macht.

### Build B (T2): alle vier Felder besetzt

| | Positiver Loop (verstärkt) | Negativer Loop (gleicht aus) |
|---|---|---|
| **Belohnung** | **Snowball:** Kill → Geld → Item im Shop → stärker → mehr Kills | **Comeback-Bonus:** Schaden genommen → Vollheilung möglich → überlebt die Welle |
| **Bestrafung** | **Death Spiral:** Schaden → heilen statt Shop → nicht stärker → nächste Welle härter → wieder Schaden | **Leader-Handicap:** Level geschafft → nächstes Level mit mehr Gegnern → länger und schwerer |

Der höhere Score pro Level ist eine Belohnung, verändert die Stärke des Spielers aber nicht und gehört deshalb zu keinem Loop.

### Heilen oder Shop (Build B)

Die Heilung kostet keine Münzen mehr, sondern ist pro Welle die Alternative zum Shop-Besuch: Beim Verlassen des Heilraums startet die nächste Welle und der Shop schließt. Sie enthält zwei Loops:

- **Comeback-Bonus:** Die Heilung füllt immer voll auf. Ihr Nutzen wächst also mit dem Rückstand, während der Preis (ein Shop-Besuch) gleich bleibt. Bei wenig Schaden lohnt sich der Shop, bei viel Schaden die Heilung.
- **Death Spiral:** Die Heilung stellt nur den alten Stand wieder her, der verpasste Shop fehlt gegenüber den wachsenden Wellen dauerhaft. Wer mehrere Wellen hintereinander heilen muss, fällt trotz voller Leben zurück.

### Wirkung auf den Flow

- **Build A:** Die Wellen wuchsen, der Spieler nicht. Die Schwierigkeit stieg damit nur über die Gegnerzahl, ohne dass sich der Spieler stärker fühlen konnte.
- **Gute Spieler (Build B):** Snowball und Leader-Handicap halten sich die Waage. Der Spieler wird stärker, die Wellen auch, die Herausforderung bleibt erhalten.
- **Schwache Spieler (Build B):** Sie trifft es doppelt, weil die Wellen wachsen und sie wegen der Heilung den Shop verpassen. Hier kann Flow in Frust kippen.
- **Spätes Spiel (Build B):** Ab einer gewissen Gegnerzahl steigt die Schwierigkeit nicht mehr, während die Items den Spieler weiter beschleunigen, bis sich die Steuerung nicht mehr gut anfühlt. Der Snowball überholt dort das Leader-Handicap. Deshalb endet das Spiel nach Level 10.
- **Agency (Build B):** Der Spieler löst den Ausgleich selbst aus und entscheidet, wann sich die Heilung lohnt. Laut Vorlesung ist das wichtiger als die Frage Bonus oder Handicap (Gonçalves et al. 2024).

## Controlling vs. informative

Nach der Cognitive Evaluation Theory wirkt eine Belohnung controlling („du tust das für mich", Autonomy sinkt) oder informativ („du bist gut darin", Competence steigt).

### Build A (T1)

- **Münzen:** 1 pro Kill, nur für Heilung nutzbar. Das ist eine erwartete Bezahlung pro Aktion ohne Entscheidung und ohne Aussage über das Können.
- **Leistungsrückmeldung:** fehlte. Es gab weder eine Meldung nach einem Level noch eine Angabe, wie weit man gekommen ist.
- **Treffer:** ohne sichtbare Reaktion des Gegners und ohne Rückmeldung bei eigenem Schaden.

Befund: Das einzige belohnende Feedback war controlling, informatives Feedback über die eigene Leistung gab es nicht.

### Build B (T2)

| Element | Einordnung | Begründung |
|---|---|---|
| Münzen (1 pro Kill) | eher controlling | Erwartete Belohnung pro Aktion. Der Shop macht sie aber zum Mittel für eine Entscheidung |
| Treffer-Feedback am Gegner | informativ | Zeigt sofort, dass der eigene Treffer gewirkt hat |
| Schadens-Vignette | informativ | Zeigt den eigenen Zustand und die Gefahr |
| „Level completed" | informativ, leicht bewertend | Bestätigt einen Erfolg |
| Level- und Wellenname | informativ | Zeigt den Fortschritt |
| „GameOver: you reached Level X Wave X" | informativ | Sagt, wie weit das eigene Können gereicht hat |
| „You won" | informativ, bewertend | Erfolgsmeldung am Ende |

### Wirkung auf intrinsische und extrinsische Motivation

- **Kein Untergraben:** Es gibt keine Timer, keine Tagesbelohnungen und keinen Zwang. Nichts verlagert die Motivation nach außen.
- **Antrieb in Build B:** „Wie weit komme ich?" ist ein Kompetenzmotiv und liegt auf dem Motivationskontinuum auf der autonomen Seite. Build B macht dieses Motiv erst sichtbar, weil das Spiel den erreichten Stand jetzt nennt.
- **Münzen:** In Build A waren sie reine Bezahlung. In Build B dienen sie einer Entscheidung im Shop, was Autonomy stützt.

### Verbleibende Schwächen in Build B

- **Shop ab Level 3:** Der Spieler kann alle drei Items kaufen und entscheidet im Shop nichts mehr. Als Entscheidung bleibt nur „Heilen oder Shop".
- **Kein Bezugspunkt:** Der erreichte Stand wird nicht rundenübergreifend gespeichert. Der Spieler erfährt nicht, ob er besser war als beim letzten Mal.
- **Münzen ohne Rückmeldung:** Beim Einsammeln steigt nur der Zähler, es gibt keinen Sound.

## Motivationseffekte

Hauptgruppen sind Progress & goal und Pull & habit, die beiden anderen sind kurz eingeordnet.

### Progress & goal

| Effekt | Build A (T1) | Build B (T2) | Eignung und Wirkung |
|---|---|---|---|
| **Goal gradient** (je näher das Ziel, desto mehr Einsatz) | Kein sichtbares Ziel, Münzen nur für Heilung | Itempreis 15 und Münzzähler zeigen den Abstand zum nächsten Kauf. Level und Welle stehen im HUD und erscheinen zusätzlich als PopUp | Passt gut für die Zwischenziele, der Abstand ist jederzeit ablesbar. Das Endziel (Sieg nach Level 10) wird dem Spieler nicht mitgeteilt, auf das Gesamtziel wirkt der Effekt deshalb nicht |
| **Zeigarnik/Ovsiankina** (Unterbrochenes will man fortsetzen) | GameOver ohne Angabe, wo man stand | „You reached Level X Wave X" benennt die Stelle, an der es abbrach | Passt gut und erzeugt den Impuls „noch ein Run". Kein Druck, weil nichts verfällt |

### Pull & habit

| Effekt | Build A (T1) | Build B (T2) | Eignung und Wirkung |
|---|---|---|---|
| **Curiosity / Information gap** | Nichts zu entdecken | Der Spieler muss erkunden, welcher Raum wofür da ist und was das Verlassen auslöst. Der Name der nächsten Welle kündigt an, was kommt | Passt gut, wirkt aber vor allem in den ersten Runs, danach ist die Lücke geschlossen |
| **Loss aversion** | Heilung kostete Münzen, die sonst wertlos waren, also kein gefühlter Verlust | Heilen heißt, auf den Shop zu verzichten | Macht die Entscheidung gewichtig. Vertretbar, weil der Verlust im Run bleibt |
| **Streaks, Compulsion loop** | nicht vorhanden | nicht vorhanden | Bewusst weggelassen |

### Chance & timing

Jeder Gegner droppt genau eine Münze. Das ist eine feste, vorhersehbare Belohnung ohne Überraschung (kein Reward Prediction Error): ehrlich, aber wenig aufregend. Auch das Angebot im Shop ist nicht zufällig. Lootboxen und Zufall bei Belohnungen gibt es nicht.

### Comparison & ending

- **Peak-End-Regel:** Das Ende prägt die Erinnerung. Build A endete kommentarlos, Build B endet mit dem erreichten Stand bzw. „You won". Der Fragebogen wird direkt nach diesem Ende ausgefüllt.
- **Sozialer Vergleich:** Der erreichte Stand lässt sich bisher nur mündlich vergleichen.

### Dark Patterns

Keine: kein Echtgeld, kein Zufall bei Belohnungen, keine Timer oder Streaks über Sessions hinweg, keine vorgetäuschten Beinahe-Erfolge. Die GameOver-Meldung nennt den echten Stand.
