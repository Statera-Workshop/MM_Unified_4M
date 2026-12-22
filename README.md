# MM_Unified_4M

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `representation.cross_modal_embedding` |
| Learning paradigm (method) | self_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI object RGB + projected LiDAR depth, presence of Car / Pedestrian / Cyclist |
| Verdict | **pass** - converged, above the reference |
| Metric | linear-probe test mAP (RGB-D tokens) = **0.7603** (reference: chance / trivial baseline = 0.7211) |
| Training loss, first 10 % → last 10 % | 8.20999 → 6.08752 |
| Compute | 0.021 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

4M (Mizrahi et al. 2023) reduced: modalities tokenised by k-means codebooks (RGB 16 x 16 patches -> 512 codes, depth patches -> 256), a random visible token budget across modalities, encoder-decoder transformer predicting the discrete tokens of masked patches; 3000 train / 1000 test frames, presence [0.8880000114440918, 0.23399999737739563, 0.1550000011920929]; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/mm.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/mm.py --model fourm
python - <<'EOF'
import json; print(json.load(open("runs/mm_fourm/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
