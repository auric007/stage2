# What would establish an ensemble benefit? — research methodology

Author: AI agent (Codex). Human companion:
[ensemble_evaluation_methodology_2026-12-11.md](ensemble_evaluation_methodology_2026-12-11.md).

Date: 11 December 2026. Follow-up to RN-20261211-weekly-method-comparison.
Scope: general statistical evaluation and a retrospective audit of the
[weekly comparison](weekly_vlm_stage2_comparison_2026-12-11_ai.md).
The numerical examples below are synthetic widget-inspection examples, not
measurements of either project. No fusion pipeline, model tuning, inference,
instance-level military-target analysis or deployment was performed.

## 1. The proposition that needs evidence

“A has higher precision; B has higher recall” describes two separate operating
points. It does not establish that an implementable combined system can retain
A's precision and B's recall.

An ensemble claim has three distinct requirements:
1. **Complementarity:** there are genuine successes unique to each component.
2. **Decision evidence:** something available at prediction time distinguishes
   useful additional outputs from additional mistakes.
3. **Generalization:** the claimed benefit holds beyond the data used to choose it.

Complementarity is necessary for a new-success argument but not sufficient.
Even an idealized overlap table cannot demonstrate the second or third requirement.
Improvement can also concern better uncertainty, robustness or cost, which must
be evaluated separately rather than assumed from recall.

## 2. Why individual scores cannot answer the question

Consider 100 defective widgets and a separate pool of nondefective widgets.

| Synthetic component | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| A | 60 | 10 | 40 | 85.7% | 60.0% | 70.6% |
| B | 80 | 80 | 20 | 50.0% | 80.0% | 61.5% |

These exact component scores are compatible with very different joint outcomes:

| Synthetic joint pattern among the 100 positives | Both correct | A only | B only | Neither | Covered by at least one |
|---|---:|---:|---:|---:|---:|
| Nested successes | 60 | 0 | 20 | 20 | 80% |
| Partial complementarity | 55 | 5 | 25 | 15 | 85% |
| Strong complementarity | 40 | 20 | 40 | 0 | 100% |

All three rows preserve A's 60 successes and B's 80 successes.
Therefore the component precision/recall numbers alone do not identify the overlap.

For a common positive cohort, let n11 = both correct, n10 = A only,
n01 = B only and n00 = neither. Then:

- Recall(A) = (n11 + n10) / N.
- Recall(B) = (n11 + n01) / N.
- Idealized positive coverage = (n11 + n10 + n01) / N.

The last quantity is sometimes called oracle recall. It describes a
ground-truth-aware coverage ceiling within the two fixed success sets.
An oracle knows which outputs are correct; an ordinary predictor does not.

It does **not** specify a realized ensemble's precision, F1, runtime or robustness.
It also is not a bound for a newly trained system allowed to make new predictions;
its scope is the fixed components and evaluation definition.

A separate negative/error-overlap accounting is needed. The table above says
nothing about whether A's 10 false alarms coincide with B's 80, or whether an
observable score separates true additions from false additions. In object
detection, the universe of background windows is not naturally finite, so a
true-negative count requires an explicit candidate/unit definition.

## 3. Useful diversity versus mere disagreement

Two models can disagree because they use genuinely complementary information.
They can also disagree because one is noisy, their labels differ, or their boxes
refer to different objects. Architecture names do not establish useful diversity.

The evidence questions are:
- Are the supposedly unique successes the same truth instances under the same rules?
- Are added outputs valid detections or repeated boxes around existing detections?
- Are disagreements mostly new correct cases, class swaps, localization errors,
  or false alarms?
- Are the unique outcomes spread across independent scenes, or concentrated in
  one familiar image/site?
- Does any explanatory signal persist on independent data?

These are research questions. This appendix does not measure those quantities for
the current project pair. It does not infer them by subtracting total TP counts.

## 4. Evaluation units can change the answer

| Unit | What a success measures | What remains outside that claim |
|---|---|---|
| Ground-truth object supplied to a classifier | Correct class given an annotated candidate | Candidate misses and unlabeled-background proposals |
| Fixed detector proposal | Correct interpretation of that proposal | Objects the proposal generator never supplies |
| Full image-to-detection pipeline | Detection and class under a stated matching rule | Reliability on a different sensor/site population |
| Per-image or per-acquisition outcome | Consistency across scenes or acquisitions | Object-weighted pooled scores unless separately reported |

For nested, consistently defined events, the probability chain rule gives
P(success) = P(candidate available) × P(correct given candidate available).
This is a conceptual decomposition, not permission to multiply scores from
different datasets or different matching rules.

An object can be detectable yet misclassified; a classifier can be correct on
annotated boxes yet unreliable on actual proposals. Duplicate predictions and
class-specific versus binary matching further change TP/FP accounting.

A paired comparison needs a common definition of identity, labels, coordinate
space, exclusions and matching. Equal GT totals do not establish identical
evaluation cohorts.

## 5. Why rare-class precision is fragile

For a fixed binary candidate population, precision depends on prevalence pi:

Precision = (TPR × pi) / (TPR × pi + FPR × (1 − pi)).

A separate synthetic example holds sensitivity at 80% and false-positive rate at
1%:

| Positive prevalence | Resulting precision |
|---|---:|
| 1% | 44.7% |
| 0.1% | 7.4% |

