# SSL_3D_GCC3D

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `representation.feature_embedding` |
| Learning paradigm (method) | self_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI object images + LiDAR scans |
| Verdict | **pass** - converged, above the random-weight reference |
| Metric | point mIoU (4 classes), linear probe = **0.2975** (reference: chance / trivial baseline = 0.2745) |
| Training loss, first 10 % → last 10 % | 0.99692 → 0.75872 |
| Compute | 0.747 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

GCC-3D (Liang et al. 2021): voxel contrast with negatives weighted by their distance, then clustering of region features into pseudo classes. Workshop: region proposals from the ground-removed grid, swapped prediction over 64 prototypes; class IoU [0.938, 0.148, 0.081, 0.023], reference [0.941, 0.11, 0.042, 0.005]; 11999 steps, batch 8; peak VRAM 7.1 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/xssl4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/xssl4.py --model gcc3d
python - <<'EOF'
import json; print(json.load(open("runs/xss4_gcc3d/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
