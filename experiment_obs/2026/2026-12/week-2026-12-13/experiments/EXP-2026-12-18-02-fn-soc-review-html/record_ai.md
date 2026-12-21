# EXP-2026-12-18-02-fn-soc-review-html — AI-authored

Author: AI agent (Claude). Generated: 2026-12-18T18:02:06+05:30.
Human companion: [record.md](record.md) (researcher's notes; empty until they write).

Artifacts (outside the notebook, not synced): `/sfs/stage2/artifacts/EXP-2026-12-18-02-fn-soc-review-html`

Status: sample complete; waiting for approval before full export.

## Request summary and authorization

Brief intent, source, date/time in Asia/Kolkata and actual execution scope.
A saved plan is not approval to execute it.

Requested a three-page HTML sample for false-negative review. Each page shows an images2x crop, a larger context crop, instance ID, class/fine label, three SOC choices (Pixels, Site, Third_Party), analyst remarks, and a browser-side JSON download. Full radar/missile/arty export is deferred until the researcher says “okay”.

## Question and design

Hypothesis, motivation/evidence links, baseline, controls and success criterion.

## Actual setup and changes

Actual code repository/commit and dirty state; notebook revision separately.
Environment, data/model versions, configuration, seeds and changed paths.

Code: `artifacts/EXP-2026-12-18-02-fn-soc-review-html/code/build_sample.py`. Runtime: `/sfs/envs/tide/bin/python3`. Images: `/sfs/data/up42_platform_data_02_11/*/images2x`; scoring reconstruction uses the prepared GT root used by the quoted radar/missile table. No source data, model, deployment configuration, or predictions were changed.

## Execution

Commands actually run, working directory, run IDs and observed start/end times.
Clearly label proposed commands as not executed.

Executed the sample generator and structural validation. It wrote `sample_review.html`, `sample_manifest.json`, and six JPEG crops under the experiment artifact. The sample contains one radar FN (`08r03`), one missile FN (`02m01`), and one arty FN (`06a01`).

## Results and failures

Measured results with units/denominators and comparable baseline conditions.
Evidence links, what worked, errors, unsuccessful attempts and missing results.
Distinguish observed causes from inferred explanations and unknown causes.

The HTML contains 3 review cards, 6 embedded image data URLs, and a working download control that emits `fn_soc_review_sample.json`. The radar/missile cards use the supplied operating points: radar hybrid 0.075 / DINO 0.65 and missile hybrid 0.70 / DINO 0.41. The arty card is sourced from the accepted final hybrid FN list because the supplied table does not specify an arty operating point. The local reconstruction selected 69 radar and 152 missile FNs under the saved geometry path; the researcher-supplied scope remains 77 radar and 154 missile, so the full export must use the authoritative saved scorer/list before publication. This discrepancy is not being silently treated as resolved.

## Supporting evidence

Use relative links to notebook attachments. Record external artifact paths,
sizes/hashes when available; keep large artifacts outside the notebook.

## Conclusions and next steps

Evidence-backed interpretation, limitations, open questions and proposed next action.
Link any resulting finding or decision. No invented metrics or historical results.

Open the sample, test a few selections, and return the downloaded JSON if desired. On “okay”, generate the complete review set using the researcher-confirmed 77 radar, 154 missile, and arty FN scope, with the exact final arty scorer configuration confirmed from the live artifact.
