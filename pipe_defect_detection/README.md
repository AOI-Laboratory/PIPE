# PipeDefect — Metal Pipe Surface Defect Detection Dataset

> A YOLO-format object detection dataset for detecting surface defects on metal pipe contours. Consolidated from multiple labeled sources with content-level deduplication and zero cross-split leakage.

## Dataset Overview

| | Train | Valid | Test | **Total** |
|---|---|---|---|---|
| Images | 1,885 | 225 | 0 | **2,110** |
| Labels | 1,885 | 225 | — | **2,110** |
| Bounding boxes | 8,455 | 1,034 | — | **9,489** |

- **Image resolution:** 490 × 490 (RGB, PNG)
- **Label format:** YOLO (`class x_center y_center width height`, normalized to [0, 1])
- **Number of classes:** 2
- **Total size:** 564 MB
- **Deduplication:** Content-hash (MD5) deduplication applied; zero intra-split and cross-split duplicates
- **Image-label pairing:** 100% — every image has exactly one corresponding label

## Class Definitions

| Class | Name | Description |
|---|---|---|
| **0** | `full_pipe` | Pipe contour is fully visible with no occlusion |
| **1** | `occluded_pipe` | Pipe contour is partially blocked or incomplete |

### Class Distribution

| | Class 0 | Class 1 | Multi-class images |
|---|---|---|---|
| **Train** | 4,401 bbox | 4,054 bbox | 750 images |
| **Valid** | 542 bbox | 492 bbox | 82 images |
| **Total** | 4,943 bbox | 4,546 bbox | 832 images |

## Directory Structure

```
pipe_defect_detection/
├── data.yaml              # YOLO dataset configuration
├── train/
│   ├── images/            # 1,885 images
│   └── labels/            # 1,885 labels
├── valid/
│   ├── images/            # 225 images
│   └── labels/            # 225 labels
└── test/                  # (empty — no test split)
```

`images/` and `labels/` are matched by stem name (`N.png` ↔ `N.txt`). Image filenames are non-sequential (inherited from source IDs).

## data.yaml

```yaml
train: ./train/images
val: ./valid/images
test: ./test/images

nc: 2
names: ['full_pipe', 'occluded_pipe']
```

## Citation

If you use this dataset in your research, please cite:

```bibtex
@misc{pipe_defect_detection_dataset,
  title     = {Gaussian-Weighted Multi-Exposure Fusion and Deep Learning-Assisted Geometric Inspection of Metal Pipe},
  author    = {CHAO-CHING HO, PRADEEP KUMAR, YU-CHE LIN, EUGENE SU, YAN-HONG CHEN, and SHRUTI SHARMA},
  year      = {2026},
  url       = {https://github.com/AOI-Laboratory/PIPE},
  note      = {YOLO-format object detection dataset for metal pipe surface defects (2-class)}
}
```

## Notes

1. **Class balance:** Both classes are well-represented (~53/47 split), no severe imbalance
2. **Multi-label:** 750 train and 82 valid images contain both classes simultaneously
3. **No test split:** The test directory is empty. For held-out evaluation, use the valid split or reserve a portion of train
4. **Deduplicated:** All splits verified via MD5 content hashing — zero intra-split and cross-split duplicates
5. **Cropped images:** All 490×490 images are cropped from full-resolution pipe scans

## License

Apache License 2.0. See [LICENSE](https://github.com/AOI-Laboratory/PIPE/blob/main/LICENSE).
