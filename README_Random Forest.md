# Random Forest – Student Pass/Fail Prediction

## Project Description
This project uses the **Random Forest Classifier** algorithm to predict whether a student will pass or fail based on their study hours and attendance percentage.

The model is trained using a student performance dataset and predicts the result for new student inputs.

## Technologies Used
- Python
- Pandas
- Matplotlib
- Scikit-learn
- Gradio
- Jupyter Notebook

## Dataset
**Dataset:** `student_performance.csv`

The dataset contains three columns:

| Column | Description |
|---|---|
| study_hours | Number of hours studied |
| Attendance | Student attendance percentage |
| result | 1 = Pass, 0 = Fail |

## Machine Learning Algorithm
**Random Forest Classifier**

Model parameters:
- Number of estimators: 3
- Criterion: Gini
- Maximum depth: 2
- Bootstrap: True
- Random state: 0

## Project Features
- Train a Random Forest classification model.
- Predict student pass or fail results.
- Visualize individual decision trees.
- Display bootstrap sample data.
- Interactive prediction using Gradio.
- Accept study hours and attendance as inputs.

## How to Run

1. Install the required libraries:

```bash
pip install pandas matplotlib scikit-learn gradio
```

2. Download or clone this repository.

3. Place `student_performance.csv` in the required working directory.

4. Open `RAMDOM_FOREST_TREE.ipynb` in Jupyter Notebook or Google Colab.

5. Run all cells to train the model and launch the prediction interface.

## Prediction Example

**Input:**
- Study Hours: 5
- Attendance: 40%

**Output:**
- PASS or FAIL (based on the trained model)

## Project Purpose
This project was developed to understand and practice Random Forest Classification, model training, prediction, decision-tree visualization and interactive machine learning applications.

## Author
Kathiravan R
