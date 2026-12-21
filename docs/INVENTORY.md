# Repository inventory (pre-cleanup)

Snapshot of every tracked file on `master` at commit `c219db0` (2019-01-08), taken 2026-12-21 before the cleanup.
All metrics below are copied from the notebooks' saved cell outputs; nothing was re-run.

## How the accuracy figures were produced

- Validation ran every 10 or 20 training steps (`print_every`) over the **whole** `histo_data/valid` folder. That folder is a separate split that was prepared locally before upload to Google Drive.
- **Peak** = the highest `Validation Accuracy` printed anywhere in the run. **Last** = the final evaluation printed before the run stopped. **Min-loss** = the evaluation with the lowest validation loss. The model was checkpointed at this point.
- Cross-entropy notebooks average per-batch accuracy. BCE notebooks count correct predictions at a 0.5 sigmoid threshold and divide by `counter*64`, which slightly under-counts when the last batch is partial.
- No notebook reports AUC, the Kaggle competition metric.

## Files

Identical-hash groups: **A**, **B**, **C**, **D** (same SHA-256 means byte-identical).

| # | Path | Size | SHA-256 | Group |
|---|------|-----:|---------|:-----:|
| 1 | `CEL_2class_2layer_V5.ipynb` | 4,632,291 | `fe66cb7d4b8d43ad2dec7c953406f3c5fdd4741552fb4f1b9fbb1fd73bbec8e9` | A |
| 2 | `CEL_2class_2layer_V5 (1).ipynb` | 4,632,291 | `fe66cb7d4b8d43ad2dec7c953406f3c5fdd4741552fb4f1b9fbb1fd73bbec8e9` | A |
| 3 | `.ipynb_checkpoints/CEL_2class_2layer_V5-checkpoint.ipynb` | 116,843 | `a2fde8d4d1dd25b2f2c2652dd47131c9280cc77eb7137eec041b025cbf6b267f` | |
| 4 | `Kaggle_update_histo.ipynb` | 2,585,929 | `2db08a968ce61524d2eb30501f0e2d092b35bbd1b7f2e31a27b7c7b43a8f0451` | |
| 5 | `Kaggle_update_histo (1).ipynb` | 2,585,929 | `faa61fa5278ee4351b96d8bf3d99b06ccd0dfdf5b2872f1483b7d07504cd1975` | |
| 6 | `Still_working_Kaggle_update_histo.ipynb` | 4,662,356 | `7a9d94bb0602b80d8fd851040554aba638abc2575c701a8152fa0cb2897d1c8d` | |
| 7 | `bce_soft_Kaggle_update_histo.ipynb` | 54,379 | `a1cebda449b5b4668b7608bc65b194f31515366b41c5e475277fa21c92f0f7c9` | |
| 8 | `updated_bce_2_soft_Kaggle_update_histo.ipynb` | 4,628,467 | `256de07ddd054ba2387b035fe82dd01d88618bc412e9cf0ce1677df6a7a0eb75` | |
| 9 | `updated__bce_2_soft_Kaggle_update_histo.ipynb` | 69,012 | `6128986bf40fb5e588bb3dfab1f346c0c623b7caf01a1be6a8f080629bd96a36` | |
| 10 | `histo_colab_2.ipynb` | 2,688,275 | `49533a7108ff7b0437a81ed5a88a25ca98ea6d5a2ac4ef4442c6770bf6ec93de` | B |
| 11 | `histo_colab_2_BCE.ipynb` | 2,688,275 | `49533a7108ff7b0437a81ed5a88a25ca98ea6d5a2ac4ef4442c6770bf6ec93de` | B |
| 12 | `.ipynb_checkpoints/histo_colab_2_BCE-checkpoint.ipynb` | 2,688,275 | `49533a7108ff7b0437a81ed5a88a25ca98ea6d5a2ac4ef4442c6770bf6ec93de` | B |
| 13 | `.ipynb_checkpoints/histo_colab_2-checkpoint.ipynb` | 475,178 | `c712495cb279a4949bde19eb6de746c3a36a5983e1f3a57c6dd371bcb3b5c918` | |
| 14 | `hist_colab.ipynb` | 476,518 | `1f634e36c0879484e8d5f046de56fae1f0bdc4411f847293597f65be24929f27` | C |
| 15 | `.ipynb_checkpoints/hist_colab-checkpoint.ipynb` | 476,518 | `1f634e36c0879484e8d5f046de56fae1f0bdc4411f847293597f65be24929f27` | C |
| 16 | `BCELoss_V2.ipynb` | 1,189,786 | `fffa84b039314b6ef047ae9db0fd843e97fe6efb707839db313858b645422d43` | |
| 17 | `histo_colab_2_BCE (1).ipynb` | 1,189,182 | `1095e1673aef83800e73c7f82faaf85b153e2a395ded14e81048a245fa9ff15f` | D |
| 18 | `.ipynb_checkpoints/BCELoss_V2-checkpoint.ipynb` | 1,189,182 | `1095e1673aef83800e73c7f82faaf85b153e2a395ded14e81048a245fa9ff15f` | D |
| 19 | `.ipynb_checkpoints/histo_colab_2_BCE (1)-checkpoint.ipynb` | 1,189,100 | `c968815b71172a05bc7fd50c0eb0d52ffc5c01c9ff135614d70da88a3ccbb075` | |
| 20 | `Kaggle_CNN_Cancer_Detection.ipynb` | 301,374 | `4798d0c953d4f09ad921adbff2e42dd59c85cbdd7c390c7c63b9ec0e5cfaae6c` | |
| 21 | `Kaggle_CNN_Cancer_Detection (1).ipynb` | 309,231 | `338c45fda6a2abbc51c08ef2e98f39bf606104c501cccf7b37d19f382f52062f` | |
| 22 | `Kaggle_CNN_Cancer_detection .ipynb` | 389,230 | `d2c7857635bb4db0fe93e380126cf8e70bd7d5c6572ec427e2a34d44771bb914` | |
| 23 | `.ipynb_checkpoints/Kaggle_CNN_Cancer_Detection-checkpoint.ipynb` | 18,722 | `ecdfaae9b4d876994f2a1a7f491f448025792ceb37cc6e9b2f19f9531beb6983` | |
| 24 | `.ipynb` | 375,244 | `6023d3139dc58d7bf9c9779f34d82923c7ed14ac6b18eac1dedd0f2673c1a575` | |
| 25 | `Test Score.ipynb` | 6,170 | `d767b3570975401f3890aa8cb452cbbaba1a9ac5682f7fd2ac92d512ca8eb93e` | |
| 26 | `model_checkpoint_bce_sig_86.pth` | 94,394,217 | `65cd4bc37df343edb0d77ed5ba2c10b4534e1a236b081f125d5bfd4e480b4844` | |
| 27 | `README.md` | 2,563 | `a19583294bb1e0b141721e84392a6347386ca7c62b918b8b469510aa48d94c7c` | |

