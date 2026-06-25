# Image Classification System using Custom CNN, Sobel Edge Enhancement, and Transfer Learning

##  Project Overview
This repository contains the complete implementation of an image classification system developed as a course project for **CSE 425**. 

>  **Note:** This project was developed strictly for academic and course-related evaluation purposes. It is **not** a published research paper.

The project explores and compares different deep learning methodologies for image classification on a target dataset. Specifically, it evaluates the impact of traditional computer vision feature enhancement (Sobel Edge Detection) alongside modern deep learning techniques (Custom CNN architectures and Transfer Learning with ResNet50).

---

## 🛠️ What We Did (Project Details)

In this project, we executed a complete machine learning pipeline—from data preprocessing to model evaluation. The core components of our work include:

### 1. Data Preprocessing & Feature Enhancement
* **Target Dataset:** Structured and analyzed the dataset (referenced in `Dataset.html` / `Dataset1.html`).
* **Sobel Edge Detection:** Applied Sobel filters to the input images as a preprocessing step to explicitly highlight structural boundaries and enhance edge features before feeding them into the network.

### 2. Model Development & Architectures
We implemented and compared three distinct modeling approaches:
* **Custom CNN Architecture:** Built a Convolutional Neural Network from scratch to establish a baseline performance on our specific dataset.
* **Feature-Enhanced Custom CNN:** Integrated the Sobel-filtered images into our custom pipeline to analyze whether manual edge enhancement improves feature learning.
* **Transfer Learning (ResNet50):** Fine-tuned a pretrained ResNet50 model to leverage powerful, large-scale features learned on ImageNet and compared its performance against our custom models.

### 3. Performance Evaluation
* Evaluated classification accuracy, loss curves, and computational efficiency across all trained models.
* Documented comprehensive comparative analysis in the final project deliverables.

---

##  Repository Structure

```text
├── All_Codes/                      # Jupyter Notebooks containing the code for preprocessing, training, and testing
├── Output_Folder/                  # Stored model weights, evaluation plots, and performance metrics
├── Dataset.html / Dataset1.html    # Documentation/views of the target dataset
├── CSE-425-Presentation-Slide.pptx # Final presentation slides used for the course defense
├── CSE425-Final_Report_main_pdf.pdf# Complete academic report detailing the methodology, experiments, and results
└── README.md                       # Project overview and documentation
