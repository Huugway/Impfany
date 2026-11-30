# EE5 – Decision Walkthrough (Impfany)

---

## Schritt 1: Durchspielen im Kopf

| # | Zeit | Moment | Was passiert? | Was kann ich tun? | Was entscheide ich? |
|---|---|---|---|---|---|
| 1 | 7 s | Startmenü | Eine Animation spielt im Hintergrund. | Ich kann auf den Play-Button drücken. | Ich entscheide, ob ich spiele oder nichts tue. |
| 2 | 5 s | Warten auf Welle 1 | Die Spielumgebung ist sichtbar. | Ich kann herumlaufen und ins Nichts angreifen. | Ich entscheide, wohin ich laufe und ob ich stehen bleibe und warte oder die Arena erkunde und mir anschaue, was es dort gibt. |
| 3 | 24 s | Welle 1 | 4 Imps spawnen. | Ich kann die Gegner angreifen und weglaufen. | Ich entscheide, ob ich die Gegner sofort angreife oder erst so lange weglaufe, bis sie sich ballen und ich alle gleichzeitig angreifen kann. |
| 4 | 11 s | Welle 2 | Startet sofort nach Welle 1. 2 Demons und 2 Imps spawnen. Demons sind neu: langsamer als Imps, halten aber mehr aus. | Ich kann angreifen, weglaufen und Coins von Welle 1 einsammeln. | Ich entscheide, ob ich zuerst die schnelleren Imps oder die zäheren Demons angreife, und ob ich jetzt Coins hole oder erst kämpfe. |
| 5 | 6 s | Welle 3 | 1 Big Demon, 2 Demons und 4 Imps spawnen. Der Big Demon ist neu: am langsamsten, hält am meisten aus. | Ich kann angreifen, weglaufen, Gegner um mich sammeln und Coins einsammeln. | Ich entscheide, ob ich zuerst die kleinen Gegner besiege und dem Big Demon ausweiche oder ihn gleich angreife, und wann ich Coins hole. |
| 6 | 26 s | Level geschafft, Tür auf | „Level X Completed!“ erscheint. Die Türen gehen auf, die Lichter gehen an und im Shop liegen Items. Es gibt kein Zeitlimit. | Ich kann übrige Coins einsammeln, zum Shop oder zum Heal-Room gehen oder in der Arena bleiben. | Ich entscheide, ob ich zuerst alle Coins hole und ob ich zum Shop oder zum Heal-Room gehe. Das eine schließt das andere aus. |
| 7 | 19 s | Shop | 3 Item-Plätze, jedes Item kostet 15 Coins. Die Items geben mehr Tempo und/oder ein Herz mehr. | Ich kann zu einem Item gehen, es mit E kaufen, sparen oder den Shop verlassen. | Ich entscheide, welches Item ich kaufe oder ob ich spare. Nach Level 1 reichen maximal 15 Coins (15 Gegner, je 1 Coin) für genau ein Item. |
| 8 | – (nicht besucht, nur 1 Raum möglich) | Heal-Room | Ein großes Herz steht im Raum. Am Herz erscheint ein E-Hinweis. | Ich kann mich mit E kostenlos und beliebig oft voll heilen oder den Raum verlassen. | Ich entscheide, ob ich heile. Im Raum selbst kostet es nichts, aber ich verzichte dafür auf den Shop. |
| 9 | 8 s | Shop verlassen, Level 2 | Das Verlassen startet das nächste Level, ebenso das Verlassen des Heal-Rooms. Die Türen schließen. Nach 5 Sekunden kommt Welle 1 mit doppelt so vielen Gegnern (8 statt 4 Imps). | Ich kann bis zur Welle herumlaufen und ins Nichts angreifen, danach kämpfen. | Ich entscheide, wann ich den Raum verlasse und wo ich mich für die Welle hinstelle. |
| 10 | 6 s | Tod oder Sieg | Tod (0 Herzen): „Game Over!“ mit erreichtem Level und Welle. Sieg (Level 10 geschafft): „You Won!“. | Ich kann auf „Back to menu“ drücken. | Ich entscheide, ob ich neu anfange oder aufhöre. Coins und Items sind nach dem Tod weg. |


