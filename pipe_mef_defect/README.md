# PipeMEF — Multi-Exposure Fusion Metal Pipe Defect Detection Dataset

> A YOLO-format dataset with paired multi-exposure images for detecting surface defects on metal pipes. Designed for end-to-end training with multi-exposure fusion (E2EMEF) networks. 

## Dataset Overview

| | Train | Valid | **Total** |
|---|---|---|---|
| Images | 8,220 | 441 | **8,661** |
| Labels (samples) | 2,804 | 146 | **2,950** |
| Bounding boxes | 12,263 | 607 | **12,870** |

- **Image resolution:** 490 × 490 (RGB, PNG)
- **Label format:** YOLO (`class x_center y_center width height`, normalized to [0, 1])
- **Number of classes:** 1 (`pipe_defect`)
- **Total size:** 2,354 MB
- **Deduplication:** MD5 content-hash deduplication; zero intra-split and cross-split duplicates
- **Image-label pairing:** 100% — every sample (base ID) has exactly one corresponding label

## Image Format (Mixed)

This dataset contains two image formats co-existing:

### Multi-Exposure Groups (~1,896 train + ~137 valid samples)

Each sample has 4 images at different exposure levels:

```
{id}_lr_1.png   # Low-resolution, exposure 1
{id}_lr_2.png   # Low-resolution, exposure 2
{id}_hr_1.png   # High-resolution, exposure 1
{id}_hr_2.png   # High-resolution, exposure 2
{id}.txt        # Single YOLO label for the group
```

The LR pair is used to compute fusion weights; the HR pair is fused to produce the final detection image.

### Single Image (~908 train + ~45 valid samples)

```
{id}.png        # Single exposure image
{id}.txt        # YOLO label
```

### Summary

| Format | Train images | Valid images |
|---|---|---|
| Low-resolution (`_lr_*`) | 3,667 | 198 |
| High-resolution (`_hr_*`) | 3,645 | 198 |
| Single / other | 908 | 45 |
| **Total** | **8,220** | **441** |

## Class Definition

| Class | Name | Description |
|---|---|---|
| **0** | `pipe_defect` | Surface defect on metal pipe contour |

All bounding boxes are class 0 (single-class detection task).

## Directory Structure

```
pipe_mef_defect/
├── data.yaml              # YOLO dataset configuration
├── train/
│   ├── images/            # 8,220 images (lr/hr pairs + single)
│   └── labels/            # 2,804 labels
├── valid/
│   ├── images/            # 441 images
│   └── labels/            # 146 labels
└── test/                  # (empty — no test split)
```

## data.yaml

```yaml
train: ./train/images
val: ./valid/images
test: ./test/images

nc: 1
names: ['pipe_defect']
```

## Citation

If you use this dataset in your research, please cite:

```bibtex
@misc{pipe_mef_defect_dataset,
  title     = {Gaussian-Weighted Multi-Exposure Fusion and Deep Learning-Assisted Geometric Inspection of Metal Pipe},
  author    = {CHAO-CHING HO, PRADEEP KUMAR, YU-CHE LIN, EUGENE SU, YAN-HONG CHEN, and SHRUTI SHARMA},
  year      = {2026},
  url       = {https://github.com/AOI-Laboratory/PIPE},
  note      = {Multi-exposure YOLO-format dataset for end-to-end metal pipe defect detection}
}
```

## Notes

1. **Mixed format:** Contains both multi-exposure (4-image) and single-image samples. E2EMEF training requires the multi-exposure loader; standard YOLOv5 requires pre-fused single images
2. **Partial groups:** Some multi-exposure samples may have 3 of 4 exposure images (one missing). The E2EMEF network handles this via its skip mechanism
3. **Single class:** All defects labeled as class 0. Use `pipe_defect_detection` (nc=2) for multi-class detection
4. **Deduplicated:** All splits verified via MD5 — zero intra-split and cross-split duplicates
5. **No test split:** For held-out evaluation, use the valid split

## License

Apache License 2.0. See [LICENSE](https://github.com/AOI-Laboratory/PIPE/blob/main/LICENSE).
