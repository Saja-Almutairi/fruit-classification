# Fresh vs Rotten Fruit Classification

A computer vision system that looks at a photo of an apple, banana or orange and decides whether it is **fresh** or **rotten**. It covers the full path from raw images to a working web app.

![The web app classifying a rotten banana](app.png)

## Results

Tested on 900 images the model had not seen:

| Model | Accuracy | Rotten recall | Rotten predicted as fresh |
| --- | --- | --- | --- |
| KNN | 93.0% | 91.8% | 37 |
| SVM (baseline) | 94.6% | 93.3% | 30 |
| **SVM (tuned)** | **95.8%** | **96.2%** | **17** |

The most serious mistake is calling a rotten fruit fresh, because it could reach a customer. Tuning the model cut this mistake from 30 cases to 17.

## How it works

1. **Pre-processing:** resize to 128 × 128, Gaussian blur, and convert from BGR to HSV.
2. **Segmentation:** separate the fruit from the background with GrabCut. It was chosen over Otsu thresholding, which failed on colored backgrounds.
3. **Feature extraction:** describe each fruit with 44 numbers covering color, dark spots and GLCM texture.
4. **Classification:** compare SVM and KNN, then tune the SVM with 5-fold cross-validation (C = 100, gamma = 0.1).
5. **Deployment:** a Gradio web app that shows the prediction, the response time and the segmented fruit.

![Otsu compared with GrabCut on a yellow background](segmentation.png)

## Dataset

[Fruits Fresh and Rotten for Classification](https://www.kaggle.com/datasets/sriramr/fruits-fresh-and-rotten-for-classification) from Kaggle. The project uses a balanced sample of 3,000 training images and 900 test images across six classes.

![One sample from each class](samples.png)

## Tools

Python, OpenCV, scikit-image, scikit-learn, Gradio, Google Colab

## Run it

Open `fruit_classification.ipynb` in Google Colab and run the cells in order. The notebook downloads the dataset and saves the features and the model to your Google Drive.

## Limitations

- Apples are the hardest fruit: the baseline SVM reached 89.7% on apples, against 97.3% on bananas and 96.7% on oranges.
- The dataset has rotated and noisy copies of some images, which may slightly raise the accuracy.

## Next steps

- Add features that measure small dark spots.
- Remove duplicate images.
- Compare with a CNN.

## About

Course project in Multimedia Data Analysis , built by a team of three.
