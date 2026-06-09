# Oral Summary — Assignment 3.0: Graph Machine Learning

> Guide for a 3–5 minute presentation. Read or paraphrase in order.

---

## Opening (30 sec)

"This assignment uses **Graph Machine Learning** to automatically classify the relationship between a building and the ground. Instead of images or tables, the model learns from **graphs**: structures that show how the parts of a building are connected to each other."

---

## The problem (30 sec)

"There are 5 types of building-ground relationship — from *Separation* to *Interlock* — that describe how the building volume sits on, separates from, or mixes with the ground plane. Classifying them by hand needs expert knowledge. The idea is that a neural network can learn those patterns from adjacency graphs."

---

## Phase 1: building the graph (1 min)

"In the first notebook, we take the Rhino model and export four layers as OBJ files: ground, columns, offices, and core. With `TopologicPy` we merge those geometries into a `CellComplex` — a topological structure where each cell knows which other cells it touches. Then we turn that `CellComplex` into a graph: each node is a cell, each edge is an adjacency. We give each node a *one-hot* feature vector that encodes its type. Finally, we export the graph as three CSV files: `graphs.csv`, `nodes.csv`, and `edges.csv`."

---

## Phase 2: classifying (1 min)

"In the second notebook, we load that CSV dataset into a `PyG` object and train a **GraphSAGE** network with two hidden layers of 128 dimensions. GraphSAGE collects features from the neighbors of each node, and a global *mean pooling* step turns the whole graph into one single vector that goes into the classifier. We train for up to 50 epochs with *early stopping* and check results with confusion matrices per split."

---

## Result (30 sec)

"The pre-trained model `bgr_model.pt` is ready to predict new buildings. When we give it the graph of my Rhino model, it returns a label — for example, `0: Separation` — together with a confidence score. This tells us, in a computational way, what type of building-ground relationship the design has."

---

## Closing (30 sec)

"What is interesting about this approach is that the model does not work with images or coordinates: it works with **topological relationships**. This makes it independent of the scale or orientation of the building. It is a step towards tools that can evaluate design decisions directly from the 3D model."

---

*Estimated time: ~4 minutes at a calm reading pace.*
