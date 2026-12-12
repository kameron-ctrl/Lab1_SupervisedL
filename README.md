# Supervised Learning: Rat, Dog, or Lion?

**Author:** Kameron Benjamin
**Course:** CAP 4620 Artificial Intelligence, Florida A&M University
**Date:** 08.08.26
**Environment:** NRP JupyterHub, Python 3 (ipykernel)

## Project Description
This project shows how supervised learning works. A model is trained on
animals whose answers (labels) we already know, and then it predicts the
label of animals it has never seen.

![Supervised learning diagram](figures/00_supervised_learning_diagram.png)

## Project Structure
```
Lab1_SupervisedL/
├── data/      # generated datasets and predictions (CSV)
├── figures/   # plots exported from the notebook (PNG)
├── models/    # trained model (.joblib) and model card (.json)
├── README.md
└── SupervisedL.ipynb
```

## Data
The dataset is **synthetic**: it is generated with NumPy (`np.random.seed(42)`),
with 50 examples per animal class (200 animals in total).

| Feature | Meaning |
|---|---|
| `weight_kg` | body weight in kilograms |
| `height_cm` | shoulder height in centimeters |
| `tail_to_body` | tail length divided by body length |

**Label:** `animal` (Rat, Dog, Lion, spider)

| File | Description |
|---|---|
| `data/animals_full.csv` | all generated animals (features + label) |
| `data/train.csv` | training split (70%) |
| `data/test.csv` | test split (30%), hidden during training |
| `data/predictions.csv` | test animals with true vs. predicted label |

## Method
1. Separate features (`X`) from labels (`y`).
2. Split into training (70%) and test (30%) data with `stratify=y`.
3. Train a `DecisionTreeClassifier` (`max_depth = 3`, `random_state = 42`).
4. Predict the test data and evaluate with accuracy, a classification report
   and a confusion matrix.

## Model
| File | Description |
|---|---|
| `models/decision_tree.joblib` | the trained Decision Tree |
| `models/model_info.json` | model settings and test accuracy |

Load it with:
```python
import joblib
model = joblib.load("models/decision_tree.joblib")
```

## Results
**Test accuracy: 100%** (60 of 60 test animals, `max_depth = 3`)

![Labeled data](figures/01_labeled_data_scatter.png)
*Each dot is an animal. The classes sit in different regions of the plot.*

![Decision tree](figures/02_decision_tree.png)
*The yes/no rule(s) the model learned. First split feature: height_cm, then tail_to_body (spider vs. Rat) and weight_kg (Dog vs. Lion).*

![Confusion matrix](figures/03_confusion_matrix.png)
*Rows = true animal, columns = predicted animal. Every test animal lands on the diagonal, so no classes were confused.*

## Discussion
1. **Why do we need labels?** The computer needs labels as a grader needs an answer key. Without them the computer has no way of knowing what each animal is or check whether it's correct or not.
2. **What would the model predict for a cat, and why is that a problem?** It would most likely say dog or maybe even rat because it can only pick from the 3 animal choices. "I don't know" isn't a choice it has. 
3. **Which feature did the tree use first, and why?** It used height (cm) first. Spiders and rats are under about 21 cm tall and dogs and lions are taller, so one question splits the four animals into two clean pairs. Then tail ratio separates spider from rat, and weight separates dog from lion.
4. **How does `max_depth` affect accuracy?** With `max_depth = 1` the tree can ask only one question (height ≤ 20.9 cm), which gives just two answers for four animals. Test accuracy drops to **50%** (30 of 60): every dog is predicted as a lion and every rat as a spider. With `max_depth = 3` (depth 2 is already enough) it can ask follow-up questions and gets **100%** (60 of 60). A deeper tree can separate more classes, but too much depth on noisy data can lead to overfitting.

## How to Run
1. Open the project on the NRP JupyterHub.
2. Open `SupervisedL.ipynb` and choose **Run → Run All Cells**.
3. The final cells save the data to `data/` and the model to `models/`.

## Requirements
`numpy`, `pandas`, `matplotlib`, `scikit-learn`, `joblib`