---

## Schritt 2: Wie viel muss ich nachdenken?

**Scope:** 1 = gar nicht · 2 = unter 1 s · 3 = 1–5 s · 4 = ab 10 s · 5 = überfordert, ich rate

Die Zeilennummern sind dieselben wie in Schritt 1.

| # | Scope (1–5) | Warum? |
|---|---|---|
| 1 | 1 | Es gibt nur den Play-Button. |
| 2 | 1 | Kein Gegner, kein Ziel. Laufen und Schlagen haben keine Folgen. |
| 3 | 2 | Nur ein Gegnertyp. Schnelle Wahl: angreifen oder weglaufen. |
| 4 | 2–3 | Neuer Gegnertyp. Kurz abwägen: schnelle Imps oder zähe Demons zuerst? Ausweichen bleibt 2. |
| 5 | 3 | Drei Gegnertypen. Reihenfolge, Position und Coins abwägen. |
| 6 | 3 | Shop oder Heal-Room: Herzen und Coins vergleichen. Ohne Wissen über die Regel nur 1–2. |
| 7 | 3 | Items vergleichen, kaufen oder sparen. Reichen die Coins nicht, nur 1. |
| 8 | 1 | Heilen ist gratis und hat im Raum keinen Nachteil. Die eigentliche Entscheidung liegt in Zeile 6. |
| 9 | 1 | Man geht raus und wartet 5 s. |
| 10 | 1 | Nur „Back to menu“. |

**Wo gibt es nichts zu denken (Flow Gap)?** Beim Warten auf Welle 1 (5 s vor jedem Level): Es gibt keinen Gegner und kein Ziel. Auch beim Rausgehen aus dem Shop oder Heal-Room wartet man nur. Am Anfang hilft die Wartezeit, sich umzusehen, ab Level 2 bringt sie wenig.

**Wo ist es zu viel auf einmal (Overflow)?** In Level 1 nirgends, weil nur nach und nach ein neuer Gegnertyp dazukommt. In späteren Leveln ist es möglich: Jede Welle wird mit dem Level multipliziert. Welle 3 hat in Level 1 7 Gegner, in Level 10 wären es 70 auf einmal.

**Wechselt sich der Scope gut ab (Pacing)?** Im Großen ja: Er steigt von 1 (Warten) über 2 (Welle 1) auf 3 (Welle 3) und in der Pause (Shop oder Heal-Room), danach fällt er wieder auf 1. So wechseln sich Kampf und ruhiges Überlegen ab. Aber: Er kommt kaum über 3, Profound Decisions (4) gibt es nicht, und jedes Level läuft gleich ab.


---

## Schritt 3: Weiß ein neuer Spieler, was passiert?

### Kampf
- Welche Aktionen gibt es, und woran sieht man sie?
  - Laufen und drei Angriffe per Linksklick. Die Angriffe sieht man erst nach dem Klick an ihrer Animation. Sie wechseln immer in derselben Reihenfolge: 1. Faust trifft rundum (360°), stößt Gegner weg. 2. Metallhandschuh trifft vor einem (90°), betäubt 2 s. 3. Dolch trifft nur schmal geradeaus (15°). Danach beginnt es wieder bei der Faust.
- Gelten immer dieselben Regeln? Sind sie verständlich? 
  - Ja und ja. Die Reihenfolge der Angriffe ist immer gleich, und jeder Angriff wirkt immer gleich. Man lernt sie schnell durch Ausprobieren.
- Sind die Folgen vorhersehbar? 
  - Teilweise. Am Anfang weiß man nicht, welcher Angriff was bewirkt. Nach den ersten Wellen hat man alles an Kampfmechanik kennengelernt und kann planen. Wo die Gegner spawnen, bleibt zufällig, und pro Level werden es mehr.

