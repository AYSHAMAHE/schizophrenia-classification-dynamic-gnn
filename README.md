# Schizophrenia Classification Using Dynamic Functional Connectivity and Attention-Based Graph Neural Networks

## Project Overview

This project focuses on classifying Schizophrenia and Healthy Controls using functional connectivity matrices derived from brain imaging data.

It uses Graph Attention Networks (GATv2) and Transformer-based temporal attention to analyse brain connectivity patterns and classify the input into two categories:

- Schizophrenia
- Healthy Control

The project also provides a web application where users can upload a connectivity matrix image and obtain a prediction with visual explanations.

## Project Objectives

- Analyse functional connectivity patterns in the brain.
- Convert connectivity matrix images into numerical matrices.
- Construct brain connectivity graphs.
- Apply attention-based graph neural networks.
- Capture pseudo-dynamic variations in connectivity.
- Compare static and dynamic model performance.
- Visualise important brain regions and temporal attention.

## Methodology

1. **Image Preprocessing:** Uploaded connectivity images are resized to 116 × 116 and converted into numerical matrices.
2. **Graph Construction:** Brain regions are represented as nodes, and their connectivity strengths are represented as edges.
3. **Pseudo-Dynamic Generation:** Multiple connectivity windows are generated using controlled Gaussian perturbations.
4. **Graph Attention Network:** GATv2 learns important relationships between brain regions.
5. **Temporal Attention:** A Transformer encoder analyses information across multiple pseudo-dynamic windows.
6. **Classification:** The model predicts Schizophrenia or Healthy Control.
7. **Visualisation:** Attention regions, connectivity patterns and prediction results are displayed.

## Technologies Used

- Python
- PyTorch
- PyTorch Geometric
- Flask
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- HTML
- CSS

## Project Structure

```text
schizophrenia-classification-dynamic-gnn/
│
├── app.py
├── app_config.py
├── config.py
├── explain.py
├── graph_builder.py
├── image_to_matrix.py
├── inference.py
├── model.py
├── models.py
├── predict_single.py
├── pseudo_dynamic.py
├── requirements.txt
├── test_inference.py
├── utils.py
│
├── templates/
├── static/
├── checkpoints/
├── test_results/
└── single_result/
```

## How to Run the Project

**Step 1: Clone the repository**

```bash
git clone https://github.com/AYSHAMAHE/schizophrenia-classification-dynamic-gnn.git
```

**Step 2: Navigate to the project directory**

```bash
cd schizophrenia-classification-dynamic-gnn
```

**Step 3: Install the required dependencies**

```bash
pip install -r requirements.txt
```

**Step 4: Run the Flask application**

```bash
python app.py
```

**Step 5:** Open the local application in your web browser and upload a connectivity matrix image to obtain a prediction.

## Project Team

**Developed by:**

- Akshaja M Bharadwaj – B.E. Computer Science and Engineering
- Amruth K – B.E. Computer Science and Engineering
- Aysha S – B.E. Computer Science and Engineering
- Jeevitha S – B.E. Computer Science and Engineering

**Project Guide:** Prof. Divya S J

**Institution:** Global Academy of Technology, Bengaluru

**Academic Year:** 2026–2027

## Note

The pseudo-dynamic connectivity windows are generated through controlled perturbations of static connectivity matrices. They approximate temporal variations and do not represent actual time-resolved fMRI measurements.

This project is developed for academic and research purposes. Its predictions are experimental and are not intended for clinical diagnosis.
