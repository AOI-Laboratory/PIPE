# PIPE — Metal Pipe Dataset

A collection of three YOLO-format datasets for metal pipe inspection, designed for object detection tasks in industrial quality control. All images are 490 × 490 PNG crops from full-resolution pipe scans (5568 × 3712, NIKON D7500).

## Datasets

| Dataset | Task | Classes | Train | Valid | Test | Total Images | Bounding Boxes |
|---|---|---|---|---|---|---|---|
| **[pipe_contour](pipe_contour/)** | Contour defect detection | 2 (`full_pipe`, `occluded_pipe`) | 484 | 150 | 122 | **756** | 1,684 |
| **[pipe_defect_detection](pipe_defect_detection/)** | Surface defect detection | 2 (`full_pipe`, `occluded_pipe`) | 1,885 | 225 | — | **2,110** | 9,489 |
| **[pipe_mef_defect](pipe_mef_defect/)** | Multi-exposure fusion defect detection | 1 (`pipe_defect`) | 8,220 | 441 | — | **8,661** | 12,870 |

**Total: 11,527 images across 3 datasets.**

## Label Format

All labels follow the YOLO format:

```
<class_id> <x_center> <y_center> <width> <height>
```

All coordinates are normalized to [0, 1]. Each label file (`N.txt`) corresponds to an image file (`N.png`) by stem name.

## Original Images & EXIF Metadata

The `Original/` directory contains the full-resolution source images (5568 × 3712 JPG, NIKON D7500) from which all dataset crops were extracted. Each original has complete EXIF metadata.

### `mapping.json`

A JSON file mapping every dataset image to its source original with EXIF metadata:

```json
{
  "pipe_mef_defect/train/images/0_lr_1.png": {
    "original": "DSC_2875.JPG",
    "matches": 170,
    "exif": {
      "exposure_time": "0.005",
      "f_number": "f/5.0",
      "iso": 100,
      "datetime": "2024:03:11 15:45:52",
      "camera_make": "NIKON CORPORATION",
      "camera_model": "NIKON D7500",
      "resolution": [5568, 3712]
    }
  }
}
```

- **Coverage:** 11,498 / 11,527 images matched (99.75%)
- **Match count:** Number of verified ORB feature matches (higher = more confident)
- **Multi-exposure groups:** Each of `lr_1`, `lr_2`, `hr_1`, `hr_2` is matched independently, providing per-exposure EXIF data

## Multi-Exposure Dataset (pipe_mef_defect)

The `pipe_mef_defect` dataset contains multi-exposure image groups for end-to-end multi-exposure fusion (E2EMEF) training:

- **Multi-exposure samples:** 4 images per sample (`{id}_lr_1.png`, `{id}_lr_2.png`, `{id}_hr_1.png`, `{id}_hr_2.png`) + 1 shared label (`{id}.txt`)
- **Single-image samples:** 1 image (`{id}.png`) + 1 label (`{id}.txt`)

## Quality Assurance

- **Image resolution:** Uniform 490 × 490 (RGB, PNG)
- **Image-label pairing:** 100% complete
- **Deduplication:** Content-hash (MD5) deduplication applied with zero cross-split image leakage
- **No corrupted files:** All images openable and consistent dimensions

## Citation

If you use any of these datasets in your research, please cite:

```bibtex
@misc{pipe_dataset,
  title     = {Gaussian-Weighted Multi-Exposure Fusion and Deep Learning-Assisted Geometric Inspection of Metal Pipe},
  author    = {CHAO-CHING HO, PRADEEP KUMAR, YU-CHE LIN, EUGENE SU, YAN-HONG CHEN, and SHRUTI SHARMA},
  year      = {2026},
  url       = {https://github.com/AOI-Laboratory/PIPE},
  note      = {Metal pipe inspection datasets in YOLO format}
}
```

## License

Apache License 2.0. See [LICENSE](LICENSE).

## Authors

CHAO-CHING HO, PRADEEP KUMAR, YU-CHE LIN, EUGENE SU, YAN-HONG CHEN, and SHRUTI SHARMA

AOI Laboratory