### Shop
- Welche Aktionen gibt es, und woran sieht man sie? 
  - Zu einem Item gehen, es mit E kaufen, sparen oder rausgehen. Man sieht es am Schild „Shop“, an den 15c-Preisschildern und am E-Hinweis, der beim Item erscheint.
- Gelten immer dieselben Regeln? Sind sie verständlich?
  - Teilweise. Jedes Item kostet laut Schild 15 Coins und wird mit E gekauft, das ist gleich und verständlich. Nicht erkennbar ist, dass Rausgehen das nächste Level startet und man danach nicht mehr in den Heal-Room kann. 
- Sind die Folgen vorhersehbar? 
  - Teilweise. Den Preis kennt man, die Wirkung nicht: Es gibt keinen Text, man muss sie aus dem Bild raten (Gürtel = Tempo, Milch = Herz). Welche Items wo liegen, ist zufällig.

### Heal-Room
- Welche Aktionen gibt es, und woran sieht man sie? 
  - Zum Herz gehen und mit E heilen oder rausgehen. Man sieht es am Schild „Heal“, am großen Herz und am E-Hinweis.
- Gelten immer dieselben Regeln? Sind sie verständlich? 
  - Teilweise. E am Herz heilt immer voll, kostenlos und beliebig oft, E funktioniert wie im Shop. Dass hier alles gratis ist, im Shop aber nicht, und dass Rausgehen das Level startet, wird nicht erklärt.
- Sind die Folgen vorhersehbar? 
  - **Voll** beim Heilen: Das Herz macht klar, was passiert, und die Herzanzeige bestätigt es. **Gar nicht** beim Rausgehen: Beim ersten Mal weiß man nicht, dass der Shop danach zu ist.

---

## Schritt 4: Info-Check

🔴 Starvation = zu wenig Info · 🟢 Balance = passt · 🔵 Glut = zu viel Info, Entscheidung trivial

| Entscheidung | Was weiß ich? | Was fehlt oder ist zu viel? | 🔴 / 🟢 / 🔵 |
|---|---|---|---|
| Im Kampf: wen angreifen, wohin laufen? | Ich weiß, dass die Gegner auf mich zulaufen. | Wie viel Leben ein Gegner noch hat. | 🟢 |
| Im Shop: welches Item, oder sparen? | Ich weiß, wie viel die Items kosten. | Welche Effekte die Items haben. | 🔴 |
| Im Heal-Room: heilen oder nicht? | Dass ich mit E interagieren kann. | Gibt es im Raum einen Grund, nicht zu heilen? Es fehlt die Info, dass die Wellen weitergehen, sobald ich den Raum verlasse. | 🟢 |
| Shop verlassen oder bleiben? | Dass keine Gegner spawnen, solange ich im Shop bin. | Es fehlt die Info, dass die Wellen weitergehen, sobald ich den Raum verlasse. | 🟢 |
| Level geschafft: in den Shop oder in den Heal-Room? | Beide Türen sind offen. Ich kenne meine Herzen und Coins. | Es fehlt die Info, dass ich pro Pause nur in einen Raum kann. | 🔴 |

**Wo kann ich Info hinzufügen?** Items könnten durch eine Statuseffektanzeige mehr Informationen geben.

**Wo kann ich Info verstecken?**
Eher nirgends. Das Spiel gibt an keiner wichtigen Stelle zu viel Info. Was schon verborgen ist und so bleiben kann: die Spawnpunkte und das Leben der Gegner, das hält den Kampf spannend. Beim Heilen ist die Wahl im Raum zwar klar, das liegt aber an der Regel (gratis) und nicht an zu viel Info.

**Wo kann ich eine Folge ankündigen oder schrittweise zeigen (stagen)?** 
Bevor man einen Raum betritt, könnte ein Schild an beiden Türen „Nur ein Raum pro Level“ zeigen. Bevor man rausgeht, könnte an der Tür „Nächstes Level startet“ stehen. So lernt man die Regel nach Level 1 und kann danach planen, bzw. lernt der Spieler das nach dem ersten Run.

