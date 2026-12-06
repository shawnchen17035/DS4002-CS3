# Supplemental Materials

Read the following two resources before working through the starter notebook. No previous computer vision experience is required.

## 1. Introductory reading

**IBM — [What Is Computer Vision?](https://www.ibm.com/think/topics/computer-vision)**

This article introduces computer vision, image classification, neural networks and practical applications. Consider how an online marketplace might use a classifier to identify vehicle body types and why photographs of the same object may contain different visual information.

[PDF copy](IBM_Computer_Vision.pdf)

**Questions to consider**
- How does image classification differ from object detection?
- What visual features might help distinguish sedans, SUVs and pickup trucks?
- What could make an image classifier perform poorly in a real marketplace?

## 2. Technical reading

**Sasank Chilamkurthy — [Transfer Learning for Computer Vision Tutorial](https://docs.pytorch.org/tutorials/beginner/transfer_learning_tutorial) (PyTorch)**

This tutorial demonstrates how to adapt a pretrained neural network, including ResNet-18, to a new image classification task. Focus on data preparation, pretrained weights, fine-tuning, training and validation. You do not need to reproduce the tutorial's separate example dataset.

[PDF copy](PyTorch_Transfer_Learning.pdf)

**Questions to consider**
- Why use a pretrained model rather than train from scratch?
- What is the purpose of transforming and augmenting images?
- Why must training and evaluation data remain separate?

## Optional reference

**Google Machine Learning Crash Course — [Classification: Accuracy, Recall, Precision, and Related Metrics](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall)**

Consult this reference if you need help interpreting recall, classification errors or the limitations of ordinary accuracy on imbalanced data. In the starter notebook, balanced accuracy averages recall across the three vehicle classes.

The two required readings are linked above; use the original articles for the printed supplemental materials. The optional reference is not a third required reading.
