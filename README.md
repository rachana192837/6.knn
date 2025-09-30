🌸 Iris Classification using KNN

This project performs classification on the classic Iris dataset using the K-Nearest Neighbors (KNN) algorithm. It covers the full pipeline from data preprocessing to model evaluation and visualization.

📂 Dataset

Loaded from a CSV file (not from sklearn).
Includes 4 features: SepalLengthCm, SepalWidthCm, PetalLengthCm, PetalWidthCm
Target column: Species (Setosa, Versicolor, Virginica)

🔧 Preprocessing Steps

Label Encoding: Converted string labels (Species) into integers using LabelEncoder.
Normalization: Features scaled using MinMaxScaler to bring all values into the range [0, 1].
Train/Test Split: Dataset split into training and test sets (typically 70/30 or 80/20).

📈 Model: K-Nearest Neighbors (KNN)

Implemented using sklearn.neighbors.KNeighborsClassifier
Initially used k=5

Evaluated with:

Accuracy
Precision, Recall, F1-Score
Confusion Matrix
Classification Report

🧪 Experiments

Tested model with different values of k to observe performance changes.
Found that lower values of k can lead to overfitting, while higher values smooth out the decision boundary.

🎨 Visualization

Decision boundaries plotted using only 2 features at a time:
Petal Length & Petal Width: yielded clear, distinct class regions.
Sepal Length & Sepal Width: showed overlapping regions, less effective for classification.
Created a mesh grid and used contour plots to visualize model predictions over the feature space.

✅ Results

Achieved high accuracy (1.0) with petal features due to strong class separability.
Decision boundary visualization confirms that petal measurements are more useful for classification than sepal measurements.
