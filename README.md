
# Machine Learning Mini Projects

A collection of beginner-friendly machine learning projects developed using Python and scikit-learn.

This repository contains two small classification systems exploring how machine learning can transform numerical input data into meaningful, user-friendly predictions.

## Projects

### 1. Smart Irrigation Warning System

**Notebook:** [Farmer_warning_for_irrigation.ipynb](Farmer_warning_for_irrigation.ipynb)

**Objective:** Develop a simple machine learning prototype to predict whether irrigation may be required based on environmental conditions.

**Input Features:**

- Soil moisture (%)
- Temperature (°C)
- Humidity (%)

**Machine Learning Model:** Decision Tree Classifier (`max_depth=3`)

**Dataset:** 6 manually defined, labeled samples.

**Prediction Output:**

- `need_watering` — The model predicts watering is needed.
- `no_need_watering` — The model predicts watering is not needed.

**Example:**

```text
Soil_moisture: 30
Temperature: 30
Humidity: 30

Output: need_watering
```

**Implementation:**

The system creates a small labeled dataset, trains a Decision Tree Classifier, accepts environmental values from the user, and generates a watering recommendation.

**Technologies:** Python, scikit-learn, Google Colab

---

### 2. Student Academic Risk Prediction System

**Notebook:** [student_at_risk_on_track.ipynb](student_at_risk_on_track.ipynb)

**Objective:** Build a simple machine learning prototype that classifies a student's academic status based on study habits and academic indicators.

**Input Features:**

- Study hours
- Attendance percentage
- Assignment scores

**Machine Learning Model:** Decision Tree Classifier (`max_depth=3`)

**Dataset:** 5 manually defined, labeled samples.

**Prediction Output:**

- `AT RISK` — The model predicts the student may require additional academic support.
- `ON TRACK` — The model predicts the student is on track.

**Example:**

```text
Enter the number of study hours: 5
Enter the attendance percentage: 80
Enter the assignment scores: 80

System output: ON TRACK
```

**Implementation:**

The system uses labeled examples to train a Decision Tree Classifier. A Python function accepts new student information and converts the model prediction into a readable academic status.

**Technologies:** Python, scikit-learn, Google Colab

---

## Machine Learning Workflow

Both projects follow a similar development process:

1. Define the problem and input features.
2. Prepare a small labeled dataset.
3. Create a Decision Tree Classifier.
4. Train the model using `fit()`.
5. Make predictions using `predict()`.
6. Convert numerical outputs into user-friendly messages.
7. Accept new inputs through a Python function.

## Technologies and Skills

| Area | Tools and Concepts |
|---|---|
| Programming | Python |
| Machine Learning | Supervised Learning, Classification |
| Algorithm | Decision Tree Classifier |
| Library | scikit-learn |
| Development Environment | Google Colab, Jupyter Notebook |
| Python Concepts | Lists, Functions, Conditional Statements, User Input |
| ML Workflow | Data Preparation, Training, Inference |

## How to Run

The projects can be executed using Google Colab or a local Jupyter Notebook environment.

### Option 1: Google Colab

- [Open Smart Irrigation Warning System](https://colab.research.google.com/github/imam10709526/machine-learning-mini-projects/blob/main/Farmer_warning_for_irrigation.ipynb)
- [Open Student Academic Risk Prediction](https://colab.research.google.com/github/imam10709526/machine-learning-mini-projects/blob/main/student_at_risk_on_track.ipynb)

Open a notebook, run the code cells in order, and enter the requested values.

### Option 2: Local Python Environment

Clone the repository:

```bash
git clone https://github.com/imam10709526/machine-learning-mini-projects.git
cd machine-learning-mini-projects
```

Install the dependencies:

```bash
python -m pip install scikit-learn notebook
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open the desired `.ipynb` file and execute its cells.

## Limitations

Both projects are educational prototypes.

- The training datasets are extremely small and manually defined.
- The class labels are not supported by a documented external validation process.
- No independent test-set evaluation is included.
- Predictive accuracy and real-world reliability have not been established.
- Results should not be used as the sole basis for agricultural or academic decisions.

## Future Improvements

- Collect larger, representative datasets.
- Evaluate models with separate training and testing data.
- Calculate accuracy, precision, recall, and confusion matrices.
- Compare Decision Trees with other classification algorithms.
- Add data visualization and feature analysis.
- Develop simple interfaces for interactive predictions.

## Author

**Imam Hussain**

Graduate Student, University of Wyoming

**Academic Interests:** Semiconductor Physics, Materials Science, Artificial Intelligence, and Scientific Computing

[GitHub Profile](https://github.com/imam10709526) | [ORCID Research Profile](https://orcid.org/0009-0007-5435-1868)

## Project Status

Educational machine learning prototypes developed for programming practice and foundational AI learning.
