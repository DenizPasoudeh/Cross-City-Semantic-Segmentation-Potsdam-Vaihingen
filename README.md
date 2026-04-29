# Cross-City Semantic Segmentation: Potsdam to Vaihingen

This project implements a cross-city semantic segmentation pipeline for high-resolution aerial imagery. A U-Net model with a ResNet34 encoder is trained on the ISPRS Potsdam dataset and evaluated on the ISPRS Vaihingen dataset to study cross-city generalization and domain shift.

The main goal is to analyze how well a semantic segmentation model trained on one city can generalize to another city with different visual patterns, object distributions, and urban structure.

The model is trained on Potsdam image patches and evaluated in two settings:

- In-domain validation on Potsdam
- Cross-city testing on Vaihingen

This makes the project more challenging than a standard single-dataset segmentation task because the test city has a different distribution from the training city.

## Dataset

This project uses the ISPRS 2D Semantic Labeling datasets:

- Potsdam dataset for training and validation
- Vaihingen dataset for cross-city testing

The original large aerial images were converted into smaller patches for model training and evaluation.

## Model

The model is a U-Net segmentation network with a ResNet34 encoder.

Main model components:

- U-Net encoder-decoder architecture
- ResNet34 encoder
- ImageNet pretrained encoder weights
- Skip connections between encoder and decoder
- Multi-class segmentation output
- PyTorch implementation
- segmentation-models-pytorch library

## Loss Function

The model was trained using a combined loss:

- 0.5 Cross-Entropy Loss
- 0.5 Dice Loss

Cross-Entropy helps with pixel-wise class prediction, while Dice Loss improves segmentation overlap between predicted masks and ground-truth masks.

## Main Results

| Dataset            | City      | Setting                   |   Loss | Pixel Accuracy | Mean IoU | Mean F1 |
| ------------------ | --------- | ------------------------- | -----: | -------------: | -------: | ------: |
| Potsdam validation | Potsdam   | In-domain validation      | 0.2950 |         0.8936 |   0.7224 |  0.8158 |
| Vaihingen test     | Vaihingen | Cross-city generalization | 1.1257 |         0.4441 |   0.2774 |  0.3996 |

The model performs well on the Potsdam validation set, achieving a validation mIoU of 0.7224. However, the performance drops on the Vaihingen test set, where the mIoU is 0.2774. This drop demonstrates the effect of cross-city domain shift in aerial image segmentation.

## Training Curves

The loss curve shows the training and validation loss across epochs.

![Loss Curve](assets/loss_curve.png)

The mIoU curve shows the segmentation performance improvement during training.

![mIoU Curve](assets/miou_curve.png)

## Cross-City Confusion Matrix

The normalized confusion matrix below shows the class-level prediction behavior on the Vaihingen test set.

![Vaihingen Test Confusion Matrix](assets/vaihingen_test_confusion_matrix.png)

## Potsdam Validation Predictions

These examples show model predictions on Potsdam validation patches, which come from the same city domain used during training.

![Potsdam Validation Prediction 1](assets/potsdam_validation_prediction_1.png)

![Potsdam Validation Prediction 2](assets/potsdam_validation_prediction_2.png)

## Per-Class Observations

On Potsdam validation, the model performs strongly on classes such as building, car, impervious surface, tree, and low vegetation. The clutter/background class is more difficult because it is visually diverse and less consistent.

On Vaihingen test data, the performance decreases for most classes due to domain shift. Building and tree remain relatively stronger compared with other classes, while low vegetation, car, and clutter/background become more challenging.

This behavior is expected in cross-city semantic segmentation because aerial images from different cities may have different resolutions, lighting conditions, building styles, vegetation patterns, and object distributions.

## Requirements

The main Python libraries used in this project are:

- torch
- torchvision
- segmentation-models-pytorch
- albumentations
- torchmetrics
- opencv-python
- rasterio
- matplotlib
- pandas
- numpy
- tqdm

All required packages are listed in requirements.txt.

