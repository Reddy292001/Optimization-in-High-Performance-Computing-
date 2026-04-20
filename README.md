# HPC Data Locality Benchmark

This repository contains a Colab notebook that demonstrates a simple and important optimization idea used in high-performance computing (HPC): **improving data locality by choosing a better data structure layout**.

The notebook compares two ways of storing and updating the same particle data:

- **AoS-like version (Array of Structures style)** using a Python **list of dictionaries**
- **SoA-like version (Structure of Arrays style)** using **NumPy arrays**

The goal is to show how contiguous, array-based storage can improve performance and reduce memory overhead for numerical workloads.

---

## Notebook File

- `HPC_Data_Locality_Benchmark_Colab.ipynb`

This notebook is designed to run in **Google Colab** or any Jupyter environment with Python 3.

---

## What the Notebook Covers

The notebook is organized into clear sections:

1. **Introduction to data locality in HPC**
2. **Building two data-structure versions**
   - list of dictionaries
   - NumPy arrays
3. **Simulation step for both versions**
4. **Benchmarking runtime**
5. **Estimating memory usage**
6. **Contiguous vs non-contiguous NumPy experiment**
7. **Plotting and visualizing results**
8. **Result interpretation**

---

## Main Idea

In HPC, performance depends not only on the algorithm, but also on how data is stored in memory.

A data layout with better locality can help because:

- nearby values are stored close together in memory
- CPU caches are used more efficiently
- bulk numerical operations run faster
- memory overhead is reduced

In this notebook, the **NumPy SoA-like version** is expected to perform better than the **Python AoS-like version** because NumPy stores numerical data in compact contiguous arrays and supports efficient vectorized operations.

---

## How to Run

### Option 1: Google Colab

1. Open Google Colab
2. Upload `HPC_Data_Locality_Benchmark_Colab.ipynb`
3. Run the cells from top to bottom

### Option 2: Local Jupyter Notebook

Make sure you have Python 3 installed, then install the required packages:

```bash
pip install numpy matplotlib
```

After that, open the notebook in Jupyter and run all cells.

---

## Output of the Notebook

The notebook generates:

- runtime comparison between the two implementations
- memory usage comparison
- contiguity experiment results
- bar charts for performance and memory
- a short text summary that can be used in a report

---

## Files and Techniques Used

### Data Structures Compared

**Version 1: AoS-like**
- Python list of dictionaries
- flexible, but object-heavy
- slower for large numerical updates

**Version 2: SoA-like**
- NumPy arrays for `x`, `y`, `vx`, and `vy`
- compact and contiguous storage
- faster for vectorized numerical workloads

### Optimization Technique Demonstrated

The notebook demonstrates **data locality optimization**, which is a common performance optimization approach in HPC.

This technique improves execution by storing related values in a layout that is more cache-friendly and efficient for repeated numerical operations.

---

## Educational Purpose

This notebook was created as part of an assignment on **Optimization in High-Performance Computing**.

It provides a simple prototype that connects theory from HPC performance studies with a practical Python implementation.

The implementation is intentionally small and easy to understand, while still showing a meaningful performance difference between two data structure choices.

---

## Notes

- Runtime results may vary depending on the machine or Colab session.
- Larger particle counts make performance differences easier to observe.
- The memory estimate for the list-of-dictionaries version is approximate because Python objects include hidden interpreter overhead.
- The notebook also shows that **non-contiguous array views** may perform worse than contiguous arrays in some operations.

---

## Suggested Use in Report

This notebook can support a report section on:

- data structure optimization in HPC
- cache-friendly layouts
- data locality and memory efficiency
- performance comparison between object-heavy and array-based implementations
- lessons learned from practical benchmarking in Python

---

## Author

Add your name, course, instructor, and GitHub link here before submission.

Example:

- **Name:** Your Name
- **Course:** Course Name
- **Instructor:** Instructor Name
- **GitHub:** Your repository link

