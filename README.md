# Movie Box Office Revenue Prediction

A Java-based machine-learning experiment that trains and evaluates multiple models against a movie dataset, using revenue as the prediction target.

## Tech Stack

- Java
- Maven
- Weka 3.8.6
- CSV dataset

## Models Evaluated

The `MovieBoxOfficePredictor` program compares four Weka algorithms:

1. Linear Regression
2. J48 Decision Tree
3. Multilayer Perceptron (neural network)
4. K-Nearest Neighbors (k = 3)

## Evaluation Workflow

1. Load `movies_dataset.csv` using Weka's `CSVLoader`.
2. Set the final dataset attribute as the target class (revenue, as documented in the source).
3. Randomize the dataset using seed `42`.
4. Split the data into 75% training and 25% testing subsets.
5. Train each model and evaluate it against the test subset.
6. Print RMSE and MAE for each model.

## Project Files

```text
MovieRevenueForecasting/
├── movie.java
├── movies_dataset.csv
├── pom.xml
├── setting.json
└── css/
```

## Run

Requires a Java JDK and Maven.

```bash
mvn compile
mvn exec:java -Dexec.mainClass="MovieBoxOfficePredictor"
```

If the Maven Exec plugin is not configured in your local Maven setup, compile the project and run the main class using your IDE or a configured Java classpath that includes Weka.

## Important Notes

- The reported metrics depend on the small dataset currently committed to this repository.
- The program uses a fixed random seed for a repeatable train/test split.
- The dataset's final column is treated as the target attribute; confirm the CSV column order before using a different dataset.
- This is an educational model-comparison project, not a validated commercial box-office forecasting system.

## Learning Outcomes

- Loading CSV data into Weka.
- Preparing a train/test split.
- Comparing regression and classification-style learners in Weka.
- Evaluating model predictions with RMSE and MAE.

---

Maintained by [Nandish Kudupudi](https://github.com/NandishKudupudi).
