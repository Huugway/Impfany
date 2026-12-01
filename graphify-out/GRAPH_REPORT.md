# Graph Report - Impfany  (2026-12-01)

## Corpus Check
- 112 files · ~626,842 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 1092 file(s) not represented in the graph (top: .meta 864, .asset 101, .prefab 24)

## Summary
- 1282 nodes · 1912 edges · 100 communities (79 shown, 21 thin omitted)
- Extraction: 95% EXTRACTED · 5% INFERRED · 0% AMBIGUOUS · INFERRED: 88 edges (avg confidence: 0.89)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `546f3450`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- unityengine
- manifest.json
- dependencies
- com.unity.2d.common
- GameFlow
- com.unity.2d.sprite
- BigCompletionTextPresenter
- packages-lock.json
- dependencies
- com.unity.2d.tilemap
- PlayerHealth
- com.unity.render-pipelines.core
- com.unity.modules.animation
- com.unity.test-framework
- Hugo — Übergabe Waffen ↔ Spieler
- Merlin – Flow, UI & Audio (Entwurf zur Durchsicht)
- StatModifiers
- MeleeConeIndicator
- Weapon
- com.unity.modules.jsonserialize
- WeaponSystem/README.md
- build_diagrams.py
- com.unity.modules.physics2d
- dependencies
- com.unity.collections
- com.unity.modules.uielements
- com.unity.modules.imageconversion
- Erklärung zur KI-Nutzung
- Impfany rule-set and overview
- com.unity.modules.accessibility
- EnemyTracker
- Jannis — Weapons & upgrades
- WeaponSettings
- com.unity.modules.unitywebrequest
- Waffensystem – Systemdiagramme
- CameraZoom
- Weapons & progression — gameplay decisions
- EnemyHealth
- Erklärung
- com.unity.inputsystem
- Teil 2: Kontrollierte Experimente
- EnemyMovement
- com.unity.modules.androidjni
- com.unity.collab-proxy
- com.unity.ide.rider
- Erklärung
- EE5 – Decision Walkthrough (Impfany)
- EnemyHitFlash
- Erklärung
- com.unity.modules.imgui
- MeleeConeAttackBehaviour
- com.unity.mathematics
- dependencies
- com.unity.modules.ai
- com.unity.modules.physics
- com.unity.modules.umbra
- Next implementation — weapon-owned phases
- Erklärung
- dependencies
- Erklärung
- WalletTextPresenter
- ItemDebugPanel
- KI Nutzung Jannis
- hugo-ki-use.md
- NumericTextPresenter
- com.unity.modules.audio
- WeaponPhase
- Impfany · Lerngraph für Experience Engineering
- com.unity.searcher
- EE7 – Evaluate resulting prototype 2 in a user study and reflect on your work
- Impfany/Handoff-Hugo-Waffen.md
- Impfany/Jannis.md
- Impfany/WeaponsAndProgression.md
- Erklärung
- WeaponDebugAttackBehaviour
- Quizfragen EE0–EE6 (Prüfungsvorbereitung)
- Aufgaben (Folientext)
- EnemyTracker
- Aufgaben (Folientext)
- LevelTextPresenter
- WaveTextPresenter
- com.unity.ext.nunit
- com.unity.nuget.mono-cecil
- com.unity.test-framework.performance
- PixelArtImportDefaults.cs
- com.unity.modules.wind
- com.unity.timeline
- EE4 – Analyze and Optimize your Interface
- Lernskript Experience Engineering – Übersicht & Lernplan
- Vorlesungen – Experience Engineering (DT2, WS26, Prof. Dr. Jonas Schild)
- EE3 – Finalize Experiment and Analyze, interpret and discuss user data
- EE6 – Feedback Systems

## God Nodes (most connected - your core abstractions)
1. `GameFlow` - 49 edges
2. `EnemyMovement` - 31 edges
3. `Weapon` - 28 edges
4. `Impfany.Weapons` - 23 edges
5. `SpawnEnemyScript` - 22 edges
6. `WeaponSettings` - 22 edges
7. `PlayerHealth` - 21 edges
8. `ItemDebugPanel` - 20 edges
9. `EnemyTracker` - 17 edges
10. `NumericTextPresenter` - 17 edges

