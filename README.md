
#  Plant Disease Classification with ResNet50

<!--
Project title:
- Clearly states the task (Plant Disease Classification)
- Clearly states the model (ResNet50)
- Concise and professional, suitable for recruiters and engineers
-->

This project implements an **end-to-end computer vision pipeline** for plant and crop disease classification using **PyTorch** and **transfer learning with a pretrained ResNet50 model**.

<!--
One-sentence summary:
- "end-to-end" shows this is a complete ML pipeline
- Mentions both framework (PyTorch) and method (transfer learning)
-->

---

##  Project Overview

<!--
This section answers the key questions:
What is the problem? How is it solved? With what tools?
-->

- **Task**: Multi-class image classification of plant and crop diseases  
- **Model**: ResNet50 pretrained on ImageNet  
- **Framework**: PyTorch  
- **Training Strategy**: Transfer Learning (classification head training + optional fine-tuning)  
- **Evaluation Metric**: Classification Accuracy  

---

##  Project Structure

<!--
Clear project structure demonstrates engineering discipline
-->

```text
archive/
│── 01_model_training.ipynb   # Dataset loading, model training, and evaluation
│── 140_crops_list.txt        # Class names and label mapping
│── .gitignore                # Excludes virtual environment, datasets, and model weights
│── README.md                 # Project documentation