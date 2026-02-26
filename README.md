# Hybrid Sentiment Classification using Automated Labeling and CNN

This repository contains the implementation of our study on hybrid sentiment classification using automated sentiment labeling models (VADER, RoBERTa, and XLNet) combined with Convolutional Neural Networks (CNN).

The study evaluates performance across four social media datasets representing public health crises (Monkeypox and Coronavirus), geopolitical conflict (Russia–Ukraine), and psychological content (Students’ Anxiety and Depression).

## Datasets

All datasets used in this study are publicly available from Kaggle. The experiments were conducted on English-language Twitter data across multiple domains to ensure cross-domain evaluation and robustness analysis.

## Methodology Overview

The experimental pipeline begins with text preprocessing, including emoji translation, URL and username removal, stopword filtering, and normalization. The cleaned text is then automatically labeled using three established sentiment models: VADER, RoBERTa, and XLNet. These labeled datasets are subsequently used to train a Convolutional Neural Network (CNN) with embedding, convolutional, pooling, and softmax layers. Model performance is evaluated using accuracy, macro precision, macro recall, and macro F1-score under an 80/20 stratified train–test split with fixed random seeds to ensure reproducibility.

## Reproducibility

All preprocessing scripts, labeling procedures, and CNN training implementations are included in this repository to support transparent and reproducible experimentation.

## Contact

MD Saiful Islam  
Email: 2002047@icte.uftb.ac.bd
