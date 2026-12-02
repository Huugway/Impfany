# EE5 – Entscheidungen & Information Balancing

Quelle: `EE5_Decision-Walkthrough/EE_WS26_05_InformationBalancing.pdf` (die PDF heißt intern „06 – Experiences from Decision Making and Information Balancing“)

Die Vorlesung stützt sich stark auf **Tynan Sylvester, „Designing Games“** (O'Reilly 2013, Kapitel zu Entscheidungen und Information Balance). Sylvester ist der Entwickler von RimWorld. Unten gibt es ein Video von ihm.

## Worum geht's?

Spiele erzeugen Emotionen nicht nur durch **Ereignisse**, sondern vor allem durch **Entscheidungen**. Man fühlt die **möglichen Zukünfte**. Damit Entscheidungen interessant sind, muss man ihre **Tragweite** (Pyramid of Consequences), ihren **Denkaufwand** (Decision Scope) und ihren **Rhythmus** (Decision Pacing) gestalten. Spielende müssen die Folgen **teilweise vorhersagen** können (Partial Predictability), und dafür brauchen sie die **richtige Menge Information** (Information Balancing: weder Starvation noch Glut).

## Erklärung

### Emotionen durch Ereignisse vs. durch Entscheidungen
- **Ereignisse:** Verstecken → Monster taucht auf → **Angst**. Angreifen → Sieg → **Triumph**. Ursache und Wirkung sind offensichtlich, die Emotion entsteht **in der Gegenwart**.
- **Entscheidungen** wirken anders: Eine Entscheidung ist **die Wahl zwischen mehreren möglichen Zukünften**. Sie handelt von **Konsequenzen**, von etwas, das passieren **könnte**.
- Beispiel: Ob man an der Kante eines Hochhauses steht oder in einer friedlichen Wiese, die Handlung ist dieselbe (stehen, schauen), es passiert nichts. Trotzdem fühlt es sich völlig anders an, weil man die **Möglichkeit** spürt.
- Sid Meier: *„Gameplay is a series of interesting choices.“*
- **Emotion durch Entscheidung = das Gefühl für die Möglichkeit, dass etwas passiert.**

### Pyramid of Consequences – die Tragweite einer Entscheidung
![Pyramid of Consequences](img/ee5/folie08.png)
*Vorlesungsfolie (PDF-Seite 8): Pyramid of Consequences*

Von oben (selten, schwer) nach unten (häufig, leicht). Die Pyramidenform zeigt die **empfohlene Menge** im Spiel: **wenige** Entscheidungen auf Leben und Tod, **viele** kleine.

| Stufe | Bedeutung | Beispiel (Folie) |
|---|---|---|
| **Life or Death** (kritisch) | Überleben steht auf dem Spiel | in die Lücke ausweichen oder mit 1 HP den Treffer kassieren |
| **Important** | direkte, unmittelbare Wirkung | Schild jetzt nutzen oder aufheben; man nimmt sofort Schaden |
| **Necessary** | indirekte oder verzögerte Wirkung | Upgrade zwischen den Wellen wählen, zahlt sich evtl. erst später aus |
| **Minor** | kleine Wirkung, direkt oder indirekt | eine Münze in Super Mario aufsammeln |
| **Inconsequential** | keine Wirkung | Farbe des Raumschiffs wählen |

**Nutzen fürs Design:** Man ordnet jede Entscheidung im Spiel einer Stufe zu und prüft die Verteilung. Gibt es nur Belangloses, wird es langweilig. Gibt es nur Leben-oder-Tod-Entscheidungen, wird es erschöpfend. Man kann eine Entscheidung gezielt **eine Stufe hoch- oder herunterschieben**, indem man ihre Konsequenz verändert (z. B. Upgrades wirken sofort statt erst später).

### Decision Scope – wie viel Nachdenken eine Entscheidung braucht
1. **Nondecisions** – Gewohnheit, offensichtlich, kein Denken nötig. Halten beschäftigt, tragen nicht zum Flow bei. *Man feuert einfach weiter auf die eine langsame Drohne, weil es keine Alternative gibt.*
2. **Twitch decisions** – kleinste sinnvolle Entscheidungen, **< 1 Sekunde**: schlagen oder treten, nachladen oder warten, links oder rechts. **Grundlage für Flow.** *Schuss kommt von links → nach rechts ausweichen.*
3. **Tactical decisions** – **1–5 Sekunden**, bewusstes Denken: Was kaufen? Welche Einheit? Welcher Weg? Parameter vergleichen. *Erst den Heiler hinten oder die Nahkämpfer vorne ausschalten?*
4. **Profound decisions** – **10 Sekunden und mehr**, man bringt Wissen, Gefühl, Kultur, Menschlichkeit ein. Entstehen nur aus den elegantesten Systemen, die meisten Spiele haben keine. *Letztes Leben opfern, um den Teamkameraden wiederzubeleben, oder den eigenen Highscore schützen?*
5. **Impossible decisions** – nicht mehr verstehbar, werden zu **Rauschen**, man wählt zufällig. Kein Beitrag zum Flow. *Eines von 12 Upgrades mit versteckten Werten wählen, während 40 Gegner angreifen.*

### Decision Pacing – Abwechslung über die Zeit
![Decision Pacing: Decision Scope variiert über die Zeit](img/ee5/folie10.png)
*Vorlesungsfolie (PDF-Seite 10): Decision Pacing: Decision Scope variiert über die Zeit*

![Zusammenfassung: der Becher mit Loch (Flow of Decisions)](img/ee5/folie11.png)
*Vorlesungsfolie (PDF-Seite 11): Zusammenfassung: der Becher mit Loch (Flow of Decisions)*

- **Wichtigste Regel: den Scope über die Zeit variieren** (Twitch → Taktik → Twitch → Pause → Taktik …).
- Problem: Im Kopf plant man nur die spannenden Momente, langweilige Lücken blendet die Vorstellung **automatisch aus**.
- **Methode: Decision Walkthrough.** Man geht **jede Sekunde des Spiels in Echtzeit im Kopf durch, ohne etwas zu überspringen**: jede langweilige Animation, Ladezeit, sinnlose Tastendrücke. **5 Minuten Spiel = 5 Minuten Nachdenken.**
- Schlechtes Pacing erzeugt:
  - **Flow Gaps** – Zeiträume, in denen der Kopf nichts zu tun hat (Cutscenes, Ladezeiten, Rundenwechsel im Multiplayer). Lösungen: Minispiele beim Laden (Ridge Racer), Kamera steuern oder chatten lassen
  - **Overflow** – Spielende werden von Entscheidungen **überflutet**. Fällt oft erst auf, wenn man **nicht nur mit erfahrenen Testern** testet. Lösung: Entscheidungsdruck reduzieren

**Bild: Der Kopf ist ein Becher mit Loch.** Es muss ständig ein dünner Strahl Wasser (Entscheidungen) nachfließen. Entscheidungen sind Nachfüllungen. Zu wenig → **Flow Gap → Langeweile → Abbruch**. Zu viel → **Becher läuft über → keine Entscheidung möglich → Abbruch**. Größe und Timing müssen stimmen.
- **Staging:** neue Entscheidungen schrittweise einführen (erst die Aktion und ihre Folgen lernen)
- Mit dem **Skill** des Spielers ändert sich der Scope: Was anfangs taktisch war, wird später Twitch. **Skill Ceiling** = maximaler Scope, **Skill Range** = Vielfalt der Scopes
- **Dilemmata:** Wahl zwischen nicht-optimalen Optionen, Konsequenzen abwägen, keine perfekte Antwort → realistisch, erzeugt Tiefe

### Gameplay vs. Storytelling
- **Storytelling** = entscheiden, **was passiert** (Abfolge von Ereignissen). Leser/Zuschauer erleben, was passiert.
- **Gameplay Design** = entscheiden, **was entstehen könnte** (Abfolge von Entscheidungen). Spielende simulieren unbewusst ständig alle möglichen Ausgänge (gewinnen, verlieren, leben, sterben). **Die Emotionen entstehen, ob die Ausgänge eintreten oder nicht.**
- Interaktionsdesigner müssen fragen: Was wird der Nutzer **erwägen** zu tun? Welche Ausgänge kann er **erwarten/vorhersagen**?

### Partial Predictability – teilweise Vorhersagbarkeit
- Für sinnvolle Entscheidungen müssen Ausgänge **vorhersagbar** sein (Konsistenz): nicht unerkennbar, nicht unausweichlich. *Wer vom Dach fällt, stirbt.*
- **Warum nur teilweise?**
  - **Gar nicht vorhersagbar:** Planen ist unmöglich, eine Million bedeutungsloser Zukünfte
  - **Vollständig vorhersagbar:** keine Denkarbeit, also keine bedeutsamen Entscheidungen
- **Voraussetzung: ein konsistentes und verständliches System.** Die Realität ist so eins (eine Tasse Tee fällt runter → wir wissen, was passiert: Physik, Schwerkraft, gelernte Regeln, auch psychologische, ökonomische, mechanische Systeme). **„Die Zukunft fühlen“ heißt, mentale Modelle bekannter Systeme anzuwenden.**
- In Spielen sind Systeme künstlich. Damit Vorhersagen Emotionen erzeugen, braucht es:
  - **Konsistenz:** gleiche Aktion → gleiche Wirkung in verschiedenen Situationen. Gelerntes ist übertragbar. *Nicht: ständig wechselnde Regeln.*
  - **Verständlichkeit (Comprehensibility):** einfach genug, nutzt Metaphern, erlaubt Lernen. *Nicht: zu komplex.*

### Information Balancing
![Information Balancing: Starvation ↔ Balance ↔ Glut](img/ee5/folie18.png)
*Vorlesungsfolie (PDF-Seite 18): Information Balancing: Starvation ↔ Balance ↔ Glut*

Eine Entscheidung hängt von der **Information** ab, die man beim Entscheiden hat:

```
zu wenig Information        richtige Menge              zu viel Information
= Information Starvation    = Information Balance       = Information Glut
→ unverständlich            → faszinierend              → trivial
```
**Information Balancing** = Information hinzufügen oder wegnehmen, damit eine Entscheidung **verständlich, aber nicht offensichtlich** ist. Elegant, weil die **Mechanik gleich bleiben kann**: Man blendet nur Teile des Interfaces ein oder aus.

**Information Starvation (zu wenig)**
- zerstört die Vorhersagbarkeit: Pappe in der Mitte des Schachbretts, Tennis im Dunkeln → hektisches, reaktives Herumzappeln, Zufallsentscheidungen
- kann Absicht sein: **Schiffe versenken** ist durch Zufall zugänglicher und sozialer
- **Muster:**
  - *Authored challenge preparation problem:* RPG-Charaktererstellung ohne Info, was später wichtig ist → Leute wählen das Sichere (80 % wählen in Mass Effect 2 den Soldaten)
  - *Mehrdeutige Vermittlung durch die Fiktion:* Waffenwerte sind Mathematik, das Waffenmodell bzw. die Animation suggeriert eine andere Wirkung als die Zahlen
  - *Lösung übers Internet:* Wenn FAQs/Video-Guides das Spielerlebnis **verbessern**, ist das Spiel **informationsarm**
- **Designer können Starvation nicht selbst sehen**, weil sie zu viel über ihr Spiel wissen und keinen Neuling simulieren können. Es ist emotional schmerzhaft (man findet seine Mechanik genial und will, dass die Leute sie selbst entdecken). Gefunden wird sie nur durch **Playtests mit anderen**, und sie **wird gefunden**, besser vor dem Release.

**Information Glut (zu viel)**
- **zu viel Information löscht Entscheidungen aus** (verpasste Chance)
- Beispiel **Modern Warfare 2, Herzschlagsensor:** zeigt Gegner in der Nähe, sogar hinter Wänden → zerstört das Versteckspiel
- Lösung: **Information wegnehmen:** Sensor wirkt nicht bei Gegnern mit Ninja-Perk (man muss damit rechnen) und aktualisiert **nur alle 3,5 Sekunden**
- schwer zu entdecken: Tester beschweren sich nicht, es läuft einfach „zu glatt“

**Wege, Information zu verstecken:**
- **Unvollständige Information:** Teile des Spielzustands sind für manche Spieler verborgen (Poker ja, Schach nein)
- **in der Zukunft** hinter komplexen Ursache-Wirkungs-Ketten (Schach zeigt alles, aber die kommenden Stellungen kosten Denkarbeit)
- **in den Köpfen anderer Spieler** (Strategien, Bluffen beim Poker als Gegengewicht zur Glut)
- **durch Geschwindigkeit** (das Gehirn braucht Zeit, ca. < 240 ms; Schere-Stein-Papier)

### Verbindung zu mentalen Modellen (Quizfrage!)
- **Starvation:** Spielende können **kein mentales Modell** aufbauen, das Vorhersagen erlaubt. Das System ist für sie nicht durchschaubar, also wird geraten.
- **Glut:** Das System zeigt alles. Spielende **brauchen ihr mentales Modell gar nicht** mehr zum Vorhersagen, die Antwort steht schon da, und die Entscheidung wird trivial.
- **Balance:** Das System Image liefert genug Hinweise für ein **nützliches, aber unvollständiges** Modell. Man kann die Zukunft teilweise vorhersagen, und genau das ist die Denkarbeit, die Spaß macht.

### Impfany-Beispiele für den Decision Walkthrough
- *Twitch:* ausweichen, zielen, schießen, Imp-Projektilen ausweichen
- *Taktisch:* welchen Imp zuerst, wann nachladen, wo positionieren
- *Necessary:* Upgrade oder Waffe zwischen den Wellen
- *Mögliche Flow Gap:* die Pause zwischen den Wellen (passiert da etwas? gibt es etwas zu entscheiden?)
- *Mögliche Starvation:* Man weiß nicht, wie viele Imps noch kommen oder wann die Welle endet (passt zu PXI *Progress Feedback* −0,47)
- *Mögliche Glut:* Wenn jede Info gleichzeitig im HUD steht, wird es unübersichtlich (Gegenregel: Shneiderman 8)
- *Partial Predictability:* Telegraphing, z. B. ein Imp leuchtet vor dem Angriff auf → man kann ausweichen, muss aber reagieren

## Prüfungsfallen
- Decision **Scope** = **Denkaufwand/Dauer**, Pyramid of **Consequences** = **Tragweite**. Das sind zwei verschiedene Achsen!
- Decision **Pacing** = **Variation des Scopes über die Zeit**, Methode = **Decision Walkthrough** (Echtzeit, nichts überspringen).
- Partial Predictability braucht **Konsistenz + Verständlichkeit**.

## Quizfragen mit Musterantworten

**How can you use the Pyramid of Consequences to craft decisions?** Ich ordne jede Entscheidung im Spiel nach ihrer Tragweite ein: Life or Death, Important (direkte Wirkung), Necessary (verzögerte Wirkung), Minor, Inconsequential. Die Pyramide zeigt die gewünschte Verteilung: wenige kritische, viele kleine Entscheidungen. Fehlt eine Ebene oder ist eine überfüllt, verändere ich die Konsequenzen einzelner Entscheidungen, um sie eine Stufe zu verschieben.

**What is the Decision Scope?** Der Denkaufwand bzw. die Zeit, die eine Entscheidung braucht, in 5 Kategorien: Nondecisions (Gewohnheit), Twitch (< 1 s, Basis für Flow), Tactical (1–5 s), Profound (≥ 10 s, Wissen und Werte) und Impossible (unverständlich, Zufall).

**Describe a method for ensuring good Decision Pacing.** Der Decision Walkthrough: das Spiel Sekunde für Sekunde in Echtzeit im Kopf durchgehen, ohne langweilige Teile zu überspringen (5 Min. Spiel = 5 Min. Analyse). Dabei Scope und Tragweite jeder Entscheidung notieren und auf Flow Gaps (nichts zu tun) und Overflow (zu viel gleichzeitig) achten. Ziel ist, dass der Scope über die Zeit variiert. Ergänzend mit unerfahrenen Testern testen.

**Explain the concept of Partial Predictability and why it is important.** Spielende müssen die Folgen ihrer Entscheidungen teilweise vorhersagen können. Ist nichts vorhersagbar, kann man nicht planen, und Entscheidungen werden zufällig. Ist alles vorhersagbar, gibt es nichts zu überlegen. Nur dazwischen entstehen bedeutsame Entscheidungen und damit Emotionen, nämlich das Gefühl für mögliche Zukünfte.

**What are the requirements that make Partial Predictability feasible?** Ein konsistentes System (gleiche Aktion, gleiche Wirkung, Gelerntes übertragbar) und ein verständliches System (einfach genug, Metaphern, erlernbar), auf das Spielende ihre mentalen Modelle anwenden können.

**Explain information starvation and glut with your knowledge on mental models.** Starvation: zu wenig Information, man kann kein brauchbares mentales Modell bilden, Vorhersagen sind unmöglich, man rät. Glut: zu viel Information, das mentale Modell wird überflüssig, weil die Antwort schon sichtbar ist, und die Entscheidung wird trivial. Balance: genug für ein nützliches, aber unvollständiges Modell.

**Propose strategies for information balancing.** Gegen Starvation: Information hinzufügen (Vorschau, Tooltip, Telegraphing, Fortschrittsanzeige, klare Fiktion passend zu den Werten), Entscheidungen schrittweise einführen (Staging), mit Neulingen testen. Gegen Glut: Information wegnehmen oder einschränken, z. B. zeitlich (Sensor nur alle 3,5 s), durch Ausnahmen (Ninja-Perk), durch Verstecken in der Zukunft, in Gegnerköpfen oder durch Geschwindigkeit. Die Mechanik bleibt dabei gleich, man ändert nur, was das Interface zeigt.

## Videos

- ⭐ [Sid Meier's Interesting Decisions](https://www.youtube.com/watch?v=WggIdtrqgKg) – GDC, Sid Meier · 🇬🇧 · der Klassiker hinter „Gameplay is a series of interesting choices“
- ⭐ [O'Reilly Webcast: Drunk Design – Game Design Under the Influence (of Emotions)](https://www.youtube.com/watch?v=jFEfD4jcxeM) – O'Reilly, Tynan Sylvester · 🇬🇧 · der Autor des Buchs, auf dem diese Vorlesung basiert, über Emotionen im Game Design
- ⭐ [Designing Interesting Decisions in Games (And When Not To)](https://www.youtube.com/watch?v=Ml5-PnVpz-I) – Rempton Games · 🇬🇧 · gute Video-Zusammenfassung zu Entscheidungen
- [Sid Meier's "Interesting Decision" framework](https://www.youtube.com/watch?v=aCwH3NjND28) – dll · 🇬🇧 · am Beispiel DOOM, gut für Shooter
- [How Cuphead's Bosses (Try to) Kill You](https://www.youtube.com/watch?v=F8T6Ul4aHTI) – Game Maker's Toolkit · 🇬🇧 · Telegraphing = Partial Predictability in der Praxis
- [Meaningful Player Choice – Game Design Theory](https://www.youtube.com/watch?v=LmVsDep7x90) – SPGD · 🇬🇧 · bedeutsame Entscheidungen, eher narrativ
- [RimWorld: Contrarian, Ridiculous, and Impossible Game Design Methods](https://www.youtube.com/watch?v=VdqhHKjepiE) – GDC, Tynan Sylvester · 🇬🇧 · optional, sein Designansatz

*Zu „Information Starvation/Glut“ und „Decision Scope“ gibt es keine guten Videos. Die Begriffe stammen aus Sylvesters Buch, die Erklärung oben deckt die Folien vollständig ab.*
