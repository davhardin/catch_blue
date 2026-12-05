# Question Bank Tracker

Last updated: 2026-12-05 — **development_and_inheritance imported** through
the agent pipeline, the last Vol. 2 topic. David approved the final set
2026-12-05 with changes: R #9, #6, #58 and #51 removed; R #19 keeps
"pluripotent"; R #68 keys OpenStax's "lightening"; R #71 (crowning, not an
OpenStax term) replaced by an OpenStax episiotomy item (N #20, `-015`); R #84
kept as written. 90 questions, `bio-anat-25-001`–`-090`. Registered in
`SUBJECT_TOPIC_ORDERS` and the scroll-bar test at David's request (loose end
53); the suite was not rerun after registration.
Final set, decision log and approval request are in
`question_sources/Claude_C_Final_Review/` (local only). Bank total now 3,168.
Previous status, 2026-12-05 — **reproductive_system imported** through the agent
pipeline. David approved the final set 2026-12-05 with changes: M #25, #26,
#36, #52 and #56 removed (content OpenStax does not cover); F #55, #41 and #59
follow OpenStax; F #18 and #21 say "tertiary follicle"; F #52 keys "vaginal
fornix". 113 questions, `bio-anat-24-001`–`-113`. Registered in
`SUBJECT_TOPIC_ORDERS` and the scroll-bar test at David's request (loose end
46); the suite was not rerun after registration.
Final set, decision log and approval request are in
`question_sources/Claude_C_Final_Review/` (local only). Bank total now 3,078.
Previous status, 2026-11-26 — **fluids_and_acid-bases imported** through the agent
pipeline. David approved the final set 2026-11-26 with one change (F&E #59 now
keys calcium; phosphate stays in the stem as context); 93 questions,
`bio-anat-23-001`–`-093`. Claude C shortened one label to fit a 9×9 cell
("Solute Concentrations" → "Solute Concentration"; loose end 39). Registered in
`SUBJECT_TOPIC_ORDERS` and the scroll-bar test at David's request; suite 559
green.
Final set, decision log and approval request are in
`question_sources/Claude_C_Final_Review/` (local only). Bank total now 2,965.
Previous status, 2026-11-26 — **urinary_system imported** through the agent
pipeline. David approved the final set 2026-11-26 with two changes (#147,
#149 and #162 removed after his Martini check; New #10 kept as Claude B wrote
it); 141 questions, `bio-anat-22-001`–`-141`. Registered in
`SUBJECT_TOPIC_ORDERS` and the scroll-bar test at David's request; suite 559
green. Final set, decision log and approval request are in
`question_sources/Claude_C_Final_Review/` (local only). Bank total now 2,872.
Previous status, 2026-11-25 — **metabolism imported** through the new agent
pipeline (Claude A builds → Claude B reviews + two blind tests → Claude C
finalizes; briefs in `question_sources/agent_briefs/`). David approved the
final set 2026-11-25 with four changes; 128 questions, `bio-anat-21-001`–`-128`.
The final set, decision log and approval request are in
`question_sources/Claude_C_Final_Review/` (local only). Bank total now 2,731.
Previous status, 2026-09-19 — **question-bank work ON HOLD** (David, 2026-09-19:
the bank is enough for A&P 1 and carries the A&P 2 students a few weeks;
the rewrite queues, the loose ends below, and the five unvetted Vol. 2
topics resume when it is needed). Tier counts added to the topic table.
Previous status, 2026-09-14 (Anson Vol. 2 import IN PROGRESS — blood, heart,
blood_vessels, lymphatic_and_immune_system, respiratory_system, and
digestive_system vetted and imported, 1,040 questions; metabolism onward
still awaiting David's vetting pass. Difficulty grading 1–3 done for the
whole bank (M7.e, 2026-09-14). Quality review of the six Vol. 2 banks added
to `data/questions/flagged_questions.md` 2026-09-14.
Vol. 1 import complete since 2026-09-01; zero placeholder questions).

What this file tracks: which subtopics exist per topic, which sources have
been reviewed for which topics, and which sources are still untouched — so
nothing falls through the cracks between machines. This file lives at the
repo root **on purpose**: `question_sources/` is gitignored, so the audit and
vetting files there (`question_recommendations.md`, `Anson Vol.1 Final
Questions.md`, `Anson Vol.1 - unreviewed.md`, and the Vol. 2 set:
`question_recommendations_part2.md`, `Anson Vol.2 Final Questions.md`,
`anson_import2.py`) do **not** sync via git — this tracker does.

## Sources

