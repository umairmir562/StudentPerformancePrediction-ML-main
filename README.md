# Student Performance Prediction — Machine Learning

A machine learning project that predicts student performance class (**Low / Medium / High**) and explores which factors affect student grades, using a dataset of students from different nationalities, grade levels, and subjects.

## 📊 Dataset

`AI-Data.csv` — student records with features such as:

- Gender, nationality, grade level, section, semester, stage, and topic
- Behavioural factors: raised hands, visited resources, announcements viewed, discussion participation
- Attendance: student absence days
- **Target:** performance class — `L` (Low), `M` (Medium), `H` (High)

## 🔍 Exploratory Data Analysis

Interactive menu-driven graphs (Seaborn count plots) showing performance class by:

1. Overall class count
2. Semester
3. Gender
4. Nationality
5. Grade level
6. Section
7. Topic
8. Stage
9. Absent days

## 🤖 Models

Multiple classifiers from scikit-learn are trained and compared to find the most accurate predictions:

- Decision Tree
- Random Forest (Ensemble)
- Logistic Regression
- Neural Network (MLP)

Results are evaluated with accuracy scores and confusion matrices.

## 🛠️ Tech Stack

- **Python**
- **Pandas** — data handling
- **Seaborn & Matplotlib** — visualisation
- **Scikit-learn** — machine learning models and evaluation
- **NumPy**

## ▶️ How to Run

```bash
pip install pandas seaborn matplotlib scikit-learn numpy
python Project.py
```

> Note: make sure `AI-Data.csv` is in the same folder as `Project.py`, or update the file path in the script.

## 👤 Author

**Umair Iftikhar** — AI Graduate, University of Azad Jammu and Kashmir
[GitHub](https://github.com/umairmir562) · [LinkedIn](https://www.linkedin.com/in/umair-iftikhar-6788a5283)
