# VLM_Lightweight_Phi3Vision

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `semantics.visual_language_understanding` |
| Learning paradigm (method) | multi-stage (original training; inference only here) |
| weights_origin | public |
| evidence_level | not_applicable (inference only, not a TrainingRun) |
| S verdict | **pass** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | public pretrained weights, inference only |
| Data | synthetic Sort-of-CLEVR scenes (100 x 2 questions) |
| Verdict | **pass** - stable, accuracy above chance |
| Metric | accuracy (synthetic Sort-of-CLEVR, 200 questions) = **0.795** (reference: chance / trivial baseline = 0.35) |
| Compute | 0.071 GPU-h on one RTX 4090, seed 777 |


## Notes

Phi-3-Vision 4.2B (Microsoft 2024); weights microsoft/Phi-3-vision-128k-instruct; shape 1.000, relation 0.590; parsable replies 199/200; peak VRAM 11.7 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/vlminfer4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/vlminfer4.py --model phi3v
python - <<'EOF'
import json; print(json.load(open("runs/vlm4_phi3v/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
