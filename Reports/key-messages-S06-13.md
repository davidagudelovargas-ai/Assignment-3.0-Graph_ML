# Key Messages — S06-13: GML Graph Classification

## What does this notebook do?
It trains a **GraphSAGE** model to classify building graphs into 5 BGR classes,  
and predicts the class of a new graph (built in S06-13A).

---

## Two phases

### Phase 1 — Training

| Step | Action |
|------|--------|
| 1 | Load CSV dataset with `PyG.ByCSVPath()` |
| 2 | Set hyperparameters with `pyg.SetHyperparameters()` |
| 3 | Train with `pyg.Train()` |
| 4 | Plot loss curves with `pyg.PlotHistory()` |
| 5 | Evaluate on validation and test sets (`Validate()` / `Test()`) |
| 6 | Plot confusion matrices per split |
| 7 | Save model with `pyg.SaveModel()` → `bgr_model.pt` |

### Phase 2 — Prediction
1. Load the dataset exported from S06-13A.
2. Load the pre-trained model: `pyg_2.LoadModel("bgr_model.pt")`.
3. Set all data as test: `split=(0.0, 0.0, 1.0)`.
4. Predict with `pyg_2.Predict()` → label + confidence score.

---

## Model architecture

| Parameter | Value |
|-----------|-------|
| Convolution | GraphSAGE (`sage`) |
| Hidden layers | (128, 128) |
| Activation | ReLU |
| Dropout | 0.20 |
| Batch Norm | ✓ |
| Residual | ✓ |
| Global pooling | Mean |
| Optimizer | AdamW (lr=1e-3, wd=1e-4) |
| Max epochs | 50 (early stopping patience=12) |

---

## Output classes

| Pred | Label |
|------|-------|
| 0 | Separation |
| 1 | Separation with Plinth |
| 2 | Adherence |
| 3 | Adherence with Plinth |
| 4 | Interlock |

---

## Important notes
- The split is **80/10/10** (train/val/test), grouped by label.
- Cells 13, 14, 16, 17, 20, 21, 22, 23, 24 fail in Phase 2 because `dataset_dir` points to the instructor's path — **change it to `bgr_dataset_my_rhino/`**.
- The main metric is **accuracy** + confusion matrix per split.
