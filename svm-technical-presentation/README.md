# Support Vector Machine (SVM) – Technical Presentation

This repository documents the concepts covered in my SVM technical presentation.

## 1. What is SVM?
Support Vector Machine is a supervised machine-learning algorithm commonly used for classification. It finds a decision boundary (hyperplane) that separates classes.

## 2. Hyperplane and margin
The hyperplane is the decision boundary. SVM aims to choose a boundary with the maximum margin between the closest data points from each class.

## 3. Support vectors
Support vectors are the training points closest to the decision boundary. They are especially important in defining the position of the hyperplane.

## 4. Linear and non-linear classification
- Linear SVM uses a straight decision boundary in the feature space.
- Kernel methods allow SVM to model more complex, non-linear boundaries by computing similarities between data points.

## 5. Common kernels
- Linear
- Polynomial
- Radial Basis Function (RBF)
- Sigmoid

## 6. Advantages and limitations
**Advantages:** Effective in high-dimensional feature spaces; can work well when classes have a clear margin; supports kernel-based non-linear classification.

**Limitations:** Parameter and kernel selection can require tuning; training may be slower on very large datasets; results can be sensitive to feature scaling.

## 7. Example applications
Text classification, image classification, handwriting recognition, and other classification tasks.

## Learning resources
- Scikit-learn SVM guide: https://scikit-learn.org/stable/modules/svm.html

## Repository scope
This is the documentation companion to a technical presentation, not a trained production model.
