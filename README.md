# Histopathologic Cancer Detection — Transfer Learning Comparison (2019)

My first deep learning project, built between December 2018 and January 2019, about four months after I returned to programming. It is a binary classifier that detects metastatic tissue in histopathology image patches from the Kaggle *Histopathologic Cancer Detection* competition. The models were trained with PyTorch on Google Colab GPUs.

## What I built

- **Data pipeline:** split Kaggle's labelled training images into class folders for train and validation. Loaded them with `torchvision.datasets.ImageFolder`, resized them to 224×224 and applied ImageNet normalization. Notebooks 01–03 augmented the training set with rotation, horizontal flips and color jitter. Notebook 04 instead cropped the central 32×32 region, the area that determines the Kaggle label.
- **Transfer learning:** took ImageNet-pretrained ResNet50, ResNet18 and VGG19 backbones, froze them, and trained custom fully connected classifier heads on top.
- **Loss comparison:** compared two output designs on the same ResNet50 backbone: a two-class head with cross-entropy, and a single-logit head with sigmoid and binary cross-entropy (BCE).
- **Training loop:** evaluated on the full validation set at regular intervals during training, and saved a checkpoint whenever validation loss improved.

## Results

Peak validation accuracy printed in each notebook's saved outputs, from the original runs:

| Model | Loss | Best validation accuracy | Notebook |
|---|---|---:|---|
| ResNet50 | Cross-entropy (2 classes) | **0.862** | [`01_resnet50_crossentropy.ipynb`](notebooks/01_resnet50_crossentropy.ipynb) |
| ResNet50 | BCE with sigmoid (1 logit) | 0.857 | [`02_resnet50_bce_sigmoid.ipynb`](notebooks/02_resnet50_bce_sigmoid.ipynb) |
| VGG19 | BCE with sigmoid (1 logit) | 0.816 | [`03_vgg19_bce.ipynb`](notebooks/03_vgg19_bce.ipynb) |
| ResNet18 | NLL with log-softmax (2 classes) | 0.796 | [`04_resnet18_nll.ipynb`](notebooks/04_resnet18_nll.ipynb) |

Only the ResNet50 cross-entropy run completed all of its planned epochs. The VGG19 figure comes from its first epoch.

The trained ResNet50 BCE weights are attached to the [`v2019-retrospective` release](https://github.com/gtm12357/Histo_cancer/releases/tag/v2019-retrospective). [`docs/INVENTORY.md`](docs/INVENTORY.md) records the exact output line behind each number, plus the pre-cleanup file inventory.

## Repository layout

```
notebooks/
  01_resnet50_crossentropy.ipynb
  02_resnet50_bce_sigmoid.ipynb
  03_vgg19_bce.ipynb
  04_resnet18_nll.ipynb
docs/INVENTORY.md      # provenance of every result and the original file list
requirements.txt
```

## What I'd do differently today (2026)

- Report ROC AUC, the competition metric, alongside accuracy, and score the official test set.
- Use a stratified train/validation split with fixed random seeds so that runs are reproducible and comparable.
- Add augmentation suited to histology: vertical flips, 90° rotations and stain/color normalization.
- Fine-tune the deeper backbone layers with a learning-rate schedule instead of training only the head.
- Track experiments with versioned configs instead of copying notebooks for each variant.
- Keep model weights and data out of git, using releases or an artifact store.
- Package the pipeline as tested Python modules, with notebooks used only for exploration.

## Limitations

These are historical notebooks and are not maintained. The results are validation-set figures from the original runs, not competition test scores. The notebooks installed PyTorch 0.4.1 and Pillow 5.3.0 on Colab and read their data from Google Drive, so rerunning them will need older version pins or code updates.

---

Current work: [github.com/gtm12357](https://github.com/gtm12357) · [denovoinnovationsgroup.com](https://denovoinnovationsgroup.com)
