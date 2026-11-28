# DANASTAMP

**A Dataset for Determining the Chronological Order of Intersecting Pen Strokes and Stamp Impressions**

DANASTAMP contains 240 original RGB photographs of intersections between blue or black pen strokes and stamp impressions. The first release (v1.0.0) included a ground-truth deposition-order label for every photograph in the `order` column of `labels.csv`: `pen_first` (98 photographs) or `stamp_first` (142 photographs). The task is to predict which mark was applied first from the image. The unit of evaluation is one original photograph, including when several intersections are extracted from it.

Download the [dataset (ZIP)](https://github.com/alirza-ghrbni/DANASTAMP/releases/download/v1.1.0/DANASTAMP-Labeled.zip) from the [v1.1.0 release](https://github.com/alirza-ghrbni/DANASTAMP/releases/tag/v1.1.0). Photo paths in `labels.csv` are relative to the extracted archive.

## Dataset creators

[Alireza Ghorbani Koundoghdi](https://github.com/alirza-ghrbni), [Davood Keykhosravi](https://github.com/davoodsig), and Seyed Nadi Mohamed Khosroshahi jointly created DANASTAMP.

## Reading the layer labels

At a crossing, the first mark applied is the bottom layer and the second is the top layer. In v1.1.0, the photo folders and the `bottom_layer` and `top_layer` columns express the same order labels supplied in v1.0.0. Both versions contain the same 240 photographs with the same order label for each image.

| Photo folder | Bottom layer (first) | Top layer (second) |
|---|---|---|
| `photos/pen_bottom_stamp_top/` | Pen stroke | Stamp impression |
| `photos/stamp_bottom_pen_top/` | Stamp impression | Pen stroke |

Within each folder, `black/` and `blue/` identify the pen color. In `labels.csv`, `bottom_layer` and `top_layer` give the same information for each individual photograph. Folder and CSV labels are intended for inspection and scoring. The blind inference workflow reads the anonymous images in `kaggle/Test24.zip`.

## Labels and fixed splits

| Order | Meaning | Pen color | Train | Validation | Internal test | Holdout | Total |
|---|---|---|---:|---:|---:|---:|---:|
| `pen_first` | Pen applied first, stamp on top | Black | 23 | 12 | 4 | 6 | 45 |
| `pen_first` | Pen applied first, stamp on top | Blue | 28 | 14 | 5 | 6 | 53 |
| `stamp_first` | Stamp applied first, pen on top | Black | 44 | 21 | 7 | 6 | 78 |
| `stamp_first` | Stamp applied first, pen on top | Blue | 35 | 18 | 5 | 6 | 64 |
| **Total** | | | **130** | **65** | **21** | **24** | **240** |

## Files

- `photos/` contains 240 original JPEGs (3840 × 2160 pixels). The numeric filenames were assigned in shuffled order for this release. The image bytes match the acquisition files.
- `labels.csv` contains one row per original photo. Use `file` to open the image, `order` as the target, and `pen_color` for subgroup analysis. The `split` values are `train`, `valid`, `test`, and `holdout`.
- `source_id` links a photo to the prepared experiment. `visual_group` identifies known related photos. `blind_id` links the 24 holdout photos to their anonymous test IDs. `sha256` is the digest of the original JPEG bytes. Identifiers and filenames are for joining records. The classifier takes image pixels as input.
- `kaggle/Data.zip` contains prepared intersection crops from the 216 development photos and their manifests. Each crop is resized to 100 × 100 RGB pixels. The training split includes rotated and noise-augmented variants. Validation and internal test use base crops.
- `kaggle/Test24.zip` packages the same 24 holdout photographs under anonymous IDs with a separate answer key. The Kaggle archives are alternative representations of the photos already listed in the table.
- `kaggle/Model.ipynb` runs the accompanying DINOv3 ConvNeXt Tiny triplet model. Attach the two inner ZIPs as Kaggle inputs, import the notebook, enable Internet, and give the notebook access to an `HF_TOKEN` with read access to the gated backbone. The notebook selects the checkpoint on validation macro-F1 and writes photo-level predictions before reading the holdout answer key.

## Reading the originals

After extracting the release, run the following from the directory containing this README.

```python
import csv
from PIL import Image

with open("labels.csv", newline="", encoding="utf-8") as stream:
    records = list(csv.DictReader(stream))

sample = next(row for row in records if row["split"] == "train")
with Image.open(sample["file"]) as image:
    print(image.size, sample["order"], sample["pen_color"])
```

## Evaluation scope

For reproducibility, keep all crops and augmented variants of each photograph in its assigned partition. Known visual groups are disjoint across partitions. Physical sheet identifiers are incomplete, so independence across all physical sheets has not been verified. The crop coordinates in the development manifest were proposed by the automated intersection detector.

The 24-photo holdout came from the same collection. Its results were inspected before a subsequent model revision and the set was evaluated again. Report this history when describing results from the accompanying experiment. A fresh collection of sheets is needed for an independent evaluation of the revised method.
