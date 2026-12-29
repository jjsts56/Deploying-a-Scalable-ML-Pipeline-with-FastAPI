# Model Card

For additional information see the Model Card paper: https://arxiv.org/pdf/1810.03993.pdf

## Model Details
This model is a binary classification model using the RandomForestClassifier algorithm to predict incomes of `>50K` or `<=50K` using census data. The model uses the categorical features: workclass, education, marital status, occupation, relationship, race, sex, and native country as well as the numerical features: age, final weight, education number, capital gain, capital loss, and work hours per week. The RandomForestClassifier algorithm uses a specified random seed of 42 for reproducibility, while the remaining hyperparameters use their default settings.

## Intended Use
This model is designed to predict whether a person belongs to a `<=50K` income or `>50K` income using census data. This model could be used for research or data projects in which either of those income ranges are important for the project such as aggregated market research. This model should not be used to make decisions at an individual level such as employment, loans, financial support, or other forms of discrimination including race or sex.

## Training Data
The data used in this model originated from publicly available Census Bureau data published by UC Irvine and can be found [here](https://archive.ics.uci.edu/dataset/20/census+income). The original dataset has 48,842 instances and 14 features, while the dataset provided for this project contains 32,561 instances. For this model, 80% of the data was reserved for training (26,048 instances), with the remaining 20% reserved for testing. Stratification was used to maintain similar income class proportions across both datasets. The data was preprocessed using `LabelBinarizer` to convert the income labels into binary values and `OneHotEncoder` to convert the categorical features into numerical values. Both were fitted using only the training data to prevent data leakage.

## Evaluation Data
The model was evaluated using the remaining 20% of instances not used in training (6,513). This data was kept separate from the training dataset to evaluate how well the model performs on unseen data and identify potential overfitting. The testing data utilized the same encoders fitted on the training dataset to ensure consistent preprocessing and prevent data leakage.

## Metrics
The model was evaluated using precision, recall, and F1 metrics. Precision identifies the percentage of correct positive predictions compared to all predicted positives, while recall identifies the percentage of actual positives the model successfully identified. F1 is the harmonic mean of precision and recall, providing a balance between the two metrics. For the positive income category (`>50K`), the model achieved a precision of 0.7353, recall of 0.6378, and F1 score of 0.6831.

## Ethical Considerations
The model uses demographic characteristics such as race, sex, and education, which may reflect existing societal biases in the historical census data. Using these predictions to determine eligibility for financial assistance, employment, or educational opportunities could reinforce those biases and unfairly exclude individuals. Performance across different demographic groups should be evaluated to identify potential disparities, and predictions should not be used to determine an individual's worth or eligibility for opportunities.

## Caveats and Recommendations
The data used for this model is based on 1994 Census Bureau data, which may not accurately represent today's income patterns. While the model achieved an F1 score of 0.6831, it can still make incorrect predictions. Some categories contained very little evaluation data, such as Never-worked, which contained only one observation, making performance difficult to assess reliably. Before using this model outside of this project, I would recommend retraining and evaluating it on more recent census data, incorporating more representative data for underrepresented categories, and reassessing performance across demographic groups.