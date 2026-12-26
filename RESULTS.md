# Results

1. [V1 external benchmark](#v1-external-benchmark-2026-12-25)
2. [V3 final test on Kaggle](#v3-final-test-kaggle-2026-12-25)
3. [V1 and V3 on the same images](#v1-and-v3-on-the-same-images-2026-12-26)

# V1 external benchmark (2026-12-25)

First measured result on labeled images. V1 is `authentitrace-vit-l32-23-212f3f566e8b`.
It covers public research images, not real claim or listing photos. Do not tune anything on these images.

## Data
| Source | Real | Fake | Tests |
|---|---:|---:|---|
| Columbia | 183 | 180 | Splicing |
| COVERAGE | 100 | 100 | Copy-move |
| bitmind/face-swap (sample, seed 1337) | 0 | 200 | Face swaps |

Each image also has a reshared copy: reduced to 45% size, then saved as JPEG at quality 65, 42 and 95. This imitates a chat app.
Total: 1,526 images. The model read all of them.

## The app verdict (what a user sees)
| Metric | Original | Reshared |
|---|---:|---:|
| Fakes approved | **100%** (480 of 480) | **100%** (480 of 480) |
| Real photos approved | 100% (283 of 283) | 100% (283 of 283) |
| Sent to manual review | 0% | 0% |

The app gave every image the same score, 90.72. The rule-based checks returned identical values for real and fake files.
V1 had zero weight, so it did not affect these verdicts.

## V1 on its own
ROC-AUC measures ranking. 0.5 is a coin flip and 1.0 is perfect. Brackets show the 95% bootstrap interval.

| Test | Original | Reshared |
|---|---:|---:|
| Splicing ROC-AUC | 0.46 (0.40-0.52) | 0.62 (0.56-0.68) |
| Copy-move ROC-AUC | 0.50 (0.42-0.58) | 0.51 (0.43-0.59) |
| Face swaps scored below 50% real | 97.0% | 99.5% |
| Real photos scored below 50% real | 53.4% | **99.6%** |

With V1's own thresholds (approve at 0.938, flag at 0.172):

| Result | Original | Reshared |
|---|---:|---:|
| Fakes approved | 0% | 0% |
| Real photos approved | 0% | 0% |
| Real photos flagged | 9.5% | 49.1% |
| All images sent to review | 66.7% | 33.8% |

- The face-swap result has no matching real faces. It cannot show that V1 separates real faces from swapped ones.
- V1 approves no fakes only because it approves nothing.
- The pooled ROC-AUC (0.68) mixes face swaps with photographs from other sources. Do not quote it alone.
- V1 was trained to call compressed and resized photos altered. That explains the reshared result. V3 changes this rule.

## Would giving V1 weight help?
Simulated from the same scores. Not a tuned setting.

| V1 confidence | Fakes approved, original | Real photos sent to review, original | Real photos sent to review, reshared |
|---|---:|---:|---:|
| 0 (current) or 0.3 | 100% | 0% | 0% |
| 0.6 or 0.8 | 35.8% | 45.9% | 98.6% |

Decision: keep V1 at zero weight.

## Speed (i7-1255U, one image at a time)
Per image: 0.73 s median, 1.08 s p95, 9.6 s maximum. The full run took 22 minutes.

## Repeat this
This benchmark runs through the [AuthentiTrace](https://github.com/jassu-Workspace/AuthentiTrace) app. From its `backend/` folder, set `IMAGE_MODEL_PATH` to the model you test. The report reads that model's thresholds:
```bash
export IMAGE_MODEL_PATH=/path/to/v3/detector.onnx
python -m eval.external_benchmark prepare   # downloads about 0.4 GB the first time
python -m eval.run_eval --manifest eval/data/external/manifest.csv --split test --out eval/results/v3-external.json
python -m eval.external_benchmark report eval/results/v3-external.json
```

## Still not measured
Real claim or listing photos, AI-generated images, professional edits (NIST16), video, audio, and 50 uploads at once.

---

# V3 final test (Kaggle, 2026-12-25)

**V3 failed.** Release status: `experimental`, with 15 gate failures. The numbers come from the Kaggle log. A [local run](#v1-and-v3-on-the-same-images-2026-12-26) gives the same Columbia and COVERAGE ROC-AUC.
Training finished both epochs. The full run took 3 h 38 min.

| Check | Validation (sources seen in training) | Final test (sources never seen) |
|---|---:|---:|
| ROC-AUC | 0.995 | **0.556** |
| Fakes caught at 0.5 | not logged | **9.8%** |
| Calibration error | not logged | 0.627 |

| Final test source | Images | V3 result | V1 result |
|---|---:|---|---|
| Columbia, splicing | 360 | ROC-AUC 0.69 | 0.46 |
| COVERAGE, copy-move | 200 | ROC-AUC 0.51 | 0.50 |
| NIST16, professional edits | 1,417 | ROC-AUC 0.55 | not measured |
| FLUX, AI images | 1,200 | 10.9% caught | not measured |
| Face swaps | 1,200 | 7.1% caught | 97.0% caught on another sample |

V1 and V3 used the same Columbia and COVERAGE sources, but slightly different image counts and code paths.
With V3's own thresholds, 22.4% of fakes are approved, 4.6% of real photos are flagged and 69.4% of images need review.
After a simulated reshare, 8.5% of real photos are flagged and ROC-AUC is 0.44.

## What this shows
- V3 fixed the V1 label mistake. False alarms on routine edits are 1.2% to 1.8% on validation photos.
- V1 called most images fake. V3 calls most images real: 79% of test images scored 0.9 or higher.
- V3 learned its training sources, not general signs of editing. The gap between 0.995 and 0.556 is the evidence.
- The cause is not proven. Likely factors are 512 px input, 32 px patches, scripted edits and few real edits (about 2% of training).
- Do not give V3 any weight. Do not tune on this test. A new model needs a new, unseen final test.

## Published comparison
[TruFor](https://ar5iv.labs.arxiv.org/html/2212.10957) (Table 2) reports image-level ROC-AUC of 0.996 on Columbia, 0.770 on COVERAGE and 0.760 on NIST16.
Its test copies and NIST16 subset differ from ours. Its [license](https://github.com/grip-unina/TruFor) allows only informational and nonprofit use.

# V1 and V3 on the same images (2026-12-26)

Both models scored the same 1,526 images on one laptop: 283 real and 480 fake, plus a reshared copy of each.
Brackets show the 95% bootstrap interval.

| Test | V1 | V3 |
|---|---:|---:|
| Splicing ROC-AUC, original | 0.46 (0.40-0.52) | **0.69 (0.64-0.74)** |
| Splicing ROC-AUC, reshared | 0.62 (0.56-0.68) | 0.61 (0.55-0.67) |
| Copy-move ROC-AUC, original | 0.50 (0.42-0.58) | 0.51 (0.42-0.59) |
| Copy-move ROC-AUC, reshared | 0.51 (0.43-0.59) | 0.50 (0.42-0.59) |
| Real photos scored below 50% real, original | 53.4% | **3.2%** |
| Real photos scored below 50% real, reshared | 99.6% | **8.8%** |
| Fakes scored below 50% real, original | 69.2% | 10.0% |
| Fakes scored below 50% real, reshared | 99.6% | 16.5% |
| Face swaps scored below 50% real, original | 97.0% | 4.0% |

With each model's own thresholds, on original images:

| Result | V1 | V3 |
|---|---:|---:|
| Fakes approved | 0% | 24.4% |
| Real photos approved | 0% | 21.9% |
| Real photos flagged | 9.5% | 2.1% |
| All images sent to review | 66.7% | 71.2% |

- **Better:** V3 wrongly rejects far fewer real photos. It also ranks original spliced images better, but not reshared ones.
- **Not better:** V3 misses 90% of fakes. Both models guess on copy-move.
- V3 approves fakes about as often as real photos, so its approval carries no useful information.
- V1's high fake counts are not skill. It also scores most real photos as fake.
- V3 speed: 0.70 s median, 0.91 s p95, 1.6 s maximum.

Decision: keep both models at zero weight in the app.