## Surprising Connections (you probably didn't know these)
- `Prefab und Zielen` --references--> `Weapon`  [INFERRED]
  Docs/WeaponSystem/Handoff-Hugo-Waffen.md → ImpfanyGame/Assets/Features/Weapons/Scripts/Weapon.cs
- `What we are building` --references--> `Weapon`  [INFERRED]
  Docs/WeaponSystem/WeaponImplementationNext.md → ImpfanyGame/Assets/Features/Weapons/Scripts/Weapon.cs
- `Player/weapon integration — updated design` --references--> `Weapon`  [INFERRED]
  Docs/WeaponSystem/WeaponsAndProgression.md → ImpfanyGame/Assets/Features/Weapons/Scripts/Weapon.cs
- `Aktueller Aufbau` --references--> `HeartHUD`  [INFERRED]
  Docs/Merlin.md → ImpfanyGame/Assets/Features/GameFlow/Scripts/UI/HUD/HeartHUD.cs
- `Direkte Code-Unterstützung` --references--> `LevelTextPresenter`  [INFERRED]
  Docs/Abgabe/merlin-ki-use.md → ImpfanyGame/Assets/Features/GameFlow/Scripts/UI/HUD/LevelTextPresenter.cs

## Import Cycles
- None detected.

## Communities (100 total, 21 thin omitted)

### Community 0 - "unityengine"
Cohesion: 0.11
Nodes (4): Impfany.Weapons, Impfany.Modifiers, IPlayerDamageable, MeleeConeShape

### Community 1 - "manifest.json"
Cohesion: 0.04
Nodes (53): com.unity.2d.sprite, com.unity.2d.tilemap, com.unity.modules.animation, com.unity.modules.assetbundle, com.unity.modules.audio, com.unity.modules.director, com.unity.modules.imageconversion, com.unity.modules.imgui (+45 more)

### Community 2 - "dependencies"
Cohesion: 0.04
Nodes (54): dependencies, com.unity.2d.animation, com.unity.2d.aseprite, com.unity.2d.psdimporter, com.unity.2d.sprite, com.unity.2d.spriteshape, com.unity.2d.tilemap, com.unity.2d.tilemap.extras (+46 more)

### Community 3 - "com.unity.2d.common"
Cohesion: 0.18
Nodes (11): depth, source, url, version, dependencies, depth, source, url (+3 more)

### Community 4 - "GameFlow"
Cohesion: 0.07
Nodes (16): Aktueller Aufbau, DeleteCoin, GameFlow, CurrentLevel, CurrentWave, IsInShop, WaitingForShop, GameStatus (+8 more)

### Community 5 - "com.unity.2d.sprite"
Cohesion: 0.18
Nodes (11): dependencies, depth, source, url, version, dependencies, depth, source (+3 more)

### Community 6 - "BigCompletionTextPresenter"
Cohesion: 0.12
Nodes (5): GameOverTextPresenter, BigCompletionTextPresenter, TargetText, BigWaveTextPresenter, TargetText

### Community 7 - "packages-lock.json"
Cohesion: 0.05
Nodes (37): com.unity.2d.sprite, com.unity.2d.tilemap, com.unity.modules.animation, com.unity.modules.assetbundle, com.unity.modules.audio, com.unity.modules.director, com.unity.modules.imageconversion, com.unity.modules.imgui (+29 more)

### Community 8 - "dependencies"
Cohesion: 0.14
Nodes (15): dependencies, depth, source, version, dependencies, depth, source, version (+7 more)

### Community 9 - "com.unity.2d.tilemap"
Cohesion: 0.14
Nodes (15): dependencies, depth, dependencies, depth, source, url, version, source (+7 more)

### Community 10 - "PlayerHealth"
Cohesion: 0.09
Nodes (6): DamageVignette, HeartHUD, HealHeart, PlayerHealth, CurrentHealth, MaxHealth

