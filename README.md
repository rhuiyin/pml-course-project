# Practical Machine Learning – Course Project

Predicting how well a dumbbell biceps curl was performed (`classe` A–E) from accelerometer data on the belt, arm, forearm and dumbbell (Weight Lifting Exercise dataset, Velloso et al., 2013).

**View the report:** open `PML_Project.html` (or the GitHub Pages site for this repo).

| File | Contents |
|---|---|
| `PML_Project.Rmd` | R Markdown source of the analysis |
| `PML_Project.html` | Compiled report |
| `index.html` | Copy of the report, so GitHub Pages shows it at the site root |
| `test_predictions.csv` | Predictions for the 20 test cases |

**Result:** a random forest on 52 raw sensor features, tuned with 5-fold cross-validation, reaches 99.6% accuracy on a 30% hold-out set (expected out-of-sample error ≈ 0.4%).

Data: [training](https://d396qusza40orc.cloudfront.net/predmachlearn/pml-training.csv), [testing](https://d396qusza40orc.cloudfront.net/predmachlearn/pml-testing.csv). The Rmd downloads them into `data/` if they are not already there.
