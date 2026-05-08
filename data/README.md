# Dataset

The raw image data is **not stored in this repository** because the full dataset
is ~several hundred MB. Download it separately and place it here before running
the notebook.

## Expected folder structure

After downloading, the `data/` directory should look like this:

```
data/
├── train/          # 6,443 images across 17 class subdirectories
│   ├── Beet Armyworm/
│   ├── Black Hairy/
│   ├── Cutworm/
│   ├── Field Cricket/
│   ├── Jute Aphid/
│   ├── Jute Hairy/
│   ├── Jute Red Mite/
│   ├── Jute Semilooper/
│   ├── Jute Stem Girdler/
│   ├── Jute Stem Weevil/
│   ├── Leaf Beetle/
│   ├── Mealybug/
│   ├── Pod Borer/
│   ├── Scopula Emissaria/
│   ├── Termite/
│   ├── Termite odontotermes (Rambur)/
│   └── Yellow Mite/
├── val/            # 412 images (same 17 subdirectories)
└── test/           # 379 images (same 17 subdirectories)
```

## Source

**Dataset:** Jute Pest Classification dataset (17 classes, ~7,234 JPEG images).

Search for "Jute Pest" on [Kaggle](https://www.kaggle.com) to find the original
dataset. Once downloaded, extract it so that `data/train`, `data/val`, and
`data/test` match the structure above.

## Notes

- Images are resized to **224 × 224 pixels** inside the notebook.
- Labels are inferred from the subdirectory names (one folder = one class).
- The train/val/test split is already provided in the downloaded archive.
