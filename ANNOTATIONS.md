# DC²A · Occluded-Duke image annotations

This package provides per-image annotations for the Occluded-Duke training split. Each entry contains role descriptions, occlusion labels and available bounding boxes. The package excludes images, test annotations, identity tables and tracking references.

[Download annotations](https://github.com/Disenchanted0423/DC2A/raw/refs/heads/main/occ-duke-annotations.zip) · SHA-256 `288f753d5351f7525ca86ab1b5de4046e27b9a46c91cf7f9899fcb455505f3f4`

## Match a training crop

Use the exact original JPEG basename including its extension. Hash the UTF-8 bytes without the parent directory or a newline. Use the resulting key to look up the image in `train.jsonl`.

```python
import hashlib
import json
from pathlib import Path

root = Path("occ-duke-annotations")
with (root / "train.jsonl").open(encoding="utf-8") as f:
    annotations = {r["key"]: r for r in map(json.loads, f)}

def annotation_for(image_path):
    name = Path(image_path).name
    return annotations[hashlib.sha256(name.encode("utf-8")).hexdigest()]
```

The keys are pseudonymous. Anyone with matching filenames can link annotations to images. Appearance and geometry may also support linkage. Follow the benchmark's access and use conditions.

## Coverage

| Unit | Count |
|:--|--:|
| Training identities | 702 |
| Training crops | 15,618 |
| Available target boxes | 15,488 |
| Crops with bystander regions | 824 |
| Bystander regions | 835 |

The counts describe different types of supervision. A missing box indicates unavailable geometry.

## Reading the annotations

The target description can incorporate appearance cues verified in other views. The occlusion label and role descriptions provide context for interpreting which visible cues belong to the target.

- **Geometry.** Image size is stored as `[width, height]`. Boxes use crop-local pixel coordinates `[x_min, y_min, x_max, y_max]` with exclusive upper bounds.
- **Occlusion.** The four states distinguish confirmed occlusion (`confirmed`), an earlier signal without current confirmation (`legacy_only`), an unresolved judgment (`uncertain`) and no reported occlusion (`none_reported`). Keep uncertain cases separate when deriving binary labels.
- **Structure.** `train.jsonl` contains one annotation per image, sorted by key. The manifest lists SHA-256 checksums for the annotation file and this guide.
- **Public version.** Some captions were edited to remove incidental details. Sixty background descriptions are null after filtering. Skip missing descriptions when computing text supervision. The released text differs from the original training inputs.

Please follow the original dataset's access and use conditions and credit the Occluded-Duke benchmark (Miao et al., *Pose-Guided Feature Alignment for Occluded Person Re-Identification*, ICCV 2019).

[Annotation prompts](PROMPTS.md) · [Back to DC²A](README.md)