## Notebook details

All transfer-learning notebooks freeze the pretrained backbone (`requires_grad = False`), train only the new head, and use ImageNet normalization `[0.485, 0.456, 0.406] / [0.229, 0.224, 0.225]`.

### Transfer-learning runs with results

| Notebook | Backbone, head | Loss | Optimizer | Input | Epochs (set / reached) | Peak val acc (exact line) | Min-loss line |
|---|---|---|---|---|---|---|---|
| `CEL_2class_2layer_V5.ipynb` | ResNet50, 2048→2048→2 | `nn.CrossEntropyLoss` | SGD lr 0.005, momentum 0.99 | Resize 224; rotation, flip, color jitter | 10 / 10 | `Epoch: 7/10..  Training Loss: 0.406..  Validation Loss: 0.353..  Validation Accuracy: 0.862` | `Epoch: 3/10..  Training Loss: 0.380..  Validation Loss: 0.334..  Validation Accuracy: 0.859` |
| `Kaggle_update_histo.ipynb` | ResNet50, 2048→1 | `nn.BCELoss` on `sigmoid(output)` | SGD lr 0.005, momentum 0.99 | Resize 224 | 10 / 8 (stopped) | `Epoch: 6/10..  Training Loss: 0.555..  Validation Loss: 0.390..  Validation Accuracy: 0.857` | `Epoch: 5/10..  Training Loss: 0.391..  Validation Loss: 0.327..  Validation Accuracy: 0.856` |
| `Still_working_Kaggle_update_histo.ipynb` | VGG19, 25088→4096→4096→1 | `nn.BCELoss` on sigmoid | SGD lr 0.01, momentum 0.99 | Resize 224 | 10 / 1 (stopped) | `Epoch: 1/10..  Training Loss: 0.024..  Validation Loss: 0.394..  Validation Accuracy: 0.816` | same line |
| `histo_colab_2.ipynb` | ResNet18, 512→512→512→128→2 + LogSoftmax | `nn.NLLLoss` | Adam lr 0.005 | Resize 224 | 150 / 28 (stopped) | `Epoch: 8/150..  Training Loss: 0.476..  Validation Loss: 0.451..  Validation Accuracy: 0.796` | `Epoch: 12/150..  Training Loss: 0.475..  Validation Loss: 0.449..  Validation Accuracy: 0.791` |
| `BCELoss_V2.ipynb` | ResNet18, 512→512→128→2 | `nn.BCELoss` | SGD lr 0.01 | Resize 224 | 150 / 1 (stopped) | `Epoch: 1/150..  Training Loss: 0.656..  Validation Loss: 0.685..  Validation Accuracy: 0.505` | same line |
| `updated_bce_2_soft_Kaggle_update_histo.ipynb` | ResNet50, 2048→2 | `nn.BCELoss` + Softmax | SGD lr 0.01, momentum 0.99 | Resize 224 | 50 / 1 (diverged) | `Epoch: 1/50..  Training Loss: 0.691..  Validation Loss: 0.720..  Validation Accuracy: 0.766` | last line: `Validation Loss: 13.820..  Validation Accuracy: 0.498` |
| `hist_colab.ipynb` | Ambiguous: cell 20 builds `resnet18`, but the head is sized for 1920 features (DenseNet201's width) and is assigned to `model.classifier`. Cells were run out of order. | `nn.NLLLoss` | Adam lr 0.02 | CenterCrop 32 (train) | 100 / 95 | Two inconsistent metrics, `accuracy` and `accuracy2`, e.g. `Epoch: 95 ... accuracy: 0.751  accuracy2: 0.721` | `Epoch: 2 ... Validation Loss: 0.513069  accuracy: 0.757  accuracy2: 0.814` |

### Other notebooks

| Notebook | What it is |
|---|---|
| `bce_soft_Kaggle_update_histo.ipynb` | ResNet50, BCE + Softmax, 10 epochs set. Training cell has no epoch output. |
| `updated__bce_2_soft_Kaggle_update_histo.ipynb` | Copy of #8 with `print_every = 1` and a broken `img.transpose(img, ...)` call. Two eval lines, the best `Validation Accuracy: 0.772`. |
| `Kaggle_CNN_Cancer_Detection.ipynb` and its ` (1)` / checkpoint variants | Early custom 3-conv CNN, NLLLoss, Adam lr 0.00075, 25 epochs set. No training results saved. The `.ipynb` variant mixes in a `pytorch final/flower_data` path. |
| `Kaggle_CNN_Cancer_detection .ipynb` (trailing space), `.ipynb` | Local Windows data-prep notebooks: they split `train_labels.csv` into `train/0`, `train/1`, `valid/0` and `valid/1` folders. No model results; one ends in a `RuntimeError: Found 0 files`. |
| `Test Score.ipynb` | **Not histopathology.** It is a Udacity flower-classifier scoring template (102 classes, `/home/workspace`, "at least 20% accuracy") that loads `DN201_lr00075_961.pth`. The `densenet121` line is commented out, and there is no saved score output. |

### Model file

`model_checkpoint_bce_sig_86.pth` (94 MB, added in commit `fb5df6b` on 2019-01-06). Its pickle strings show `torchvision.models.resnet` with `Bottleneck`, `BCELoss`, and a head made of `fc.hidden_1` only. This matches `Kaggle_update_histo.ipynb` (ResNet50, BCE/sigmoid, peak 0.857).

## Duplicates

**Byte-identical (same SHA-256):**
- A: `CEL_2class_2layer_V5 (1).ipynb` = `CEL_2class_2layer_V5.ipynb`
- B: `histo_colab_2_BCE.ipynb` = `histo_colab_2.ipynb` = `.ipynb_checkpoints/histo_colab_2_BCE-checkpoint.ipynb`. Despite its name, `histo_colab_2_BCE.ipynb` uses **NLLLoss/Adam, not BCE**.
- C: `.ipynb_checkpoints/hist_colab-checkpoint.ipynb` = `hist_colab.ipynb`
- D: `histo_colab_2_BCE (1).ipynb` = `.ipynb_checkpoints/BCELoss_V2-checkpoint.ipynb`

**Near-duplicates** (the most complete version in each set is in bold):
- **`Kaggle_update_histo.ipynb`** vs `Kaggle_update_histo (1).ipynb`: identical cell sources and outputs; only the JSON formatting differs.
- **`BCELoss_V2.ipynb`** vs D vs checkpoint #19: a two-line difference (`ps_output` wrapper); the outputs are the same.
- **`CEL_2class_2layer_V5.ipynb`** vs its checkpoint #3: the checkpoint is the pre-"Fixed Image Issue" save from commit `eef3e42`, and it has no image outputs.
- **`updated_bce_2_soft_Kaggle_update_histo.ipynb`** vs `updated__bce_…` and `bce_soft_…`: the same experiment line; `updated_` has the most outputs.
- **`Kaggle_CNN_Cancer_Detection.ipynb`** vs ` (1)`, the checkpoint, ` detection .ipynb` and `.ipynb`: the same early-CNN lineage plus local data prep.

## The old README claim

The README says "Still working Kaggle Update is most recent with 86% at 70K tested". The saved outputs of `Still_working_Kaggle_update_histo.ipynb` (VGG19) peak at **0.816** after one epoch. The "max 86.1 percent after 70K images" commit message (`aaed07d`) is the commit that added `Kaggle_update_histo.ipynb` (ResNet50 + BCE), whose saved outputs peak at **0.857**. No saved output shows 0.861 for that notebook. The highest saved value in the repository is **0.862**, in `CEL_2class_2layer_V5.ipynb` (ResNet50 + cross-entropy, commit `eef3e42`, "86% With 20K training images").
