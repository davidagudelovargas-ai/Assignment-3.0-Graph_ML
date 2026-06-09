# Key Messages — S06-13A: Creating BGR Graph

## What does this notebook do?
It converts a Rhino model (4 OBJ files) into an **adjacency graph** and exports it as CSV files for training or predicting with a GNN.

---

## Steps and key messages

### 1. Import OBJ files
- **4 OBJ files** are imported from `SUPPORT_DIR`:  
  `ground.obj`, `columns.obj`, `offices.obj`, `core.obj`
- Each file matches one layer of the Rhino model.

### 2. Assign categories (cell_type)
Cells are tagged using the BGR taxonomy from the course:

| cell_type | Name | Color |
|-----------|------|-------|
| 0 | ground | green |
| 2 | column | blue |
| 3 | office | yellow |
| 4 | core | red |

> **Note:** type 1 (plinth) is not modelled directly; it comes from the separation logic.

### 3. CellComplex (topological merge)
- All cells are merged with `Topology.SelfMerge(Cluster.ByTopologies(...))`.
- The result is a `CellComplex` that keeps the real adjacencies of the building.

### 4. Transfer dictionaries
- `selectors` (internal vertices with attributes) copy `cell_type`, `cell_name` and `cell_color` to each cell of the model.

### 5. Adjacency graph
- `Graph.ByTopology(model)` builds the graph.
- Each **node** = one cell; each **edge** = adjacency between cells.
- **One-hot features** (`feature_00`…`feature_04`) are added to encode `cell_type`.

### 6. Export CSV
- `Graph.ExportToCSV()` writes `graphs.csv`, `nodes.csv`, `edges.csv` to `bgr_dataset_my_rhino/`.
- The `label` in `graphs.csv` must be set manually if you know the real BGR class.

### 7. Connect with S06-13
- The exported dataset is used in **S06-13** to predict with the pre-trained model `bgr_model.pt`.

---

## Common errors
- OBJ objects without closed cells → `cells_from_obj_objects()` returns an empty list.
- `missing_cell_type` > 0 → some graph vertices have no label; check adjacencies in Rhino.
