# Meow-Omni Audio-Only Folder-Label Evaluation Plan

## Goal

Evaluate whether Meow-Omni can classify the local cat-audio clips into the dataset's existing folder labels using audio only.

This plan is intentionally not about product alerts, distress notifications, pain detection, or deployment readiness. The only goal is to measure whether the model can map each clip to the correct dataset tab/class.

## Local Dataset

Dataset root:

```text
猫子语料/
```

The dataset is organized by folder label. Each folder contains 40 MP3 clips, for a total of 320 clips.

| Folder | Evaluation Label | Count | Avg Duration | Min | Max |
|---|---:|---:|---:|---:|---:|
| `chatter嘎嘎 兴奋捕猎状态` | `chatter` | 40 | 5.51s | 2.32s | 48.69s |
| `hiss哈气 defense` | `hiss` | 40 | 2.26s | 0.96s | 4.22s |
| `chirrup咕噜 交流` | `chirrup` | 40 | 3.08s | 1.23s | 6.05s |
| `nyaaan打架 暴怒` | `nyaaan` | 40 | 3.49s | 1.22s | 6.20s |
| `growl低吼 警告` | `growl` | 40 | 4.20s | 1.56s | 8.48s |
| `purr呼噜 舒适` | `purr` | 40 | 7.97s | 2.89s | 124.05s |
| `caterwaul老吴 cat-mate` | `caterwaul` | 40 | 4.27s | 2.12s | 7.88s |
| `meow喵 开心` | `meow` | 40 | 3.29s | 0.86s | 5.26s |

## Key Corrections From Review

The review in `eval_plan_review.md` correctly points out that MeowBench is not the right benchmark for this task. MeowBench uses mostly locomotion/posture/maintenance labels, not the sound labels in this local dataset.

For this evaluation:

- Do not use MeowBench to claim accuracy on these eight sound classes.
- Do not collapse labels into product categories.
- Do not evaluate `distress`, `pain`, or `health_event`.
- Do not treat purr as proof of comfort or as proof of pain. Here, `purr` is only the dataset folder label.
- Do not report deployment-style confidence or alert reliability.

## Labels

Use exactly these eight labels for the first test:

```text
chatter
hiss
chirrup
nyaaan
growl
purr
caterwaul
meow
```

The Chinese folder names and descriptions are useful for human interpretation, but the model output should be normalized to the English label set above.

## Evaluation Question

Given one audio clip and the eight allowed labels, can Meow-Omni output the correct folder label?

This is a closed-set audio classification test.

Chance baseline:

```text
1 / 8 = 12.5%
```

Majority-class baseline:

```text
40 / 320 = 12.5%
```

Because the dataset is balanced, random and majority baselines are both 12.5%.

## Dataset Manifest

Create a manifest with one row per MP3.

Recommended fields:

```text
clip_id
audio_path
folder_name
label
duration_seconds
source_hint
cat_hint
split
```

Notes:

- `label` is derived from the parent folder.
- `source_hint` can be inferred from filenames when obvious, such as `youtube`, `recorded`, `flickr`, or `unknown`.
- `cat_hint` can be inferred only when filenames expose a repeated cat/person marker. Do not over-trust it.

## Splits

For the first zero-shot test, evaluate all 320 clips.

If prompt tuning or threshold tuning is introduced later, create validation and test splits first:

- validation: 10 clips per class
- test: 30 clips per class

Do not tune prompts on the same clips used for final reporting.

## Audio Preprocessing

Record preprocessing exactly.

Recommended first-pass settings:

- Convert to mono.
- Use the sample rate expected by the model runtime if required.
- Preserve full clip for clips under the model's audio duration limit.
- For long clips, use a deterministic rule.

Long-clip rule for first test:

- If a clip exceeds the model's practical audio window, evaluate the first 10 seconds.
- Also log that the clip was truncated.

Known duration outliers:

- `purr` has a max duration of 124.05s.
- `chatter` has a max duration of 48.69s.

These outliers should be tracked because truncation can affect accuracy.

## Prompting

Meow-Omni outputs text, so prompt it directly as a closed-set classifier.

Primary direct-label prompt:

```text
Listen to the cat audio and classify it as exactly one of:
chatter, hiss, chirrup, nyaaan, growl, purr, caterwaul, meow.

Return only the label.
```

Alternative two-stage prompt:

