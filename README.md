# Handwritten Digit Recognizer

- A machine learning project that recognizes handwritten digits (0-9) from images
- Compares three models: logistic regression, random forest and a multilayer perceptron (MLP)
- The best model, the MLP, scored 0.96425 on Kaggle
- Built with Python, scikit-learn and Jupyter Notebook

## Sample Predictions

![Sample predictions on test images](images/predictions.png)

## Why This Project

- Reading handwritten numbers is useful for postal codes, bank cheques and forms
- MNIST is a well-known starting point for computer vision
- Shows how an image can be turned into numbers that a model learns from
- Shows how to compare models using more than accuracy

## What It Does

- Takes a 28x28 grayscale image of a digit, stored as 784 pixel values
- Predicts which digit from 0 to 9 it shows
- Compares the three models on images held out from training
- Creates a submission file for Kaggle

## Dataset

- [Digit Recognizer](https://www.kaggle.com/competitions/digit-recognizer) competition on Kaggle
- 42,000 labelled training images and 28,000 unlabelled test images
- Fairly balanced classes, from 3,795 to 4,684 images per digit
- No missing values
- Not included in this repository because of its size

![Sample digits](images/sample_digits.png)

## Approach

- **Exploration:** checked missing values, class balance and sample images
- **Preprocessing:** scaled pixel values from 0-255 to 0-1
- **Models:**
  - Logistic regression (`max_iter=50`)
  - Random forest (100 trees)
  - MLP (one hidden layer of 64 neurons, `max_iter=20`)
- **Evaluation:**
  - Stratified 80/20 train/validation split
  - Accuracy, precision, recall, F1 score and a confusion matrix

## Results

- Evaluated on a validation set of 8,400 images (20% of the training data)
- Precision, recall and F1 are macro averages over the ten digits

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic regression | 0.9157 | 0.9146 | 0.9144 | 0.9144 |
| Random forest | 0.9639 | 0.9635 | 0.9636 | 0.9635 |
| MLP | 0.9657 | 0.9657 | 0.9653 | 0.9654 |

<p>
  <img src="images/accuracy_comparison.png" width="32%" alt="Accuracy comparison">
  <img src="images/precision_comparison.png" width="32%" alt="Precision comparison">
  <img src="images/recall_comparison.png" width="32%" alt="Recall comparison">
</p>

**Confusion matrix for digit 7 against all others (MLP)**

<img src="images/confusion_matrix_2x2.png" width="50%" alt="Confusion matrix for digit 7">

## Project Structure

```
digit-recognizer/
├── data/                        # dataset(not commited)
├── images/                      # charts and sample images
├── notebooks/
│   └── digit_recognizer.ipynb   # exploration, training and evaluation
├── requirements.txt
└── README.md
```

## Tech Stack

- Python, pandas, NumPy
- scikit-learn, Matplotlib
- Jupyter Notebook, Git

## Challenges and What I Learned

- **Slow training:** logistic regression took several minutes, so I limited its iterations
- **File paths:** the notebook sits in a subfolder, so data is loaded with `../data/`
- **Large files in Git:** my push timed out until I excluded the data and virtual environment

## Limitations and Future Work

- The models treat pixels as separate values and ignore the image's 2D shape
- Results come from a single train/validation split
- Logistic regression and the MLP stopped at their iteration limits before converging
- Next steps:
  - Build a convolutional neural network (CNN)
  - Use cross-validation and tune hyperparameters
  - Add a Streamlit app for drawing a digit and predicting it

## Author

- **Trisha Mallick**
- [GitHub](https://github.com/trisha273)
- [LinkedIn](https://www.linkedin.com/in/trisha-mallick-316784304/)
