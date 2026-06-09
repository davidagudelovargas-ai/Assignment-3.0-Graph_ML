# Assignment 3.0 — Graph Machine Learning (GML)

## Goal
Classify the **Building-Ground Relationship (BGR)** of an architectural model using Graph Neural Networks.

## Project structure

```
Assignment 3.0 Graph_ML/
├── S06-13A GML Creating BGR Graph - STUDENT.ipynb   ← Phase 1: build the graph
├── S06-13  GML Graph Classification.ipynb           ← Phase 2: train and predict
├── bgr_model.pt                                     ← pre-trained model
├── bgr_dataset_my_rhino/                            ← dataset exported from Rhino
│   ├── graphs.csv
│   ├── nodes.csv
│   ├── edges.csv
│   └── meta.yaml
└── Reports/                                         ← assignment documentation
```

## Workflow (two phases)

| Phase | Notebook | Input | Output |
|-------|----------|-------|--------|
| 1 | S06-13A | 4 OBJ files from Rhino | `bgr_dataset_my_rhino/` (CSV) |
| 2 | S06-13  | CSV + `bgr_model.pt` | BGR class prediction |

## BGR classes (Building-Ground Relationship)

| Label | Type |
|-------|------|
| 0 | Separation |
| 1 | Separation with Plinth |
| 2 | Adherence |
| 3 | Adherence with Plinth |
| 4 | Interlock |

## Main dependencies
`topologicpy >= 0.9.33`, `torch`, `torch_geometric`, `pandas`, `pyyaml`, `plotly`, `scikit-learn`
