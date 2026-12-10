# EXP-2026-12-10-04-class-mapping-readme — AI-authored

Author: AI agent (Claude). Generated: 2026-12-10T19:58:22+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-10-04-class-mapping-readme`

Status: done (analysis / documentation; no data, labels or models changed).

## Request summary and authorization

2026-12-10 ~20:00 IST, researcher: "for the models we trained I want a detailed md for how many PCs we are training for, how we are mapping all PCs
present in UP42 highres and UP42 lowres and carto train to those PCs, add aircraft too … detailed readme for every PC from UP42 HR and LR and how they map to our carto trains."
Scope: read-only audit of the label files + documentation.

## Question and design

For every annotated object of UP42 HR, UP42 LR, cartosat_v7 train (and test, for reference), record: raw Parent Class (CVAT XML), fine label,
label class (dataset preparation), trained class (UP42: Parent-11 `remap.primary()`; CartoSat: v7 `class_10` → `variants.TRAIN8`), the rule that decided it,
and whether the object enters training (mix / v7 UP42 part: 51 zero-annotation scenes and LR train scenes > 0.80 m excluded; Delete-centred objects dropped).

## Actual setup and changes

- Research code e5af44c (dirty). Scripts (new): `artifacts/EXP-2026-12-10-04-class-mapping-readme/code/class_mapping_audit.py`, `code/make_tables.py`.
- UP42 PC join: label line ↔ XML shape by fine label + nearest centroid (LR labels = XML × 2): 70,018 / 70,019 joined (1 LR object unmatched, PC "?").
- CartoSat: XML polygons line-aligned with labels_simple (asserted); reason per object from `build_cartosat_test.map_class` + v7 rules A/B/D.

## Execution

`/sfs/envs/yolo_models/bin/python3 code/class_mapping_audit.py` then `/sfs/envs/tide/bin/python3 code/make_tables.py` (2026-12-10 ~20:00–20:25 IST).

## Results and failures

- Outputs: `reports/objects.tsv` (78,326 objects), `reports/by_pc.tsv`, `reports/tables.md|json`, README `reports/class_mapping_ai.md`
  → copied to the notebook as [knowledge/class_mapping_ai.md](../../../../../knowledge/class_mapping_ai.md).
- Objects entering training: UP42 HR 33,680 / 34,425; UP42 LR 34,847 / 35,594; CartoSat train 2,109 / 2,407 (matches cartosat_v7 README); CartoSat test scored 5,287.
- Not trained: radome (HR 136, LR 126), UP42 LR concealment (PC10) 483, HR structure (PC11) 135.
- Aircraft: PC08 → aerial always; UP42 HR 208 + LR 475 in training; CartoSat train 0, test 42 scored.
- UP42 vs CartoSat consistency: the only policy difference is Concealment (UP42 LR PC10 untrained vs CartoSat camo, train 25 / test 75). K9 differs
  (UP42 tank, CartoSat arty) but no K9 exists in CartoSat. All other differences are attribute-driven through equivalent rules.

## Supporting evidence

[knowledge/class_mapping_ai.md](../../../../../knowledge/class_mapping_ai.md); artifacts paths above.

## Conclusions and next steps

Reference document only. Open point for the researcher (not acted on): whether UP42 LR Concealment (483) should train as camo, matching the CartoSat camo truth that includes Concealment.
