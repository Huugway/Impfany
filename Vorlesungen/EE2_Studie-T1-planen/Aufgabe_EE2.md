# EE2 – Plan and conduct a Player Experience Evaluation with a Controlled Experiment

**Quelle:** `EE_WS26_02_Evaluating Experiences.pdf`, Folie 42 (wiederholt in EE_WS26_03, Folie 2) · Screenshot: [Aufgabe_EE2.png](Aufgabe_EE2.png)
**Status:** 🟡 fast fertig. Planung und Formulare liegen vor, es fehlen nur noch Lücken im Studiendesign und ein Nachweis, wer wie viele Personen getestet hat.

Plan and implement an evaluation with a quantitative questionnaire (optional: combine with observation, metrics).

## Aufgaben (Folientext)

### Create a survey
- [x] Create a group account at soscisurvey.de/academic → Projekt `www.soscisurvey.de/impfany-ee2/`
- [x] Construct a questionnaire from templates (SUS, PXI). Verwendet wurde **PXI** (+ Enjoyment), SUS nicht.
- [x] Basic structure with greeting and thanks, collecting demographic data (Altersgruppe, Actionspiel-Erfahrung)

### Create an experimental design, consent form, acknowledgement for taking photos etc.
- [x] Hypothesis: H₁ *Ease of Control* > 0, H₀ ≤ 0 → [EE2-Studiendesign.docx](EE2-Studiendesign.docx)
- [x] No comparison, no between/within design (eine Bedingung)
- [x] How many participants (≥ 2 pro Teammitglied → ≥ 8)
- [x] Task, measures, variables, plan, procedures (Ablauf 3 + 10 + 5 + 2 Min.)
- [x] Consent form → [EE2-Einwilligung-Teilnahme.docx](EE2-Einwilligung-Teilnahme.docx)
- [x] Photo consent → [EE2-Einwilligung-Fotoaufnahmen.docx](EE2-Einwilligung-Fotoaufnahmen.docx)

### Conduct
- [x] Experiment durchgeführt: 12 Interviews, 10 vollständig (siehe EE3)
- [ ] **Nachweisen**, dass *jedes* Teammitglied ≥ 2 Personen getestet hat (Jannis, Hugo, Merlin, Maxim). Aus den anonymen Daten nicht ersichtlich.

## Noch offen / Aufräumen
- [x] Lücken im Studiendesign füllen: *Build oder Commit* = `ImpfanyBetaBuild1`, *Testgerät und Startszene* = Windows-Laptops mit Tastatur und Maus, Build startet in `SampleScene`
- [ ] Lücken in den Einwilligungen füllen: verantwortliche Stelle, Speicherort, Löschfrist
- [x] Für die Abgabe den **tatsächlich eingesetzten** SoSci-Fragebogen als XML exportieren (`EE26_group6_sosci.xml`). Die Datei in `Kursmaterial/` ist nur die Kursvorlage. Exportiert: [SoSci/EE26_group6_sosci.xml](SoSci/EE26_group6_sosci.xml), bereits mit Gruppennummer 6 benannt.
- [ ] Studiendesign + Einwilligungen als PDF für die Abgabe exportieren

## Dateien
| Datei | Was |
|---|---|
| `EE2-Studiendesign.docx` | Forschungsfrage, Hypothese, Ablauf, Auswertungsplan |
| `EE2-Einwilligung-*.docx` | Einwilligungsvorlagen Teilnahme + Fotos |
| `SoSci/EE26_group6_sosci.xml` | Eigenes SoSci-Projekt (30.11.2026): Fragen + Fragebögen `base` (T1) und `base01` (T2), ohne Antworten |
| `Kursmaterial/package_PXI_2026-11-17_komplett.xml` | PXI-Fragenpaket vom Dozenten (SoSci-Import) |
| `Kursmaterial/material_eval.zip` | Kursmaterial: Ablaufbeispiele, Einwilligungen, SUS, UEQ, Fragebogenbeispiel |

Unterschriebene Einwilligungen gehören **nicht** ins Repo.
