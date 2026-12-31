# Pneumonia Detection from Chest X-rays

In this project, I built a CNN that looks at a chest X-ray and predicts whether it is **NORMAL** or **PNEUMONIA**.

## Dataset
[Chest X-ray Images](https://drive.google.com/file/d/1PmJmdqX7pFK5z2mDv-PnfQEoFDYe_nCI/view?usp=sharing) with 5,216 training and 624 test images.

The `val` folder had only 16 images, so I used 15% of the training data for validation.

## What I did
- Resized the images to 256×256 and scaled the pixels to 0–1
- Added light augmentation (rotation, zoom, contrast, brightness)
- Built a CNN with 4 convolution layers
- Used class weights, since there are many more pneumonia images
- Used early stopping to keep the best model

## Results on test data

| Class | Precision | Recall | F1-score |
|---|---|---|---|
| Normal | 0.96 | 0.47 | 0.63 |
| Pneumonia | 0.76 | 0.99 | 0.86 |

**Accuracy: 79%**

The model missed only 4 of 390 pneumonia cases, but it also marked 124 of 234 normal X-rays as pneumonia. Validation accuracy was about 98%, so it does much worse on the test images.

## What I'd improve
- Try transfer learning
- Reduce the false alarms
- Test on X-rays from other sources

## How to run
Open the notebook in Google Colab, turn on the GPU, add the dataset to your Drive, update `zip_path` and run all cells.

## Note
This is a learning project and should not be used for medical diagnosis.
