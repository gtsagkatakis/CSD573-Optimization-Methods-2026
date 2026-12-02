## Homework 2: pre-computed embeddings

Three embedding sets for Homework 2. Each `.npz` file has the same layout:

- `X`: float32, shape (m, n), one embedding per row
- `y`: int64, shape (m,), class index or score
- `class_names`: names for the values of `y`
- `source`: one line on where the data came from

| File | Data | Embedding | m × n | Target |
|---|---|---|---|---|
| `cifar10_clip_vitb32.npz` | CIFAR-10 images, 600 per class | OpenCLIP ViT-B/32 | 6000 × 512 | 10 classes |
| `eurosat_aef.npz` | EuroSAT Sentinel-2 patches | AlphaEarth, mean-pooled | <m> × 64 | 10 land-cover classes |
| `fine_food_reviews.npz` | Amazon fine-food reviews | OpenAI text embedding | 1000 × 1536 | score 1 to 5 |

Load a set:

    import numpy as np, urllib.request
    url = "https://raw.githubusercontent.com/gtsagkatakis/CSD573-Optimization-Methods-2026/main/<folder>/eurosat_aef.npz"
    urllib.request.urlretrieve(url, "data.npz")
    d = np.load("data.npz")
    X, y, class_names = d["X"], d["y"], d["class_names"]

Notes:

- The files are not split. Make your own training, validation and test sets.
- The features are not scaled.
- `fine_food_reviews` has fewer samples than features, and its scores are imbalanced
  (most reviews are a 5). Use `y` as it is for regression, or `y - 1` as a class index.

Sources: EuroSAT-Embed (Corley et al., CC-BY-4.0, hf.co/datasets/isaaccorley/eurosat-embed);
OpenAI Cookbook (`examples/data/fine_food_reviews_with_embeddings_1k.csv`);
CIFAR-10 (Krizhevsky, 2009), embedded with OpenCLIP (`laion2b_s34b_b79k`).
