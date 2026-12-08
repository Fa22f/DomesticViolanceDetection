# DomesticViolanceDetection
# Domestic Violence Detection from Audio

This repository contains research code from my master's thesis on detecting
domestic violence through audio processing and deep learning.

## Project Overview

The project explores audio-based classification of violent and non-violent
speech using a one-dimensional Convolutional Neural Network (CNN).

CNN-extracted features are also used with Support Vector Machine (SVM) and
XGBoost classifiers.

## Dataset

The study used a labeled dataset created from English-language films and videos.
The dataset contains 143 labeled samples.

The audio files are divided into segments for model training and evaluation.
The dataset itself is not included in this repository.

## Reported Results

The following results are the average of 10 runs reported in my master's thesis.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| CNN | 95.2% | 93.1% | 96.0% | 94.6% |
| CNN + SVM | 96.4% | 93.14% | 97.41% | 95.2% |
| CNN + XGBoost | 96.9% | 93.4% | 98.4% | 95.9% |

## Code

The research notebook used in this study is available in this repository:

- `domestic_violence_audio_classification.ipynb`

The notebook contains the implementation of CNN, CNN-SVM,
and CNN-XGBoost models.

The dataset is not included in this repository.

## Limitations

The dataset was created from film and video content and is limited in size.
The results should not be interpreted as evidence that the system is ready
for real-world domestic violence detection.

## Research Context

This work was completed as part of my master's thesis in Information
Technology Engineering at Shiraz University of Technology.