### Community 11 - "com.unity.render-pipelines.core"
Cohesion: 0.12
Nodes (19): depth, source, version, dependencies, depth, source, version, dependencies (+11 more)

### Community 12 - "com.unity.modules.animation"
Cohesion: 0.33
Nodes (6): dependencies, depth, source, url, version, com.unity.2d.animation

### Community 13 - "com.unity.test-framework"
Cohesion: 0.20
Nodes (10): dependencies, depth, source, url, version, depth, source, version (+2 more)

### Community 14 - "Hugo — Übergabe Waffen ↔ Spieler"
Cohesion: 0.12
Nodes (13): Ablauf, Dash, Hugo — Übergabe Waffen ↔ Spieler, Kleine gemeinsame Schnittstelle, Prefab und Zielen, Vereinbarter Nahkampf — aktueller Umfang, Vorhandene Settings, Wer baut was? (+5 more)

### Community 15 - "Merlin – Flow, UI & Audio (Entwurf zur Durchsicht)"
Cohesion: 0.22
Nodes (6): Aktueller Button- und Anzeigeweg, Meine Zuständigkeit, Merlin – Flow, UI & Audio (Entwurf zur Durchsicht), Offene Anschlüsse und nächste Schritte, Technische Fundstellen, Dokumentation

### Community 16 - "StatModifiers"
Cohesion: 0.18
Nodes (4): Stat, MoveSpeed, Modifier, StatModifiers

### Community 18 - "Weapon"
Cohesion: 0.22
Nodes (6): Weapon, CurrentPhase, PhaseElapsed, PhaseProgress, Settings, WeaponAttackBehaviour

### Community 19 - "com.unity.modules.jsonserialize"
Cohesion: 0.20
Nodes (10): dependencies, depth, source, version, dependencies, depth, source, version (+2 more)

### Community 20 - "WeaponSystem/README.md"
Cohesion: 0.35
Nodes (3): Team folder structure, Systemdiagramme, WeaponSystem – Waffen und Progression

### Community 21 - "build_diagrams.py"
Cohesion: 0.24
Nodes (4): box(), decision(), edge(), text()

### Community 22 - "com.unity.modules.physics2d"
Cohesion: 0.17
Nodes (12): dependencies, depth, source, url, version, dependencies, depth, source (+4 more)

### Community 23 - "dependencies"
Cohesion: 0.18
Nodes (11): dependencies, depth, source, version, dependencies, depth, source, url (+3 more)

### Community 24 - "com.unity.collections"
Cohesion: 0.33
Nodes (6): dependencies, depth, source, url, version, com.unity.collections

### Community 25 - "com.unity.modules.uielements"
Cohesion: 0.22
Nodes (9): depth, source, version, dependencies, depth, source, version, com.unity.modules.uielements (+1 more)

### Community 26 - "com.unity.modules.imageconversion"
Cohesion: 0.17
Nodes (12): dependencies, depth, source, url, version, dependencies, depth, source (+4 more)

### Community 27 - "Erklärung zur KI-Nutzung"
Cohesion: 0.20
Nodes (9): Angaben zum Projekt, Eigene Leistung, Einen Merge-Konflikt lösen, Erklärung, Erklärung zur KI-Nutzung, Fehlermeldungen verstehen, Syntax und Konzepte erklären lassen, Verwendetes KI-Werkzeug (+1 more)

### Community 28 - "Impfany rule-set and overview"
Cohesion: 0.25
Nodes (8): Arena:, Enemy's:, Impfany rule-set and overview, Items:, Other Information, Player:, Soul Lantern, Weapons:

### Community 29 - "com.unity.modules.accessibility"
Cohesion: 0.40
Nodes (5): dependencies, depth, source, version, com.unity.modules.accessibility

### Community 31 - "Jannis — Weapons & upgrades"
Cohesion: 0.18
Nodes (8): Building separately in Unity, How an attack works, How this connects to your work, Jannis — Weapons & upgrades, Planned weapon attributes, Reusable attack behaviours, Upgrades come next, WeaponSandboxTester

### Community 32 - "WeaponSettings"
Cohesion: 0.13
Nodes (14): WeaponPhaseSettings, Duration, LockAim, MovementSpeedMultiplier, WeaponSettings, Attack, AttackAngle, Charge (+6 more)

