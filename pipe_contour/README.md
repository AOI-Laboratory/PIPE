# PipeContour — Metal Pipe Contour Defect Detection Dataset

> A curated YOLO-format dataset for detecting contour defects on metal pipes, built by merging multiple labeled sources and removing content-level duplicates.

## Dataset Overview

| | Train | Valid | Test | **Total** |
|---|---|---|---|---|
| Images | 484 | 150 | 122 | **756** |
| Labels | 484 | 150 | — | **634** |

- **Image resolution:** 490 × 490 (RGB, PNG)
- **Original images:** 5568 × 3712 (full metal pipe scans; see `data/mulity/` for unlabeled source images)
- **Label format:** YOLO (`class x_center y_center width height`, normalized to [0, 1])
- **Number of classes:** 2 (`full_pipe` = intact pipe contour, `occluded_pipe` = partially occluded contour)
- **Deduplication:** 849 raw entries → 756 unique images (93 duplicates removed: 24 within-split + 69 cross-split)

## Class Definitions

| Class | Name | Description |
|---|---|---|
| **0** | `full_pipe` | Pipe contour is fully visible with no occlusion |
| **1** | `occluded_pipe` | Pipe contour is partially blocked or incomplete |

- Multi-label images (containing both classes): 19 in train, 0 in valid.

### Class Distribution

| | Class 0 (full_pipe) | Class 1 (occluded_pipe) | Multi-class |
|---|---|---|---|
| Train | 1,027 bbox | 256 bbox | 19 images |
| Valid | 288 bbox | 113 bbox | 0 images |

## Directory Structure

```
data/pipe_contour/
├── data.yaml              # YOLO dataset configuration
├── train/
│   ├── images/            # 484 images (0.png – 483.png)
│   └── labels/            # 484 labels  (0.txt – 483.txt)
├── valid/
│   ├── images/            # 150 images (0.png – 149.png)
│   └── labels/            # 150 labels  (0.txt – 149.txt)
└── test/
    └── images/            # 122 images (no labels)
```

`images/` and `labels/` are matched by stem name (`N.png` ↔ `N.txt`). Train and valid have 100% image-label pairing.

## Citation

If you use this dataset in your research, please cite:

```bibtex
@misc{pipecontour_dataset,
  title     = {Gaussian-Weighted Multi-Exposure Fusion and Deep Learning-Assisted Geometric Inspection of Metal Pipe},
  author    = {CHAO-CHING HO, PRADEEP KUMAR, YU-CHE LIN, EUGENE SU, YAN-HONG CHEN, and SHRUTI SHARMA},
  year      = {2026},
  url       = {https://github.com/AOI-Laboratory/PIPE},
  note      = {YOLO-format object detection dataset for metal pipe contour defects}
}
```

## Notes

1. **Class imbalance:** Class 0 (full_pipe) dominates. Consider class weights or oversampling for class 1.
2. **Test set unlabeled:** The 122 test images have no labels and are for final evaluation only.
3. **Deduplicated:** All splits have been deduplicated via content hashing — zero cross-split leakage.
4. **Cropped images:** All 490×490 images are cropped from 5568×3712 full-resolution pipe scans, not full-frame.

## License

Apache License 2.0. See [LICENSE](https://github.com/AOI-Laboratory/PIPE/blob/main/LICENSE).