| Source | License | Status |
|---|---|---|
| Anson *3600+ Review Questions*, Vol. 1 (5th ed.) | CC BY-SA 3.0 | **Import complete.** All 1,870 questions audited (2026-08-31) → David vetted all 14 topics → 1,595 imported 2026-09-01. Remaining: the 177-question edit pile in `Anson Vol.1 - unreviewed.md` (David's rewrites). |
| Anson *3600+ Review Questions*, Vol. 2 (3rd ed.) | CC BY-SA 3.0 | **Import complete** (2026-12-05). All 1,884 questions audited (2026-09-08) → `question_recommendations_part2.md` (1,594 REC / 273 EDIT / 17 NO). David has vetted 6 of 11 topics (blood → digestive_system) in `Anson Vol.2 Final Questions.md` → 1,040 imported (656 on 2026-09-09, +155 respiratory_system on 2026-09-11, +229 digestive_system on 2026-09-14) via `anson_import2.py`. **+128 metabolism on 2026-11-25, +141 urinary_system and +93 fluids_and_acid-bases on 2026-11-26, +113 reproductive_system and +90 development_and_inheritance on 2026-12-05, all via the agent pipeline** (not `anson_import2.py`; the pipeline reviews the audit's Recommended-with-Edits entries itself, so none of these topics adds to the edit pile). 1,605 imported in all (1,593 after the 2026-09-14 removals). All 11 topics are now imported. Edit pile for the 6 earlier topics: 145 entries (see loose ends). |
| OpenStax *A&P 2e* review questions (ch. 1–4+) | CC BY-NC-SA 4.0 | **Not started.** Maps section-for-section onto existing subtopics. Educator account (free instructor test bank) not yet applied for. |
| OpenStax *A&P 2e* critical-thinking questions | CC BY-NC-SA 4.0 | **Not started.** Raw material for the difficulty-3 tier; needs MCQ-ification. |
| OER Commons question banks (OpenStax-aligned) | varies per item | **Not started.** Needs a free account; check each item's license. |
| VTCSOM *Human Anatomy Self-Assessment* | CC BY 4.0 | **Not started.** Med-school level — difficulty-3 well for skeletal/muscular/nervous. |
| Kenhub, GetBodySmart, freeanatomyquiz.com, Martini 12e | copyrighted | Inspiration/coverage-checklists only — never transcribe. |

## Topic status

Subtopic layout = the post-vetting plan from `Anson Vol.1 Final Questions.md`
(topics 01–14) and `Anson Vol.2 Final Questions.md` (topics 15+).
"Anson vetted" = David's manual pass over the audit recommendations.
Every question now carries a graded `difficulty` (1–3) — the M7.e pass,
2026-09-14, using the depth / terminology / distractor-plausibility rubric;
digestive_system was graded on import the same day.
Seven questions carry `"shuffle": false` (two-choice items): `bio-anat-06-229`,
`bio-anat-14-067`, and from Vol. 2 `bio-anat-16-003`, `-004`, `-005`, `-010`,
`-068` (heart — systole/diastole pairs and one "overlap is greater/less").
urinary_system adds four more (`bio-anat-22-019`, `-032`, `-044`, `-052`:
cortex | medulla, visceral | parietal, apical | basolateral, afferent |
efferent), each listed in natural order with the key second.

Id prefixes continue the Vol. 1 numbering in topic-plan order: 15 blood,
16 heart, 17 blood_vessels, 18 lymphatic_and_immune_system, 19
respiratory_system, 20 digestive_system, 21 metabolism, 22 urinary_system, 23
fluids_and_acid-bases, 24 reproductive_system, 25 development_and_inheritance
(the last Vol. 2 topic).

| Topic | Qs | Tiers 1 / 2 / 3 | Subtopics (imported count) | Anson vetted |
|---|---|---|---|---|
| anatomical_language | 134 | 99 / 34 / 1 | Anatomical Directions (26), Anatomy vs Physiology (8), Body Cavities (14), Body Regions (49), Homeostasis (13), Levels of Organization (26) | ✅ |
| chemical_foundations | 65 | 51 / 14 / 0 | Atoms, Elements, and Compounds (15), Chemical Bonds (4), Chemical Reactions (11), Macromolecules (27), pH and Body Fluids (9) | ✅ |
| cells | 75 | 52 / 22 / 1 | Cellular Transport (12), DNA, Transcription and Translation (13), Cell Membrane (11), Organelles (28), The Cell Cycle (11) | ✅ |
| tissues | 75 | 42 / 33 / 0 | Aging: Tissues (2), Connective Tissue (38), Epithelial Tissue (28), Muscle and Nervous Tissue (8) | ✅ |
| integumentary_system | 70 | 48 / 20 / 2 | Aging: Integumentary System (2), Dermis and Hypodermis (8), Epidermis (21), Hair and Nails (14), Integumentary Damage / Repair (14), Sweat Glands (12) | ✅ |
| skeletal_system | 332 | 135 / 165 / 32 | Aging: Skeletal System (5), Appendicular Skeleton (82), Axial Skeleton (104), Bone Cell Types (6), Bone Classification (27), Bone Development and Growth (17), Bone Fractures (7), Joints (87) | ✅ |
| muscular_system | 231 | 114 / 98 / 19 | Appendicular Muscles (56), Axial Muscles (49), Cardiac and Smooth Muscle (18), Neuromuscular Junction, EC Coupling, and Cross-Bridge Cycling (19), Muscle Energy & Recovery (23), Muscle Functions (30), Skeletal Muscle Structure (39) | ✅ |
| nervous_system *(was nervous_tissue)* | 111 | 54 / 50 / 7 | Action Potential (26), Divisions of the Nervous System (14), Membrane Potential (12), Neural Cells (28), Synaptic Transmission (32) | ✅ |
| spinal_cord | 67 | 25 / 34 / 8 | Spinal Cord Structure (23), Spinal Nerves (36), Spinal Reflexes (8) | ✅ |
| brain | 110 | 56 / 44 / 10 | Brain Protection (11), Brain Stem (18), Brain Development (7), Cerebellum (4), Cerebral Cortex (50), Cerebrospinal Fluid (7), Diencephalon (9), Limbic System (5) | ✅ |
| sensory_pathways_and_somatic_nervous_system | 39 | 21 / 16 / 2 | Afferent Division (13), Efferent Division (8), Sensory Receptors (18) | ✅ |
| autonomic_nervous_system | 49 | 16 / 27 / 6 | Aging: ANS (2), Autonomic Nervous System (18), Divisions of the Autonomic Nervous System (33) | ✅ |
| special_senses | 129 | 64 / 54 / 11 | Equilibrium and Hearing (45), Eye Structures (31), Gustation and Olfaction (14), Visual System (41) | ✅ |
| endocrine_system | 88 | 33 / 48 / 7 | Adrenal Glands (15), Cell Signaling (11), Disease: Diabetes Mellitus (5), Endocrine Regulation (21), Pancreas (13), Parathyroid Glands (3), Secondary Endocrine Organs (7), Thyroid Gland (13) | ✅ |
| blood | 106 | 61 / 40 / 5 | Blood Composition (23), Blood Types (4), Hemostasis (32), Red Blood Cells (24), White Blood Cells (23) | ✅ Vol. 2 |
| heart | 172 | 70 / 79 / 23 | Cardiac Cycle (20), Cardiac Electrophysiology (37), Cardiac Output (42), Heart Anatomy (73) | ✅ Vol. 2 |
| blood_vessels | 202 | 58 / 111 / 33 | Aging: Cardiovascular System (1), Arteries and Veins (53), Blood Pressure & Resistance (42), Fetal Cardiovascular System (6), Pulmonary & Systemic Circuits (67), Regulating Blood Flow (39) | ✅ Vol. 2 |
| lymphatic_and_immune_system | 168 | 79 / 68 / 21 | Adaptive Immunity (75), Aging: Immune System (2), Immune Disorders (8), Innate Immunity (21), Innate vs Adaptive Immunity (2), Lymphatic System Anatomy (62) | ✅ Vol. 2 |
| respiratory_system | 152 | 73 / 69 / 10 | Aging: Respiratory System (2), Gas Exchange (16), Gas Transport (21), Lower Respiratory System (26), Regulation of Breathing (31), The Lungs (47), Upper Respiratory System (12) | ✅ Vol. 2 |
| digestive_system | 228 | 93 / 107 / 28 | Accessory Digestive Organs (51), Chemical Digestion (17), Digestive System Functions (36), Large Intestine (18), Oral Cavity (22), Pharynx and Esophagus (15), Small Intestine (30), Stomach (40) | ✅ Vol. 2 |
| metabolism | 128 | 91 / 33 / 4 | Absorptive vs Postabsorptive States (6), Carbohydrate Metabolism (26), Catabolism vs Anabolism (4), Lipid Metabolism (19), Metabolic Rate (14), Nutrition & Normal Functioning (44), Protein Metabolism (15) | ✅ Vol. 2 (agent pipeline, approved 2026-11-25) |
| urinary_system | 141 | 106 / 33 / 2 | Aging: Urinary System (4), Kidney Anatomy (36), Renal Physiology (68), Urinary Reflexes (9), Urinary System Function (24) | ✅ Vol. 2 (agent pipeline, approved 2026-11-26) |
| fluids_and_acid-bases | 93 | 54 / 36 / 3 | Acid-Base Balance (25), Aging: Fluids & Electrolytes (4), Disorders of Acid-Base Balance (18), Electrolyte Balance (21), Fluid Homeostasis (19), Solute Concentration (6) | ✅ Vol. 2 (agent pipeline, approved 2026-11-26) |
| reproductive_system | 113 | 100 / 10 / 3 | Aging: Reproductive System (4), ANS & Reproduction (3), Oogenesis (12), Reproductive Hormones (21), Reproductive Structures (53), Sperm (20) | ✅ Vol. 2 (agent pipeline, approved 2026-12-05) |
| development_and_inheritance | 90 | 73 / 15 / 2 | Childbirth (16), Fertilization (7), Genetics & Inheritance (12), Gestation (22), Postnatal Development (14), Prenatal Development (19) | ✅ Vol. 2 (agent pipeline, approved 2026-12-05) |

**Bank total as of 2026-12-05: 3,168 questions** (1,575 Vol. 1 after
removals + 1,593 Vol. 2: 1,028 after the 2026-09-14 quality pass removed 12,
plus 128 metabolism, 141 urinary_system, 93 fluids_and_acid-bases, 113
reproductive_system and 90 development_and_inheritance). Tiers across the
bank: 1,668 / 1,260 / 240.

**Tier thinness (M7.e success check):** every topic has tier-1 and tier-2
questions. `chemical_foundations` and `tissues` have **no tier-3**
question — Anson's items there are recall and application only, and
nothing in the playtest notes rose to analysis. The OpenStax
critical-thinking questions are the named well for both; until then the
distance policy falls back 3 → 2 silently on those topics, by design.

**Removed during playtesting:** questions pulled from the bank after they
bit in play live in `data/questions/removed_questions.md`, verbatim, with
their ids — so a rewrite can restore one under the same id. That file is
committed and is the single list; the M6.e playtest log in
`milestones/m6.md` records *why* each was pulled. As of 2026-09-07 it holds
`bio-anat-14-084` (Thyroid Gland — the "unlike the other two, calcitonin"
prompt), which is why endocrine_system reads 88 above.

**Thin subtopics — come back later** *(accepted as-is 2026-09-01)*: three
Aging subtopics sit at 2 questions, below the M5 ≥3 baseline, by decision:
`Aging: Tissues` (6 rewrite candidates waiting in the edit pile),
`Aging: Integumentary System` (1 candidate in the pile), and `Aging: ANS`
(Anson is exhausted — needs an original question or a merge). Top them up
when working the edit pile or importing the next source. Vol. 2 adds three
more thin ones *(accepted 2026-09-09, same reasoning)*: `Aging:
Cardiovascular System` (1 — Blood Vessels #160 is the only item the audit
filed there), `Aging: Immune System` (2), and `Innate vs Adaptive Immunity`
(2).

## Scaffold subtopics removed in the rewrite

Dropped (no home in the new plan — re-add if a future source fills them):

- cells: Abnormal Cell Behavior: Cancer
- tissues: Tissue Types, Connective Tissue: Blood & Lymph, Tissue Injury, Abnormal Tissue Behavior: Cancer
- integumentary_system: Skin Functions: Sunlight
- skeletal_system: Skeletal System Functions *(deleted by David)*, Bone Physiology: Calcium Homeostasis
- muscular_system: Fascicle Arrangement *(deleted by David)*
- spinal_cord: Interneurons
- brain: Cranial Reflexes
- sensory_pathways_and_somatic_nervous_system: Sensory vs Motor *(removed by David)*
- autonomic_nervous_system: Higher-Order Cognitive Processes
- endocrine_system: 2nd Messenger Systems, Pineal Gland, Hormone Coordination /
  Physiology, General Adaptation Syndrome (all placeholder-only); Homeostasis:
  Endocrine Regulation + Hypothalamus + Pituitary Gland merged into
  "Endocrine Regulation"
- **Vol. 2 (2026-09-09):** blood: Platelets *(dissolved by David — #77/#78 →
  Hemostasis, #79–81 → Blood Composition)*; blood_vessels: Congenital Heart
  Problems *(merged into Fetal Cardiovascular System)*, Cardiovascular
  Response to Exercise *(no directive, no questions)*;
  lymphatic_and_immune_system: Regulation of Immunity *(no directive, no
  questions — the plan notes it as endocrine/nervous crossover)*;
  **2026-09-14:** digestive_system: Aging: Digestive System *(the audit filed
  no questions there — Anson has none; the topic ships 8 of the planned 9)*

Merges/renames all follow `Anson Vol.1 Final Questions.md` (e.g. Gustation +
Olfaction → "Gustation and Olfaction"; Neuroglial Cells + Neurons → "Neural
Cells"; the four macromolecule subtopics → "Macromolecules").

## Loose ends (need David's decision)

1. ~~**Code follow-up:** `game_setup.py` `SUBJECT_TOPIC_ORDERS` rename~~ —
   done 2026-09-01 (`nervous_tissue` → `nervous_system` in `game_setup.py`
   and `tests/test_game_setup.py`; menu order verified against the real bank).
2. **8 Keep-range collisions:** these sat inside Keep ranges but the audit had
   filed them under Recommended-with-Edits (7) or Not Recommended (1), so they
   were NOT imported — they're flagged with ⚠ in `Anson Vol.1 - unreviewed.md`:
   LoA #31, #125 (the Not-Rec one), #148; CBO #44; Tissues #80; AppSkel #47;
   AxSkel #3; SpecSenses #142.
3. **13 True/False sweeps:** per the Misc note, every Recommended T/F-prompt
   question went to the unreviewed file, including 5 that were in Keep/Move
   lists (AxSkel #113, #120; BST #1–3) and 8 that were in Skip lists — each
   tagged with where it stood, pull back any I misread.
4. **5 recommendations never mentioned in the vetting file** (not imported,
   not in the edit pile): BST #61 (Bone Cell Types — oversight? the Keep list
   was 33, 58–60), BST #66/#81/#90 (Calcium Homeostasis, subtopic dropped),
   Tissues #1 (Tissue Types, subtopic dropped).
5. **SS #140/#141 double-listed:** inside the Equilibrium & Hearing Keep range
   *and* explicitly in Visual System's list — imported under **Visual System**
   (explicit beats range); say the word to flip them.
6. **Placements I chose** (moves whose target subtopic wasn't specified):
   BST #4/#18/#19 → skeletal / Bone Development and Growth (cartilage growth);
   Tissues #42/#43 → endocrine / Cell Signaling (`bio-anat-14-025`/`-026`);
   Tissues #44/#45 → integumentary / Sweat Glands; Tissues #83 →
   integumentary / Epidermis; Prime Movers #1 → muscular / Muscle Functions
   (absorbed Muscle Fiber Types).
7. **Missing concepts** (David's note, Body Regions): organ positions in the
   9 abdominopelvic regions and 4 quadrants — no source questions yet.
8. ~~**Difficulty tiers:** everything imported at difficulty 1.~~ — DONE
   2026-09-14 (M7.e): every question graded 1–3; see the tier column above.
   The difficulty-3 tier (OpenStax critical thinking / VTCSOM) is still the
   thin one and still to come.

## Loose ends — Vol. 2 (need David's decision)

Items 1–9 came out of the 2026-09-09 import of the first four topics; items
10–13 from the 2026-09-11 respiratory_system import; items 14–20 from the
2026-09-14 digestive_system import; items 21–29 from the 2026-11-25 metabolism
import, items 30–37 from the 2026-11-26 urinary_system import, items
38–45 from the 2026-11-26 fluids_and_acid-bases import, items 46–52 from
the 2026-12-05 reproductive_system import and items 53–60 from the 2026-12-05
development_and_inheritance import (agent
pipeline, not `anson_import2.py`). `anson_import2.py` reproduces the run
(`--write` regenerates every listed JSON file from the audit + vetting file,
so fix things at the source and rerun). **Since 2026-09-14 pass
`--only=topic` with `--write`** — the other banks now carry hand-applied
difficulty grades that a full regeneration would reset to 1.

1. ~~**Display label needed (game code):** `Cardiac Electrophysiology`~~ —
   DONE by David: aliased to "Cardiac Conduction" in `SUBTOPIC_DISPLAY_NAMES`.
2. ~~**Topic menu order (game code)**~~ — DONE by David for the first four
   topics, with a guard test (`test_every_shipped_topic_has_a_configured_position`).
   See item 10 for respiratory_system.
3. **3 Keep-range collisions:** inside Keep ranges but audit-filed under
   Recommended-with-Edits, so NOT imported: Blood #30 and #33 (Red Blood
   Cells, range 20–42) and Blood #108 (Hemostasis, range 82–111). Rewrite
   from the edit pile, or say "import as audited".
4. **Heart #119 — Keep vs Skip:** inside Cardiac Output's Keep range 118–121
   *and* on its Skip line; the explicit Skip won, so it's out (the
   cardioinhibitory-center question — #118 covers the accelerator side).
5. **Heart #92 placed under Cardiac Output:** it sits inside Cardiac
   Electrophysiology's Keep range 85–100 but David lists it explicitly under
   Cardiac Output (where the audit filed it too) — explicit beats range, as
   with SS #140/#141 in Vol. 1. Correctness check requested: "motor nerve
   fibers innervating the heart … modify heart rate" — fine as written.
   Heart #137 ("second heart sound … semilunar valves shut") also checks out.
6. **Blood #66 grammar fix applied:** prompt now reads "Lymphocytes can be
   recognized by their nuclei, which are _____, and by their cytoplasm, of
   which there is _____." (`bio-anat-15-096`).
7. **Subtopic label `Arteries and Veins`:** the vetting file says "and"; the
   topic plan and the audit say "Arteries & Veins". Imported with the vetting
   file's spelling (it's the canonical layout, per Vol. 1) — flip it in
   `anson_import2.py` PLAN and rerun if "&" was intended.
8. **Edit pile, 89 entries** for the four topics: 2 David moved (Heart #149,
   #111) + 87 audit Recommended-with-Edits (blood 11, heart 27, blood_vessels
   23, lymphatic_and_immune_system 26). No `Anson Vol.2 - unreviewed.md` has
   been generated yet — they still live in `question_recommendations_part2.md`
   under "Recommended with Edits". Generate the file once the remaining seven
   topics are vetted so it's built once.
9. **Coverage was complete:** every Recommended entry the audit filed under
   the four topics had a Keep/Skip/Move directive — nothing fell through.
10. **Topic menu order (game code), respiratory_system:** the guard test in
    `tests/test_game_setup.py` now fails (1 failed / 478 passed) because
    `SUBJECT_TOPIC_ORDERS` in `game_setup.py` doesn't list
    `respiratory_system` yet. Append it after `lymphatic_and_immune_system`.
    No display alias needed — all seven subtopic labels pass the pixel-layout
    width checks as-is.
11. **Respiratory #134 audit typo fixed at the source:** the audit's Options
    line had lost a `|`, making "carbaminohemoglobin dissolved carbon dioxide"
    one wrong choice of a two-choice item. Split into two choices in
    `question_recommendations_part2.md` → imported as a normal 3-choice
    shuffled question (`bio-anat-19-030`). Two-choice count for Vol. 2 stays at 5 (all heart).
12. **`Respiratory Anatomy` subtopic is empty:** its only two Recommended
    items (#38, #40) were moved to The Lungs per the vetting file, so the
    topic ships 7 subtopics, not the planned 8. Fine unless David wants the
    heading kept for future sources.
13. **Edit pile now 110 entries:** +21 audit Recommended-with-Edits for
    respiratory_system (no David-moved items this time). No Keep-range
    collisions with the edit pile, no Keep/Skip clashes, coverage complete.
14. ~~**Topic menu order (game code), digestive_system:**~~ — DONE 2026-09-19:
    both topics appended to `SUBJECT_TOPIC_ORDERS` and the test list. Item 10 was
    open — `SUBJECT_TOPIC_ORDERS` in `game_setup.py` ends at
    `lymphatic_and_immune_system`, so
    `test_every_shipped_topic_has_a_configured_position` fails for both
    `respiratory_system` and `digestive_system`. Append both, in that order,
    and extend `ANATOMY_PHYSIOLOGY_TOPICS` in `tests/test_game_setup.py` to
    match. Subtopic labels ("Accessory Digestive Organs", "Digestive System
    Functions") pass the pixel-layout width checks — no display alias needed.
15. ~~**Pixel-layout test assumption (test code):**~~ — DONE 2026-09-19: the test
    now scrolls the widest label's row to the top of the region instead of to
    `max_scroll`. Original note:
    `test_scrolled_rightmost_label_click_uses_instance_clip` (both themes)
    fails with 20 topics. It scrolls the Topics list to `max_scroll` and
    clicks the widest label (sensory_pathways…, row 11); with 21 rows the
    bottom scroll offset is 624 px, which puts that row above the scroll
    region (y = 234 vs top 260). The game is fine — the test needs to scroll
    so the target row is visible (e.g. offset = target row × row height,
    clamped) instead of assuming the widest label survives a scroll to the
    end.
16. **Stomach directive read as two sections:** the vetting file lists all
    of Stomach under "gross anatomy: 39-45, 51-55, 57-66, 68, 69, 71-73,
    75-84, 86-88", but gross-anatomy 51–79 are Large Intestine / Accessory
    items already claimed elsewhere, and 51–88 with exactly those gaps (56,
    67, 70, 74, 85 = the audit's Recommended-with-Edits) is the Physiology
    section's Stomach block. Imported as GA 39–45 + PH 51–88 (40 questions,
    `bio-anat-20-190`–`-229`). Say the word if that was not the intent.
17. **Physiology #11 moved** from Chemical Digestion (audit) to Digestive
    System Functions per the vetting file (`bio-anat-20-088`).
18. **Subtopic spelling:** imported as "Pharynx and Esophagus" (vetting
    file); the audit and topic plan have the typo "Espophagus".
19. **Edit pile now 145 entries:** +35 audit Recommended-with-Edits for
    digestive_system (GA #4, 6, 10, 28, 33, 36, 68, 70; PH #6, 12, 13, 16,
    17, 30, 34, 36, 56, 67, 70, 74, 85, 93, 104, 105, 110, 116, 121, 136,
    137, 138, 156, 168, 173, 182, 183). No Keep-range collisions, no
    Keep/Skip clashes, no True/False sweeps, coverage complete (all 229
    Recommended entries had a directive). GA #35 is the section's one
    Not-Recommended item; untouched.
20. **Quality review, Vol. 2 banks (2026-09-14):** blood, heart,
    blood_vessels, lymphatic_and_immune_system, respiratory_system, and
    digestive_system read question-by-question, flags appended to
    `data/questions/flagged_questions.md` (second section, own summary
    table). Nothing removed — David decides per entry, as with the Vol. 1
    pass.
21. ~~**Topic menu order (game code), metabolism:**~~ — DONE 2026-11-25:
    appended after `digestive_system`. The test list half no longer applies:
    the M8.f sweep removed `ANATOMY_PHYSIOLOGY_TOPICS`, and the order test now
    reads `SUBJECT_TOPIC_ORDERS` directly. Original note:
    `test_every_shipped_topic_has_a_configured_position`
    fails until `"metabolism"` is added to `SUBJECT_TOPIC_ORDERS["anatomy_physiology"]`
    in `game_setup.py` after `digestive_system`, and in the same place in
    `ANATOMY_PHYSIOLOGY_TOPICS` in `tests/test_game_setup.py`.
22. ~~**Display alias needed (game code):**~~ — DONE 2026-11-25: "Fed &
    Fasting States" added to `COMPACT_SUBTOPIC_DISPLAY_NAMES`. Original note:
    `Absorptive vs Postabsorptive States`
    fails the 9×9 label-fit check on both themes. The single word "Postabsorptive"
    is 78 px against 76 available, so it can't wrap. Suggested compact alias
    (`COMPACT_SUBTOPIC_DISPLAY_NAMES`, used at 7×7 and 9×9): **"Fed & Fasting
    States"**, OpenStax's own synonyms. Checked in memory with
    `tools.theme_fit.audit`: it fits at 5/7/9 on both themes ("Metabolic States"
    also fits). The full label fits at 5×5 and 7×7.
23. ~~**Scroll-bar test constants (test code):**~~ — DONE 2026-11-25: set to
    22 rows and 676; suite 559 green. The count is still hardcoded, so the next
    topic needs the same edit (+52). Original note: `tests/test_scroll_bar.py`
    hardcodes the topic count: `ROWS = 21` (line 19) and `max_scroll` 624
    (lines 38 and 151). With metabolism there are 22 rows, so the 8
    `topics`-fixture tests error. Set `ROWS = 22` and `676` = (22 − 9) × 52 in
    both places. The page test still holds: two pages (832) pass the end.
    Each new topic adds 52 to the figure. A count derived from the bank would
    stop this recurring.
24. **Thin subtopics, metabolism:** Catabolism vs Anabolism (4) and Absorptive
    vs Postabsorptive States (6) are above the floor of 3 but below the target
    of 8. The audit had no more sound items for either.
25. **Martini checks, metabolism (David to confirm):** keys that differ between
    references (`bio-anat-21` ids). Competing values are in the approval request.
    - `-025` (Metabolism #51): glycogen stores = "a day's
      worth" (Anson: "a few days'").
    - `-061` (#59): BMR is the "largest share" (OpenStax ~70%;
      Anson "a bit more than half").
    - `-050` (#36): ketone ranking at "typical" levels.
    - `-030` (#18b): "ATP (or GTP)".
    - `-026, -032` (#53/#54): kidney
      gluconeogenesis left out.
    - `-113` (Nutrition #81): WHO/CDC 18.5 vs OpenStax's 18.
    - `-037, -038, -039, -040, -041, -042, -053`
      (Nutrition #45–#51): lipoprotein classes (Martini-level; OpenStax covers
      only chylomicrons).
    - `-098` (Nutrition #71): vitamin A stored mainly in the
      liver.
    - Settled: `-062` (#60) now keys "total daily energy
      expenditure (TDEE)" (David, 2026-11-25); the essential amino acid count
      is "9 or 10" (David, 2026-11-25).
26. **Two "controllers" of metabolic rate:** metabolism's `bio-anat-21-065` (#65) keys thyroid
    hormones (as does endocrine `bio-anat-14-083`). Autonomic
    `bio-anat-12-025` says metabolic rate "is controlled by the sympathetic
    division". Students meet both; 12-025 was not touched.
27. **Skips David may want to revisit, metabolism (31 + 1 moved):** Claude A's
    27 and Claude C's 4, with reasons, are in the approval request. Facts that
    left the topic with them:
    - DRI values are averages, not single-day targets (Nutrition #9 and #87);
    - protein needs rise when tissue is built (Nutrition #29);
    - cut energy, not essential nutrients, to lose weight (Nutrition #90);
    - fuel-mix adaptation timing (Metabolism #46).
    The Urinary System #135 moved to fluids_and_acid-bases (David, 2026-11-25).
    Hand `question_sources/Claude_A_Question_Sets/carryover_to_fluids_and_acid-bases.md`
    to that run.
28. **Uncovered OpenStax objectives, metabolism:** 24.4 "how the body digests
    proteins" is left to digestive_system (`bio-anat-20-060`, `-062`, `-204`).
    24.7 "a healthy diet as recommended by the USDA" rests on Nutrition #75
    alone (David, 2026-11-25: no MyPlate question).
29. **Tier skew, metabolism:** 91 / 33 / 4 (71% / 26% / 3%), against the bank's
    48 / 44 / 9. Most of it is the Nutrition definitions (39 of 44 are tier 1).
    No grades were inflated.
30. ~~**Topic menu order and scroll-bar constants (game and test code),
    urinary_system:**~~ — DONE 2026-11-26 by Claude C at David's request:
    `"urinary_system"` appended after `"metabolism"` in `SUBJECT_TOPIC_ORDERS`;
    `tests/test_scroll_bar.py` set to `ROWS = 23` and 728 = (23 − 9) × 52 in both
    places (docstring now "23 rows (All plus 22 topics)"). Suite 559 green. No
    display alias needed: every urinary label passes the label-fit checks. The
    next topic needs the same scroll-bar edit (24 rows, 780).
31. **Thin subtopic, urinary_system:** Aging: Urinary System (4, all
    originals: New #1, #2, #3, #9) is above the floor of 3 but below the target
    of 8. The audit had no aging entries. Urinary Reflexes is at 9 after David's
    removals.
32. **Martini checks, urinary_system: settled** (David, 2026-11-26). Every
    item on the list checked out, including #87 (angiotensin II constricts the
    efferent arteriole more), #124 (ANP inhibits renin), #156/#157 (the pontine
    center and the frontal lobe) and #16–#18 (the kidney's coverings). David
    removed #147 (first urge at 150–200 mL), #149 (the male urethra is about
    five times as long) and #162 (stress vs urge incontinence). Nothing is open.
33. **Skips David may want to revisit, urinary_system (37 + 1 replaced + 3
    removed):** Claude A's 37, with reasons, are in the approval request. #45
    (fenestrations) was replaced by New #10 (mesangial cells) as a near-duplicate
    of `bio-anat-17-029`. Facts that left the topic:
    - the ureter wall's three layers (#140; #143 covers only the bladder wall);
    - the first-urge volume, the urethra length ratio and the incontinence types
      (David's removals).
34. ~~**Plan-file label (local only):**~~ — DONE 2026-11-26 by Claude C at
    David's request: `question_sources/anat_phys_topics_plan.md` now lists
    "Kidney Anatomy" (David's rename, 2026-11-25).
35. **Fluids carryover: superseded.** Claude B's urinary review listed fluids
    audit entries that are near-duplicates of urinary items (pH #24, #29, #50;
    F&E #18, #30, #39, #41, #52, #58), recorded in
    `question_sources/Claude_C_Final_Review/carryover_urinary_to_fluids_and_acid-bases.md`.
    The fluids Claude A and B runs (2026-11-26) had already checked against the
    urinary final set, and David decided their eight overlap items the same day.
    The fluids Claude C checks against the shipped `bio-anat-22` bank as usual.
36. **Uncovered OpenStax objectives, urinary_system:**
    - the average GFR (25.5) and the urine osmolarity range (25.1), both
      textbook-dependent values;
    - the epithelia of the loop and DCT, and slide-level cortex vs medulla
      histology (25.4);
    - the ureter wall (25.2), after the #140 skip.
37. **Tier skew, urinary_system:** 106 / 33 / 2 (75% / 23% / 1%), against the
    bank's 48 / 44 / 9. Kidney Anatomy is 35 of 36 tier 1. Tier 3 is #86b
    (`bio-anat-22-067`) and New #8 (`-108`). No grades were inflated.
38. ~~**Topic menu order and scroll-bar constants (game and test code),
    fluids_and_acid-bases:**~~ — DONE 2026-11-26 by Claude C at David's request:
    `"fluids_and_acid-bases"` appended after `"urinary_system"` in
    `SUBJECT_TOPIC_ORDERS`; `tests/test_scroll_bar.py` set to `ROWS = 24` and
    780 = (24 − 9) × 52 in both places (docstring now "24 rows (All plus 23
    topics)"). Suite 559 green. No display alias needed (item 39). The next
    topic needs the same scroll-bar edit (25 rows, 832).
39. **Label shortened for fit, fluids_and_acid-bases:** "Solute Concentrations"
    failed the 9×9 label-fit test in both themes ("Concentrations" is 82 px
    wide; a cell holds 76). Claude C shipped it as "Solute Concentration",
    which fits at every size. To restore the plural, add a compact alias in
    `COMPACT_SUBTOPIC_DISPLAY_NAMES` (e.g. "Solutes") and revert the `subtopic`
    field of `bio-anat-23-088`–`-093`.
40. ~~**Plan file and brief (local only), fluids_and_acid-bases:**~~ — DONE
    2026-11-26 by Claude C at David's request: `anat_phys_topics_plan.md` now
    lists "Aging: Fluids & Electrolytes" and "Solute Concentration";
    `agent_briefs/project_context.md` §4 gives 23 files / 2,965 questions (tiers
    1,495 / 1,235 / 235) and §6 gives 2,915 four-choice items.
41. **Thin subtopics, fluids_and_acid-bases:** Aging: Fluids & Electrolytes (4:
    F&E #1, #2, #24 and the original New #1, `bio-anat-23-029`) and Solute
    Concentration (6) are above the floor of 3 but below the target of 8. The
    aging subtopic has no acid–base item: every draft on weaker renal
    compensation risked a second answer.
42. **Martini checks, fluids_and_acid-bases (open).** Each key rests on a
    standard reference, but OpenStax does not state it or differs:
    - `-007` (pH #9a): phosphate as the main non-protein buffer inside cells;
    - `-008` (pH #9b): hemoglobin as the main buffer protein of whole blood;
    - `-016`/`-017` (pH #21, #25): lungs "several minutes", kidneys "up to several
      days" (OpenStax: minutes; hours to days);
    - `-022` (pH #31): H+ secretion stops at a urine pH of about 4.5 (not in OpenStax);
    - `-055` (F&E #48): acidosis shifts K+ out of cells;
    - `-057` (F&E #50): the kidneys conserve K+ poorly;
    - `-059` (F&E #52): excess aldosterone → metabolic alkalosis (Merck: "a
      hypokalemic alkalosis");
    - `-062` (F&E #56): Ca2+ reabsorption up, phosphate down, stated as a rule
      (true under PTH; calcitriol raises both);
    - `-068` (F&E #64): the transport maximum caps plasma phosphate (overflow);
    - `-069` (F&E #3): ICF about 2/3, ECF about 1/3;
    - `-076`/`-077` (F&E #22, #23): thirst relieved early from the mouth and
      stomach, so athletes under-drink;
    - `-078` (F&E #25): minimum urine about 500 mL a day (OpenStax: about 0.47 L);
    - `-079` (F&E #26): obligatory loss = insensible + minimal urine (some texts
      add fecal water);
    - `-082` (F&E #31): ADH released via baroreceptors in the large arteries and
      atria (OpenStax ties baroreceptors only to heart rate).
    Settled: `-064` (F&E #59) now keys calcium (David, 2026-11-26).
43. **Skips David may want to revisit, fluids_and_acid-bases (28):** Claude A's 27
    and Claude C's 1 (pH #29, a duplicate of `bio-anat-22-103`), with reasons, are
    in the approval request. Facts that left the topic with them:
    - the share of daily water loss by route (F&E #15, #16; textbook-dependent);
    - progesterone's sodium-losing effect (F&E #43) and glucocorticoids' GFR
      effect (F&E #44);
    - a group name for the minor ECF fluids (F&E #5);
    - the earliest sign of dehydration (F&E #29);
    - hypochloremia (F&E #62);
    - the acidosis/acidemia distinction (pH #4, David's decision).
44. **Uncovered OpenStax objectives, fluids_and_acid-bases:**
    - protein channels and solute movement (26.1);
    - the definition of dehydration (asked only through its causes, 26.2);
    - chloride and phosphate disorders (26.3);
    - aldosterone's effect on body water, asked directly (26.3);
    - "the most powerful buffer system" (26.4; left to `bio-anat-02-066` and
      `19-038`);
    - aging and acid–base balance.
45. **Tier skew, fluids_and_acid-bases:** 54 / 36 / 3 (58% / 39% / 3%), against the
    bank's 48 / 44 / 9. Acid-Base Balance is 22 of 25 tier 1 (buffer chemistry).
    Tier 3 is the mixed-disorder case (`bio-anat-23-037`) and the two blood-gas
    items (`-046`, `-047`). No grades were inflated.
46. ~~**Topic menu order and scroll-bar constants (game and test code),
    reproductive_system:**~~ — DONE 2026-12-05 by Claude C at David's request:
    `"reproductive_system"` appended after `"fluids_and_acid-bases"` in
    `SUBJECT_TOPIC_ORDERS`; `tests/test_scroll_bar.py` set to `ROWS = 25` and
    832 = (25 − 9) × 52 (docstring now "25 rows (All plus 24 topics)"). The suite
    was not rerun after registration; before it, 550 passed with only the two
    expected registration failures. The popup-fit and label-fit tests pass at
    5×5, 7×7 and 9×9, so no display alias is needed. The next topic needs the
    same scroll-bar edit (26 rows, 884).
47. ~~**Plan file and briefs (local only), reproductive_system:**~~ — DONE
    2026-12-05 by Claude C at David's request: `anat_phys_topics_plan.md` lists
    "Sperm", "ANS & Reproduction" and "Reproductive Hormones";
    `agent_briefs/project_context.md` §4 gives 24 files / 3,078 questions (tiers
    1,595 / 1,245 / 238), §6 3,028 four-choice items and §8 a 52 / 40 / 8 tier
    split; `claude_c_final_review.md` steps 6–7 and the README say 3,078 and
    "25 and 832 → 26 and 884".
48. **Thin subtopics, reproductive_system:** ANS & Reproduction is at the floor
    of 3 (`bio-anat-24-005`–`-007`: semen mixing in the urethra, the vascular
    events of erection, nitric oxide) after David removed M #25, #26 and #36 at
    approval; Aging: Reproductive System has 4 (`-001`–`-004`, three of them
    originals). Both are below the target of 8. No item now asks which ANS
    division drives erection or ejaculation; `-005` and `-006` state the
    divisions in their stems.
49. **Martini checks, reproductive_system: settled at approval** (David,
    2026-12-05). Ruled on: M #25, #26, #36, #52 and #56 removed; F #55 (`-034`),
    F #41 (`-026`) and F #59 (`-037`) follow OpenStax; F #18 (`-015`) and F #21
    (`-018`) say "tertiary follicle"; F #52 (`-081`) keys "vaginal fornix".
    The rest of Claude C's list was approved as written without individual
    rulings. If a Martini check is wanted later:
    - `-021` (M #55): inhibin acts mainly on the anterior pituitary;
    - `-024` (F #24): the corpus luteum lasts about 12 days;
    - `-019` (F #30): the secondary oocyte is arrested in metaphase II;
    - `-030`/`-031` (F #46, #47): "uterine glands"; straight arteries;
    - `-092` (F #75): suspensory ligaments;
    - `-049`/`-109` (M #12b, #45): where sperm gain motility;
    - `-059` (M #28): the root of the penis; `-072` (F #32): the mesosalpinx;
    - `-083`–`-085` (F #63–#65): the vulval homologies;
    - `-062` (M #37): the prepuce of the clitoris; `-086` (F #67): "clinical
      perineum".
50. **Skips David may want to revisit, reproductive_system (37):** Claude A's 32
    (with reasons in the approval request) and the 5 David removed at approval.
    Facts that left the topic with them:
    - androgen-binding protein (M #52) and DHT (M #56; DHT is still named in a
      distractor of `bio-anat-24-039`);
    - the internal urethral sphincter at ejaculation (M #25) and the
      bulbospongiosus in expelling semen (M #26; still a distractor in `-043`);
    - the ANS division of erection and of ejaculation, asked directly (M #36);
    - where sperm gain motility (M #19), type A/B spermatogonia (M #40) and
      penile blood flow during erection (M #34).
51. **Out of scope, reproductive_system:** Meiosis Review #3 is filed under
    `cells / The Cell Cycle` in the audit and was not imported.
52. **Tier skew, reproductive_system:** 100 / 10 / 3 (88% / 9% / 3%), against
    the bank's 48 / 44 / 9. The chapter is mostly naming (Reproductive
    Structures is 50 of 53 tier 1) and stage sequences (Oogenesis and Sperm are
    all tier 1). Tier 3 is three originals: `-003` (hormones at menopause),
    `-039` (anabolic steroids) and `-093` (vasectomy). No grades were inflated.
53. ~~**Topic menu order and scroll-bar constants (game and test code),
    development_and_inheritance:**~~ — DONE 2026-12-05 by Claude C at David's
    request: `"development_and_inheritance"` appended after
    `"reproductive_system"` in `SUBJECT_TOPIC_ORDERS`; `tests/test_scroll_bar.py`
    set to `ROWS = 26`, 884 = (26 − 9) × 52 at line 38 **and** in the `topics`
    fixture (line 151, which had been left at 780 when reproductive_system was
    registered, loose end 46), docstring "26 rows (All plus 25 topics)". The
    suite was not rerun after registration (David's call). Before it: 551
    passed with 8 errors from that fixture line before the JSON; 550 passed,
    1 failed (`test_every_shipped_topic_has_a_configured_position`, expected)
    and the same 8 errors after. The popup-fit and label-fit tests pass, so no
    display alias is needed. A next topic needs 27 rows and 936 in both
    places.
54. **Plan file and briefs (local only), development_and_inheritance:**
    `anat_phys_topics_plan.md` still says "Fetal Development" (David approved
    "Prenatal Development" on 2026-11-26). `agent_briefs/project_context.md`
    §4 gives 24 files / 3,078 questions (now 25 / 3,168, tiers 1,668 / 1,260 /
    240), §6 3,028 four-choice items (now 3,118) and §8 a 52 / 40 / 8 tier split
    (now 53 / 40 / 8). `claude_c_final_review.md` steps 6–7 and the README say
    3,078 and "25 and 832 → 26 and 884"; a next topic would see 3,168 and "26
    and 884 → 27 and 936". Claude C may not write these files.
55. **Martini checks, development_and_inheritance: settled at approval**
    (David, 2026-12-05). Ruled on: R #9, #6, #58 and #51 removed; R #19
    (`-076`) keeps "pluripotent" (OpenStax calls the inner cell mass
    "totipotent"); R #68 (`-012`) keys "lightening"; R #71 replaced by N #20
    (`-015`, the episiotomy); R #84 (`-066`) kept with its "prolactin" reflex
    distractor (not an OpenStax term). The rest of Claude C's list was approved
    as written without individual rulings. If a Martini check is wanted later:
    - `-008` (R #63): early-labor contractions every 15 to 30 minutes
      (OpenStax: every 3 to 30);
    - `-013`/`-014` (R #69, #70): expulsion-stage contractions every 2 to 3
      minutes, lasting 30 minutes to 2 hours;
    - `-009`/`-016` (R #64, #74): dilation stage 6 to 12 hours; placental
      stage 5 to 30 minutes;
    - `-044` (R #29): the placenta is fully functional at about the end of the
      3rd month;
    - `-019` (R #2): the oocyte is viable for 12 to 24 hours; `-001` (R #55):
      38 weeks after fertilization;
    - `-052` (R #48): progesterone relaxes GI smooth muscle; `-055` (R #54):
      cardiac output rises; `-056` (R #80a): estrogen grows the ducts,
      progesterone the alveoli;
    - `-048` (R #36): primordial germ cells first appear in the wall of the
      yolk sac; `-051` (R #47): lumbar lordosis;
    - `-033` (N #10): wavy hair as incomplete dominance (OpenStax's example;
      real hair texture is polygenic).
56. **Non-OpenStax terms left as distractors, development_and_inheritance:**
    David moved R #68 and R #71 to OpenStax terms, so "engagement" and
    "crowning" are never keys. They remain as distractors in `-005` (R #60,
    "engagement; crowning; afterbirth"), `-007` (R #62, "crowning") and `-083`
    (R #44, "engagement"), and "human placental lactogen (hPL)" in `-038` (R
    #23). All are false as written. Swap them for OpenStax terms if the
    course should never show them.
57. **Skips David may want to revisit, development_and_inheritance (16):**
    Claude A's 12 (with reasons in the approval request) and the 4 David
    removed at approval; R #71 was replaced, not skipped. Facts that left the
    topic with them:
    - the fast (electrical) block to polyspermy (R #9); `-022` (R #10) still
      asks the cortical reaction;
    - sperm clearing the corona radiata (R #6; reproductive_system F #19 and
      F #14 still cover the layers);
    - fetal cortisol and prostaglandins in starting labor (R #58; "the rise in
      fetal cortisol" is still a distractor in `-004`);
    - human placental lactogen (R #51);
    - crowning (R #71) and engagement (R #68), now distractors only (56);
    - brain-development timings (R #39).
58. **Thin subtopic, development_and_inheritance:** Fertilization has 7
    (`-017`–`-023`) after David removed R #9 and R #6, one below the target
    of 8. Every other subtopic has 12 or more.
59. **Out of scope, development_and_inheritance:** R #31 and #32 are filed
    under `blood_vessels` in the audit and are already in the bank; Meiosis
    Review #3 is the item in loose end 51.
60. **Tier skew, development_and_inheritance:** 73 / 15 / 2 (81% / 17% / 2%),
    against the bank's 1,668 / 1,260 / 240 (53% / 40% / 8%). The chapter is
    stage names, timings and terms (Childbirth is all 16 tier 1). Tier 3 is
    two originals: `-029` (the hemophilia cross) and `-032` (the ABO cross).
    No grades were inflated.