### Community 33 - "com.unity.modules.unitywebrequest"
Cohesion: 0.13
Nodes (15): dependencies, depth, source, version, dependencies, depth, source, version (+7 more)

### Community 34 - "Waffensystem – Systemdiagramme"
Cohesion: 0.25
Nodes (8): 01 · Aufrufweg – Vom Klick zum Lebenspunkte-Abzug, 02 · Zustände – Ein Aufruf, ein kompletter Ablauf, 03 · Schaden – Ein Gegner bekommt nur einen Treffer, 04 · Geometrie – Eine Form, zwei Verwendungen, 05 · Darstellung – Zielen, treffen, Trefferort zeigen, 06 · Unity & Zusammenarbeit – Zusammenbauen und unabhängig testen, Pflege, Waffensystem – Systemdiagramme

### Community 35 - "CameraZoom"
Cohesion: 0.07
Nodes (7): CollectCoin, ItemBuff, CameraFollow, CameraZoom, PlayerAttack, ShopCameraTrigger, ShopItemSpawner

### Community 36 - "Weapons & progression — gameplay decisions"
Cohesion: 0.25
Nodes (8): Agreed weapon behaviour, Cards — from the Overview, Current melee scope — agreed with Hugo, Input buffer and dash — agreed, Player/weapon integration — updated design, Proposed details, Souls and lantern — agreed, Weapons & progression — gameplay decisions

### Community 37 - "EnemyHealth"
Cohesion: 0.33
Nodes (5): EnemyHealth, IsDead, IEnemyDamageable, WeaponDamageDummy, WeaponHit

### Community 38 - "Erklärung"
Cohesion: 0.11
Nodes (18): 1. Feedback, 2. Feedback Loops, 3. Motivation, 4. Reward-Mechaniken: 12 Motivationseffekte in 4 Gruppen, Die 4 Linsen zur Klassifikation von Feedback, EE6 – Feedback & Reward Systems, Effekt-Übersicht (Folie 33), Erklärung (+10 more)

### Community 39 - "com.unity.inputsystem"
Cohesion: 0.33
Nodes (6): dependencies, depth, source, url, version, com.unity.inputsystem

### Community 40 - "Teil 2: Kontrollierte Experimente"
Cohesion: 0.11
Nodes (17): Ablauf eines Experiments (Folie 46), Arten von Evaluation, Die „Subs“ der Game Experience, EE2 – Game Experience & kontrollierte Experimente, Game Experience messen: GEQ und PXI, Gütekriterien, Hypothesen, Korrelation, Kausalität, Störfaktoren (+9 more)

### Community 41 - "EnemyMovement"
Cohesion: 0.15
Nodes (3): AttackPlayer, EnemyMovement, IsStunned

### Community 42 - "com.unity.modules.androidjni"
Cohesion: 0.40
Nodes (5): dependencies, depth, source, version, com.unity.modules.androidjni

### Community 43 - "com.unity.collab-proxy"
Cohesion: 0.33
Nodes (6): dependencies, depth, source, url, version, com.unity.collab-proxy

### Community 44 - "com.unity.ide.rider"
Cohesion: 0.33
Nodes (6): dependencies, depth, source, url, version, com.unity.ide.rider

### Community 45 - "Erklärung"
Cohesion: 0.11
Nodes (17): Balken mit Fehlerbalken, Boxplot (Box-Whisker-Plot), Deskriptive Statistik vs. Inferenzstatistik, EE3 – Game User Data Analysis (deskriptive Statistik), Erklärung, Histogramm und Verteilungsformen, Häufigkeiten, Lagemaße (Maße der zentralen Tendenz) (+9 more)

### Community 46 - "EE5 – Decision Walkthrough (Impfany)"
Cohesion: 0.12
Nodes (14): Aufgaben (Folientext), EE5 – Decision Walkthrough and Information Balancing, EE5 – Decision Walkthrough (Impfany), Für die Folie (ganz zum Schluss), Heal-Room, Kampf, Schritt 1: Durchspielen im Kopf, Schritt 2: Wie viel muss ich nachdenken? (+6 more)