The classifier's conditional rates are unchanged; most accepted outputs become
false positives when positives are rarer. This is why performance on a balanced
crop dataset need not transfer to a natural image/proposal stream.

Precision-recall analysis is especially informative with class imbalance; ROC and
PR summaries emphasize different aspects of performance.
[Davis and Goadrich, 2006](https://research.cs.wisc.edu/techreports/viewreport.php?report=1551).

This formula assumes a specified binary candidate population. It is not directly
an image-level false-alarm model, and it should not be used with an undefined
object-detection true-negative denominator.

## 6. Scores, ranking, calibration and decisions are different

- **Ranking:** how well the score orders positives ahead of negatives.
- **Calibration:** whether stated probabilities correspond to observed frequencies.
- **Decision quality:** outcomes at a declared operating point.
- **Coverage:** what instances were eligible to receive a score at all.

A numerical confidence from one model is not automatically comparable with the
same number from another. Different training distributions, objectives and score
definitions matter. Accurate classifiers can still produce poorly calibrated
confidence estimates. [Guo et al., 2017](https://proceedings.mlr.press/v70/guo17a.html).

Consequently, the scores alone do not justify combining confidence values.
Calibration evidence also does not establish useful complementarity or geographic
generalization. This appendix describes those distinctions without fitting a
calibrator, choosing fusion weights or recommending model-specific decision rules.

## 7. What a defensible improvement claim would contain

A useful general claim states an endpoint and a comparison condition, for example
“higher precision at a specified recall” or “higher recall within a prespecified
false-alarm burden,” rather than “best of both.”

| Evidence category | What the reader needs |
|---|---|
| Baseline | A named component and fixed evaluation definition |
| Operating point | Precision, recall and error counts together |
| Ranking | Appropriate curve/area summaries with their definitions |
| Pairing | Same evaluation units, rather than unrelated aggregate scores |
| Uncertainty | Paired differences and intervals based on independent sampling units |
| Selection | Clear separation of choices made using data from final assessment |
| Burden | Full-system computational cost and human-review workload |
| Robustness | Evidence across relevant conditions, not only a pooled average |

No single metric proves all of these. AP does not specify one operating point,
F1 does not encode every user's error cost, and micro averages can hide rare-class
failures. Macro averages are also unstable when some classes have very few examples.

An identical-proposal comparison addresses conditional classification. A comparison
of complete systems with different proposal generators addresses the full pipeline.
Both questions are legitimate, but they must retain their own names and denominators.

## 8. Selection bias and uncertainty

Repeatedly choosing a threshold, checkpoint, class source or model using the same
evaluation sample makes that sample part of selection. Choosing the highest score
and presenting it as an untouched test result overstates the evidence.

Model-selection overfitting can be substantial even without directly training on
the final examples. [Cawley and Talbot, 2010](https://www.jmlr.org/papers/v11/cawley10a.html).

For image data, many objects from one scene need not be independent. Duplicate
acquisitions, shared geography and repeated crops can further reduce effective
sample size. An interval must reflect the claimed sampling population; treating
every box as an independent scene is not justified.

Resampling can quantify variability of the available sample. It cannot turn an
exposed or unrepresentative sample into a new independent benchmark. A wide
interval including zero means the direction is unresolved, not that two systems
are proven identical. An exploratory gain and a confirmed gain should be labeled
differently.

## 9. Audit of the current weekly comparison

The current saved report supports descriptive trade-offs, not a demonstrated
ensemble result:

| Question | What the weekly report establishes | What remains unestablished there |
|---|---|---|
| Does one family always have better recall? | Recall advantages vary with class, decoding and operating point | A family-wide dominance claim |
| Are the populations identical? | Stage2 uses 16 distinct scenes; VLM uses 17 files and another proposal stream | A paired current-cohort comparison |
| Are GT-box scores full-pipeline scores? | The report distinguishes them | Substituting one for the other |
| Is there useful error complementarity? | Individual model counts are available | Current matched both/only/neither counts and error overlap |
| Has a realized ensemble improved outcomes? | No ensemble was constructed/evaluated in that report | A tested ensemble improvement claim |
| Is “best” independent of selection? | Several scores/checkpoints were selected on the benchmark | An untouched final generalization result |
| Are pending runs eligible? | Some evaluations are incomplete/failed | Treating their intended design as a measured gain |

Earlier paired studies in these projects may concern different dates/cohorts.
They do not automatically fill the current comparison's evidence gap.

The current report does not support the claim “use the VLM's recall with
stage2's precision.” Nor does it prove that combination could never help.
The supported conclusion is that component-level trade-offs have been observed;
their joint benefit remains unmeasured under a common current protocol.

## 10. What was done in this follow-up

Reviewed the saved weekly comparison and current notebook instructions; fetched
the three primary methodological references cited above. Checked the synthetic
component metrics, all three joint-count scenarios, and the two prevalence
calculations with exact rational arithmetic.

Saved this methodology appendix in both company notebooks and linked it from
the weekly comparison. No new project performance, per-instance overlap,
fusion rule, training run or deployment result is claimed. This is a research
explanation and evidence audit, not an implementation plan.

See [today's record](../daily/2026-12-11_ai.md) for this follow-up's saved status.