**Meine 2–3 größten Probleme:**
1. Spieler wissen nicht, dass sie nur in einen Raum können, deshalb ist die Wahl Shop oder Heal-Room beim ersten Mal Zufall.
2. Spieler wissen nicht, was die Items bewirken, deshalb raten sie beim Kaufen.
3. Spieler wissen nicht, dass Rausgehen das nächste Level startet, deshalb sind sie unvorbereitet.

---

## Schritt 5: Verbessern

### Änderung 1
- **Problem:** Coins hatten kaum einen Zweck. Spieler konnten damit nur heilen (E, 10 Coins, Platzhalter) und wussten nicht, wofür sich das Sammeln sonst lohnt.
- **Änderung:** Wir haben einen Shop zwischen den Leveln hinzugefügt. Preisschilder (15c) und ein E-Hinweis zeigen, was ein Item kostet und wie man es kauft.
- **Wirkung:** Dadurch können Spieler besser entscheiden, ob sie Coins einsammeln, ein Item kaufen oder sparen. Noch offen: Die Wirkung der Items wird nicht gezeigt.
- **Status:** schon gebaut (Build B)
- **Vorher-Screenshot:** Build A, Level 2: Coins werden gezählt (10), aber ein Shop ist nicht zu sehen

  ![Vorher: Build A](EE5_Vorher_BuildA.png)

- **Nachher-Screenshot:** Shop in Build B, Level 1 geschafft

  ![Nachher: Shop](EE5_Nachher_Shop.png)

### Änderung 2
- **Problem:** Heilen mit E gegen Coins ging überall, auch mitten im Kampf. Es war fast immer die naheliegende Wahl und kaum eine Entscheidung.
- **Änderung:** Wir haben es durch einen Heal-Room ersetzt. Ein Schild, ein großes Herz und ein E-Hinweis zeigen, wo und wie man sich heilt. Es ist kostenlos, geht aber nur zwischen den Leveln.
- **Wirkung:** Dadurch müssen Spieler abwägen, ob sie in der Pause heilen oder in den Shop gehen (Dilemma), und im Kampf vorsichtiger mit ihren Herzen umgehen. Noch offen: Dass nur ein Raum pro Pause geht, wird nicht gezeigt.
- **Status:** schon gebaut (Build B)
- **Vorher-Screenshot:** Build A, derselbe Screenshot: 10 Coins und 5 von 6 Herzen, Heilen wäre mit E möglich, aber kein Hinweis darauf ist zu sehen

  ![Vorher: Build A](EE5_Vorher_BuildA.png)

- **Nachher-Screenshot:** Heal-Room in Build B mit Herz und E-Hinweis, Level 1 geschafft

  ![Nachher: Heal-Room](EE5_Nachher_HealRoom.png)

---

## Für die Folie (ganz zum Schluss)

- **Wichtigste Erkenntnis:** In Build A hatte Geld kaum eine Funktion. Man konnte damit nur per E heilen (10 Coins), und das war eine Platzhalterfunktion. Beim Geldausgeben gab es also keine interessante Entscheidung.
- **Was wir geändert haben:** Wir haben den Shop hinzugefügt, damit man sein Geld ausgeben kann. Das Heilen mit E gegen Geld haben wir durch einen eigenen Heal-Room ersetzt.
- **Warum:** Coins bekommen so einen sichtbaren Zweck: Man kann auf ein Item sparen und seine Wirkung in den nächsten Wellen merken (verzögerte Folge). Heilen mit E war im Kampf fast immer die naheliegende Wahl und kaum eine Entscheidung. Jetzt muss man zwischen den Leveln abwägen: im Heal-Room Herzen auffüllen oder im Shop dauerhaft stärker werden. Das ist ein Dilemma, und die Pause bringt Abwechslung ins Pacing. Noch offen: Dass man nur einen Raum pro Pause besuchen kann und was die Items bewirken, wird nicht gezeigt.
