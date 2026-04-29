# Cross-City Semantic Segmentation: Potsdam to Vaihingen

This project implements a cross-city semantic segmentation pipeline for high-resolution aerial imagery. A U-Net model with a ResNet34 encoder is trained on the ISPRS Potsdam dataset and evaluated on the ISPRS Vaihingen dataset to study cross-city generalization and domain shift.

The main goal is to analyze how well a semantic segmentation model trained on one city can generalize to another city with different visual patterns, object distributions, and urban structure.

## Project Overview

Semantic segmentation assigns a class label to every pixel in an image. In this project, the model segments aerial images into six land-cover classes:

1. Impervious surface
2. Building
3. Low vegetation
4. Tree
5. Car
6. Clutter / background

The model is trained on Potsdam image patches and evaluated in two settings:

- In-domain validation on Potsdam
- Cross-city testing on Vaihingen

This makes the project more challenging than a standard single-dataset segmentation task because the test city has a different distribution from the training city.

## Dataset

This project uses the ISPRS 2D Semantic Labeling datasets:

- Potsdam dataset for training and validation
- Vaihingen dataset for cross-city testing

The original large aerial images were converted into smaller patches for model training and evaluation.

## Dataset Preparation

The notebook organizes the raw ISPRS image and mask files, pairs images with their corresponding ground-truth masks, extracts patches, and saves patch metadata.

Patch summary used in this project:

| City      |      Split | Number of Patches |
| --------- | ---------: | ----------------: |
| Potsdam   |      Train |              3000 |
| Potsdam   | Validation |               700 |
| Vaihingen |       Test |              1000 |

The input patch size used for training is 256 x 256.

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

## Training Setup

| Parameter       |                             Value |
| --------------- | --------------------------------: |
| Framework       |                           PyTorch |
| Model           |                             U-Net |
| Encoder         |                          ResNet34 |
| Encoder weights |                          ImageNet |
| Image size      |                         256 x 256 |
| Batch size      |                                 8 |
| Epochs          |                                12 |
| Optimizer       |                             AdamW |
| Learning rate   |                              1e-4 |
| Weight decay    |                              1e-4 |
| Loss            | 0.5 Cross-Entropy + 0.5 Dice Loss |
| Hardware        |                  Google Colab GPU |

## Evaluation Metrics

The following metrics were used:

- Pixel Accuracy
- Mean Intersection over Union, mIoU
- Mean F1-score
- Per-class IoU
- Per-class Precision
- Per-class Recall
- Per-class F1-score
- Confusion matrix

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

## Vaihingen Cross-City Predictions

These examples show model predictions on Vaihingen test patches. This is the cross-city evaluation setting, where the model is tested on a city that was not used for training.

![Vaihingen Cross-City Prediction 1](assets/vaihingen_cross_city_prediction_1.png)

![Vaihingen Cross-City Prediction 2](assets/vaihingen_cross_city_prediction_2.png)

## Per-Class Observations

On Potsdam validation, the model performs strongly on classes such as building, car, impervious surface, tree, and low vegetation. The clutter/background class is more difficult because it is visually diverse and less consistent.

On Vaihingen test data, the performance decreases for most classes due to domain shift. Building and tree remain relatively stronger compared with other classes, while low vegetation, car, and clutter/background become more challenging.

This behavior is expected in cross-city semantic segmentation because aerial images from different cities may have different resolutions, lighting conditions, building styles, vegetation patterns, and object distributions.

## Project Structure

- README.md
- requirements.txt
- .gitignore
- notebooks/
  - Cross_City_Semantic_Segmentation.ipynb
- assets/
  - loss_curve.png
  - miou_curve.png
  - vaihingen_test_confusion_matrix.png
  - potsdam_validation_prediction_1.png
  - potsdam_validation_prediction_2.png
  - vaihingen_cross_city_prediction_1.png
  - vaihingen_cross_city_prediction_2.png
- results/
  - training_history.csv
  - final_summary_results.csv
  - per_class_metrics.csv

## How to Run

The notebook was developed and tested in Google Colab with GPU acceleration.

Steps:

1. Open the notebook in Google Colab.
2. Enable GPU from Runtime -> Change runtime type -> Hardware accelerator.
3. Mount Google Drive.
4. Install the required Python packages.
5. Prepare the ISPRS Potsdam and Vaihingen datasets.
6. Run the notebook cells sequentially.
7. Train the U-Net model.
8. Evaluate the model on Potsdam validation and Vaihingen test sets.
9. Generate metrics, plots, prediction visualizations, and confusion matrix.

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

## Notes

The trained model checkpoint is not included in this repository because checkpoint files can be large. The repository focuses on the notebook implementation, evaluation results, metrics, and visual outputs.

The raw ISPRS dataset files are not included in this repository. Users should download the datasets separately and follow the notebook instructions to organize and preprocess the data.

## Conclusion

This project demonstrates a complete cross-city semantic segmentation workflow. A U-Net model with a ResNet34 encoder was trained on Potsdam and evaluated on both Potsdam validation and Vaihingen test data.

The results show strong in-domain performance on Potsdam and a clear performance drop on Vaihingen, highlighting the challenge of domain shift in remote sensing semantic segmentation. This makes the project more advanced than a simple single-domain segmentation task because it includes cross-city evaluation, per-class analysis, and visual interpretation of model predictions.