### Community 47 - "EnemyHitFlash"
Cohesion: 0.11
Nodes (5): dropCoin, EnemyHitFlash, HeartLightPulse, PlayerAnimator, WeaponAim

### Community 48 - "Erklärung"
Cohesion: 0.12
Nodes (15): Die Methoden im Überblick, EE1 – Game User Research & Methoden der Evaluation, Erklärung, Game User Research und Game Experience, ISONORM 9241/110-S (Prümper), NASA-TLX (Task Load Index, 1988), Prüfungsfallen, Quizfragen mit Musterantworten (+7 more)

### Community 49 - "com.unity.modules.imgui"
Cohesion: 0.12
Nodes (17): dependencies, depth, source, version, dependencies, depth, source, version (+9 more)

### Community 51 - "com.unity.mathematics"
Cohesion: 0.17
Nodes (13): dependencies, depth, source, url, version, dependencies, dependencies, depth (+5 more)

### Community 52 - "dependencies"
Cohesion: 0.18
Nodes (11): dependencies, depth, source, url, version, dependencies, depth, source (+3 more)

### Community 53 - "com.unity.modules.ai"
Cohesion: 0.40
Nodes (5): dependencies, depth, source, version, com.unity.modules.ai

### Community 54 - "com.unity.modules.physics"
Cohesion: 0.05
Nodes (45): dependencies, depth, source, version, dependencies, depth, source, version (+37 more)

### Community 55 - "com.unity.modules.umbra"
Cohesion: 0.40
Nodes (5): dependencies, depth, source, version, com.unity.modules.umbra

### Community 56 - "Next implementation — weapon-owned phases"
Cohesion: 0.33
Nodes (6): Build in small steps, Documentation entry point, Next implementation — weapon-owned phases, Resume checkpoint — 13 November 2026, Saved work we keep, What we are building

### Community 57 - "Erklärung"
Cohesion: 0.12
Nodes (15): Decision Pacing – Abwechslung über die Zeit, Decision Scope – wie viel Nachdenken eine Entscheidung braucht, EE5 – Entscheidungen & Information Balancing, Emotionen durch Ereignisse vs. durch Entscheidungen, Erklärung, Gameplay vs. Storytelling, Impfany-Beispiele für den Decision Walkthrough, Information Balancing (+7 more)

### Community 58 - "dependencies"
Cohesion: 0.11
Nodes (21): dependencies, depth, source, version, dependencies, depth, source, version (+13 more)

### Community 59 - "Erklärung"
Cohesion: 0.13
Nodes (14): 1. Normans Interaktionsmodell (Seven Stages of Action), 2. Informationsverarbeitung nach Zühlke, 3. Shneidermans 8 goldene Regeln (auswendig lernen!), 4a. Reale vs. virtuelle Sinne (Quizfrage!), 4b. Gestaltgesetze, 4c. Styleguides, 5. Mentale Modelle, Die zwei Gulfs (Klüfte) (+6 more)

### Community 60 - "WalletTextPresenter"
Cohesion: 0.14
Nodes (8): Direkte Code-Unterstützung, KI-Nutzung – Merlin (Impfany), Mein Arbeitsablauf, Verwendetes Tool, CoinMagnet, WalletTextPresenter, TargetText, PlayerWallet

### Community 61 - "ItemDebugPanel"
Cohesion: 0.16
Nodes (3): ItemDebugPanel, IModifiable, PlayerMovement

### Community 64 - "NumericTextPresenter"
Cohesion: 0.19
Nodes (4): NumericTextPresenter, TargetText, BigLevelTextPresenter, TargetText

### Community 65 - "com.unity.modules.audio"
Cohesion: 0.13
Nodes (16): dependencies, depth, source, version, dependencies, depth, source, version (+8 more)

### Community 66 - "WeaponPhase"
Cohesion: 0.15
Nodes (7): WeaponPhase, Attack, Charge, Idle, Recover, WeaponVisual, Weapon

