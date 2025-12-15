# Gender Classification using K-Nearest Neighbors (KNN)

This project demonstrates a **gender classification system** built using **machine learning** with the **K-Nearest Neighbors (KNN)** algorithm. It focuses on data preprocessing, model training, and evaluation using Python and scikit-learn.

---

## 📊 Dataset

The dataset used in this project is:

- **File**: `gender_classification_v7.csv`
- **Target column**: `gender`
- The dataset contains numerical features used to predict gender.

---

## 🛠️ Technologies & Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## ⚙️ Project Workflow

1. **Data Loading**
   - Load the dataset using Pandas
   - Inspect and verify missing values

2. **Data Preprocessing**
   - Encode the target variable (`gender`) using `LabelEncoder`
   - Separate features (`X`) and target (`y`)
   - Scale features using `StandardScaler`

3. **Model Training**
   - Split data into training and testing sets
   - Train a **K-Nearest Neighbors Classifier**

4. **Model Evaluation**
   - Evaluate the model using:
     - Accuracy Score
     - Classification Report
   - Visualize results using plots

---

## 📈 Model Used

- **K-Nearest Neighbors (KNN)**
  - Simple and effective algorithm for classification tasks
  - Performance depends on feature scaling and the value of `K`

---

## 🚀 How to Run the Project

### 1️⃣ Install Dependencies

Make sure you have Python installed, then run:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

### 2️⃣ Open the Notebook

Launch Jupyter Notebook and open the project file:

```bash
jupyter notebook Gender_classification.ipynb
```

### 3️⃣ Run the Project

Run all cells in the notebook to train and evaluate the model.

---

## 📁 Project Structure

```
.
├── gender_classification_v7.csv    # Dataset file
├── Gender_classification.ipynb     # Main notebook
└── README.md                        # Project documentation
```

---

## 📊 Expected Results

- **Accuracy**: The model's performance on test data
- **Classification Report**: Precision, recall, and F1-score for each class
- **Visualizations**: Plots showing model performance and data distribution

---

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👤 Author

Created as a demonstration of machine learning classification techniques using KNN.

---

## 🔗 References

- [Scikit-learn Documentation](https://scikit-learn.org/)
- [K-Nearest Neighbors Algorithm](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm)
