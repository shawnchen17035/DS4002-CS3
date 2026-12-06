# Does Your Car Have a Good Side?

**Jian-siang (Shawn) Chen (tfn2cg)**  
DS4002 | Fall 2026 | University of Virginia  
Professor Peter Alonzi and TA Naman Patel

## Case Study Overview

Imagine you are a junior data analyst at an online automotive marketplace. Your company wants to automatically classify vehicles as sedans, SUVs or pickup trucks, but customers photograph their vehicles from different angles.

In this case study, you will investigate whether front, side and rear photographs differ in how accurately a computer vision model can identify a vehicle's body type. You will use your findings to recommend whether the company should prioritize a particular photographic viewpoint.

## Repository Contents

| Item | Description |
| --- | --- |
| [Hook](Hook.pdf) | Introduces the business scenario, research question and deliverable. |
| [Rubric](Rubric.pdf) | Outlines the assignment requirements and expectations. |
| [Data](Data/) | Dataset access and documentation for the vehicle photographs. |
| [Scripts](Scripts/) | Starter code for exploring the data, training an image classification model and evaluating its performance. |
| [Supplemental Materials](Supplemental%20Materials/) | Readings introducing relevant computer vision and machine learning concepts. |

## Getting Started

1. Read the hook and rubric to understand the scenario and expectations.
2. Review the supplemental materials to familiarize yourself with image classification and model evaluation.
3. Follow the dataset access instructions in the Data folder. The dataset contains 2,580 images from 860 vehicle listings, with one front, side and rear photograph per listing.
4. Open the starter notebook in the Scripts folder using Google Colab. Follow the setup instructions and use a GPU runtime if available.
5. Explore the data, work with the ResNet-18 classification model and compare its performance across the three viewpoints. Use the provided data partitions and consider the effect of class imbalance when evaluating results.
6. Prepare your analytical report with supporting visualizations, limitations and a business recommendation.

## Learning Objectives

- Explore and interpret an image dataset.
- Understand how a pretrained image classification model can be adapted to a new task.
- Evaluate classification performance across different photographic viewpoints.
- Communicate findings and translate them into a practical business recommendation.

## Acknowledgments

This educational case study is adapted from Project 3 by Jian-siang (Shawn) Chen and Zichen Luo in DS4002, Fall 2026. The vehicle photographs originate from the DVM-CAR dataset. The original dataset is licensed under CC BY-NC 4.0; its license applies separately from the repository's code license.