### Community 67 - "Impfany · Lerngraph für Experience Engineering"
Cohesion: 0.33
Nodes (6): Der kürzeste Lernweg, Impfany · Lerngraph für Experience Engineering, Quizwissen mit wenig Doppelarbeit festigen, So bearbeitet ihr den Graphen im Team, Was am Ende abgegeben wird, Was habt ihr schon, was fehlt?

### Community 71 - "com.unity.searcher"
Cohesion: 0.33
Nodes (6): dependencies, depth, source, url, version, com.unity.searcher

### Community 72 - "EE7 – Evaluate resulting prototype 2 in a user study and reflect on your work"
Cohesion: 0.15
Nodes (13): Aufgaben (Folientext, aktuelle Fassung), Auswertungsregel (geändert am 30.11.2026), EE7 – Evaluate resulting prototype 2 in a user study and reflect on your work, Explorativ (ohne feste Richtung, nur beschreiben), Haupthypothesen (gerichtet, B > A), Hypothesen T2 (Vorschlag auf Basis der Commits, im Team bestätigen), Messbarkeit und Grenzen (für die Diskussion), Reflexion (Teil der Abgabe) (+5 more)

### Community 76 - "Erklärung"
Cohesion: 0.15
Nodes (12): Der Zusammenhang: Usability ist ein Teil der UX, EE0 – HCI, Usability, User Experience, ISO 9241-210, Erklärung, Human-Computer Interaction (HCI), Human-/User-Centered Design (HCD/UCD) und ISO 9241-210, Prüfungsfallen, Quizfragen mit Musterantworten, Usability (Gebrauchstauglichkeit) (+4 more)

### Community 78 - "Quizfragen EE0–EE6 (Prüfungsvorbereitung)"
Cohesion: 0.17
Nodes (10): Abgabe-Checkliste Experience Engineering, Präsentation (20–25 Min + 15–20 Min Fragen), Upload (Sciebo, Ordner via Mattermost), EE0 & EE1 – HCI, Usability, Methoden, EE2 – Game Experience, Experimente, EE3 – Datenanalyse, EE4 – Understanding the User, EE5 – Decisions & Information Balancing (+2 more)

### Community 79 - "Aufgaben (Folientext)"
Cohesion: 0.17
Nodes (10): Aufgaben (Folientext), Conduct, Create a survey, Create an experimental design, consent form, acknowledgement for taking photos etc., Dateien, EE2 – Plan and conduct a Player Experience Evaluation with a Controlled Experiment, Noch offen / Aufräumen, EE2 – Testdurchführung T1 (+2 more)

### Community 82 - "Aufgaben (Folientext)"
Cohesion: 0.29
Nodes (7): Ablage, Aufgaben (Folientext), Develop at least 3 open questions, Develop relevant hypotheses concerning usability and user experience (1 for each), EE1 – Create Open Questions concerning your Game, Observation, Was schon vorliegt

### Community 86 - "com.unity.ext.nunit"
Cohesion: 0.33
Nodes (6): dependencies, depth, source, version, dependencies, com.unity.ext.nunit

### Community 87 - "com.unity.nuget.mono-cecil"
Cohesion: 0.33
Nodes (6): dependencies, depth, source, url, version, com.unity.nuget.mono-cecil

### Community 88 - "com.unity.test-framework.performance"
Cohesion: 0.33
Nodes (6): dependencies, depth, source, url, version, com.unity.test-framework.performance

### Community 90 - "com.unity.modules.wind"
Cohesion: 0.40
Nodes (5): dependencies, depth, source, version, com.unity.modules.wind

### Community 91 - "com.unity.timeline"
Cohesion: 0.40
Nodes (5): depth, source, url, version, com.unity.timeline

### Community 92 - "EE4 – Analyze and Optimize your Interface"
Cohesion: 0.40
Nodes (5): Aufgaben (Folientext), EE4 – Analyze and Optimize your Interface, Kandidaten aus der Git-Historie (noch nicht als EE4 begründet), Quiz zu EE4, Shneiderman-Checkliste (je ein Impfany-Beispiel)

