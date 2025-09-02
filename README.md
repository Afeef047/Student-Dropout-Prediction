# Student Dropout Prediction

This project uses machine learning to predict whether a student is likely to drop out, based on their academic and demographic data. The goal is to identify at-risk students so that interventions can be made.

The final model is a **Random Forest Classifier**, which was chosen for its high accuracy and robustness in handling this dataset.

---

## How It Works

The project is broken down into two main parts:

1.  **Model Training (`Train.py`)**: This script loads the `Dataset.csv` file, performs necessary preprocessing, and trains a Random Forest model on the data. It then saves the trained model (`random_forest_model.pkl`) and the data scaler (`scaler.pkl`) to be used for predictions.

2.  **Prediction (`Predict.py`)**: This script loads the pre-trained model and scaler. It provides a simple command-line interface that allows a user to input a student's information and receive a real-time prediction of whether the student will drop out.

An exploratory data analysis and model comparison can be found in the `notebooks/` directory.

---

## Requirements

You will need the following Python libraries:
* `scikit-learn`
* `pandas`
* `numpy`
* `joblib`

---

## How to Use

Follow these steps to run the project.

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/student-dropout-prediction.git](https://github.com/your-username/student-dropout-prediction.git)
    cd student-dropout-prediction
    ```

2.  **Install the required libraries:**
    Create a file named `requirements.txt` with the following content:
    ```
    scikit-learn
    pandas
    numpy
    joblib
    ```
    Then, run this command in your terminal:
    ```bash
    pip install -r requirements.txt
    ```

3.  **Train the model:**
    Run the training script. This will process the data and create the `random_forest_model.pkl` and `scaler.pkl` files.
    ```bash
    python src/Train.py
    ```

4.  **Make a prediction:**
    Run the prediction script and follow the on-screen prompts to enter a student's data.
    ```bash
    python src/Predict.py
    ```