```text
Listen to the cat audio and briefly describe the cat sound.
Then classify it as exactly one of:
chatter, hiss, chirrup, nyaaan, growl, purr, caterwaul, meow.

Return JSON with keys: description, label.
```

The two-stage prompt should be tested only after the direct-label prompt, or on a validation split, because prompt changes can tune against the dataset.

## Model Run

Run Meow-Omni with audio only.

Do not provide:

- video
- biometrics/time-series
- folder name
- filename-derived hints
- Chinese text from the folder name
- source label

Record:

```text
clip_id
audio_path
gold_label
prompt_version
model_version
generation_settings
raw_output
parsed_label
parse_status
duration_seconds
truncated
```

## Output Parsing

Normalize raw text to one of the eight labels.

Accepted labels:

```text
chatter
hiss
chirrup
nyaaan
growl
purr
caterwaul
meow
```

Parsing rules:

- Lowercase output.
- Strip whitespace and punctuation.
- Accept exact label matches.
- Accept obvious casing variants.
- If output contains multiple labels, mark `parse_status=ambiguous` and count it as incorrect unless a predeclared parser rule resolves it.
- If output is not one of the allowed labels, mark `parse_status=invalid` and count it as incorrect.

Do not silently map free-form guesses to labels after seeing the answer.

## Metrics

Report:

- Overall accuracy.
- Per-class precision.
- Per-class recall.
- Per-class F1.
- Macro F1.
- Weighted F1.
- Confusion matrix.
- Parse failure rate.
- Accuracy by source hint, if source hints are available.
- Accuracy on truncated vs non-truncated clips.

Because the dataset is balanced, overall accuracy is meaningful, but per-class metrics are still necessary.

## Confidence

For this first test, confidence is optional.

If confidence is measured, do not assume the generated text probability is calibrated.

Preferred confidence methods:

### Option A: Forced Label Likelihood

Score each of the eight candidate labels under the model and choose the highest length-normalized sequence likelihood.

This avoids penalizing labels with more tokens or characters.

### Option B: Sampling Agreement

Run each clip multiple times with stochastic decoding and measure agreement.

Example:

- 10 generations
- count labels
- compute agreement rate and predictive entropy

Before using sampling agreement as confidence, verify on a validation split that agreement correlates with correctness.

## Result Interpretation

A successful result means Meow-Omni can classify these eight dataset labels from audio with accuracy meaningfully above the 12.5% baseline.

Suggested interpretation bands for this dataset only:

- `<25%`: weak; likely not useful for these labels.
- `25-50%`: above chance but unreliable.
- `50-70%`: useful signal, but class confusion needs inspection.
- `70-85%`: strong zero-shot result.
- `>85%`: very strong on this dataset; still verify for leakage/source confounds.

These bands are not deployment claims. They only describe performance on this folder-labeled dataset.

## Risks and Controls

### Source Leakage

Some filenames suggest clips come from different sources, such as recorded clips, YouTube clips, Flickr clips, or collected internet clips. If one label mostly comes from one source, the model may learn recording/source artifacts instead of sound type.

Control:

- Report accuracy by source hint.
- If possible, create a source-balanced test subset.

### Clip Quality and Background Noise

Internet-sourced clips may contain music, speech, compression artifacts, or other animals.

Control:

- Track obvious noisy clips.
- Inspect errors manually.

### Long Clip Truncation

Long clips may contain silence or multiple sound events. Truncation can change the label evidence.

Control:

- Report truncated-clip accuracy separately.
- Consider sliding-window classification for long clips in a later test.

### Prompt Sensitivity

Text-output models can be sensitive to label wording.

Control:

- Freeze one prompt for the first test.
- Only compare alternate prompts on a validation split.

## Expected Outputs

The test should produce:

```text
manifest.csv
predictions.csv
metrics.json
confusion_matrix.csv
eval_report.md
```

Minimum report contents:

- total clips evaluated
- class counts
- prompt used
- model version
- preprocessing settings
- overall accuracy
- macro F1
- per-class precision/recall/F1
- confusion matrix
- top observed confusions
- parse failure rate
- notes on source/truncation issues

## Current Blocker

The local repo currently contains:

- the paper PDF
- the local `猫子语料/` audio dataset
- planning/review Markdown files

It does not currently contain:

- Meow-Omni model code
- Meow-Omni weights
- an evaluation runner

So the next implementation step is to obtain or connect a runnable Meow-Omni audio inference path. Once that exists, this dataset is ready for the first closed-set audio-only evaluation.