### Community 93 - "Lernskript Experience Engineering – Übersicht & Lernplan"
Cohesion: 0.40
Nodes (5): Bewertung in einem Satz, Die Dateien, Lernplan bis zur Präsentation (Do 03.12.), Lernskript Experience Engineering – Übersicht & Lernplan, Wie die Themen zusammenhängen

### Community 94 - "Vorlesungen – Experience Engineering (DT2, WS26, Prof. Dr. Jonas Schild)"
Cohesion: 0.40
Nodes (5): Hinweise für Agenten, Status (Stand 30.11.2026), Struktur, Vollständigkeit der Vorlesungen, Vorlesungen – Experience Engineering (DT2, WS26, Prof. Dr. Jonas Schild)

### Community 96 - "EE3 – Finalize Experiment and Analyze, interpret and discuss user data"
Cohesion: 0.50
Nodes (4): Aufgaben (Folientext), Dateien, EE3 – Finalize Experiment and Analyze, interpret and discuss user data, Noch offen für die Präsentation

### Community 97 - "EE6 – Feedback Systems"
Cohesion: 0.50
Nodes (3): Aufgaben (Folientext), EE6 – Feedback Systems, Feedback-Elemente im Spiel (Kandidaten für die Vier-Linsen-Tabelle)

## Knowledge Gaps
- **133 isolated node(s):** `IsDead`, `IsStunned`, `IsInShop`, `WaitingForShop`, `CurrentLevel` (+128 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 725 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **21 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `dependencies` connect `dependencies` to `com.unity.2d.common`, `com.unity.2d.sprite`, `packages-lock.json`, `dependencies`, `com.unity.2d.tilemap`, `com.unity.render-pipelines.core`, `com.unity.modules.animation`, `com.unity.test-framework`, `com.unity.modules.jsonserialize`, `com.unity.modules.physics2d`, `dependencies`, `com.unity.collections`, `com.unity.modules.uielements`, `com.unity.modules.imageconversion`, `com.unity.modules.accessibility`, `com.unity.modules.unitywebrequest`, `com.unity.inputsystem`, `com.unity.modules.androidjni`, `com.unity.collab-proxy`, `com.unity.ide.rider`, `com.unity.modules.imgui`, `com.unity.mathematics`, `dependencies`, `com.unity.modules.ai`, `com.unity.modules.physics`, `com.unity.modules.umbra`, `com.unity.modules.audio`, `com.unity.searcher`, `com.unity.ext.nunit`, `com.unity.nuget.mono-cecil`, `com.unity.test-framework.performance`, `com.unity.modules.wind`, `com.unity.timeline`?**
  _High betweenness centrality (0.090) - this node is a cross-community bridge._
- **What connects `IsDead`, `IsStunned`, `IsInShop` to the rest of the system?**
  _133 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `unityengine` be split into smaller, more focused modules?**
  _Cohesion score 0.1140819964349376 - nodes in this community are weakly interconnected._
- **Why does `GameFlow` connect `GameFlow` to `unityengine`, `NumericTextPresenter`, `CameraZoom`, `BigCompletionTextPresenter`, `PlayerHealth`, `EnemyHitFlash`, `EnemyTracker`, `LevelTextPresenter`, `WaveTextPresenter`, `ItemDebugPanel`, `EnemyTracker`?**
  _High betweenness centrality (0.032) - this node is a cross-community bridge._
- **Should `manifest.json` be split into smaller, more focused modules?**
  _Cohesion score 0.037037037037037035 - nodes in this community are weakly interconnected._
- **Why does `Weapon` connect `Weapon` to `unityengine`, `WeaponSettings`, `WeaponPhase`, `CameraZoom`, `Weapons & progression — gameplay decisions`, `Hugo — Übergabe Waffen ↔ Spieler`, `EnemyHitFlash`, `MeleeConeIndicator`, `Next implementation — weapon-owned phases`, `Jannis — Weapons & upgrades`?**
  _High betweenness centrality (0.023) - this node is a cross-community bridge._
- **Should `dependencies` be split into smaller, more focused modules?**
  _Cohesion score 0.037037037037037035 - nodes in this community are weakly interconnected._