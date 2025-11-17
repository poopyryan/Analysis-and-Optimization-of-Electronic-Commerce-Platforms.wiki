# Customer Lifetime Value Predictor Model Evaluation
![CORR](https://github.com/user-attachments/assets/3d4edc19-7951-4e1f-a54c-d9cad170752e)

The correlation matrix provides useful insights about the relationships between predicted CLV and the RFM metrics.

## Key Observations:
1. **Negative Correlation with Recency (-0.24):**
* There is a moderate negative correlation between `expected_clv` and `Recency`, which aligns well with customer behavior patterns. This suggests that customers who made recent purchases are predicted to have higher CLV.
* It also indicates that the model is correctly interpreting recency as an indicator of customer engagement and loyalty.

2. **Positive Correlation with Frequency (0.16)**:
* The positive correlation between `expected_clv` and `Frequency` is relatively weak but still suggests a direct relationship. Customers with more frequent purchases tend to have higher predicted CLV, which is expected.
* The lower magnitude of the correlation could indicate that the model is not heavily reliant on frequency alone, or it could suggest that the dataset has a wide range of purchase frequencies, diluting the strength of this relationship.

3. **Positive Correlation with Monetary Value (0.12)**
* There is a weak positive correlation between `expected_clv` and `Monetary Value`, indicating that higher spending is associated with higher predicted CLV. However, the low correlation value suggests that the model does not heavily weigh monetary value as a primary predictor.
* Once again, this suggests that the model may be focusing on other features other than `Monetary Value` for predicting CLV or that there is low variability in the monetary value across your customer base.

## Evaluation of Model
* The moderate correlations with Recency and weaker correlations with Frequency and Monetary Value suggest that the model is not overly dependent on any single RFM metric. This balanced approach can be beneficial for generalization but might also imply that the model could be improved by giving more weight to certain features (e.g., Frequency or Monetary Value) if they are strong indicators of customer value.
* The relatively low correlation values (especially for Frequency and Monetary Value) may indicate that the current model could be missing some of the nuances of customer behavior.

## Future Improvements
* We should consider exploring feature importance using techniques like SHAP values or feature permutation to understand the impact of each feature beyond simple correlations.
* We can also run regression diagnostics (e.g., residual plots) to assess if there are systematic errors or biases in the predicted CLV values.


# Sentiment Analysis Predictor Model Results and Evaluation
## Performance Metrics
**Confusion Matrix**
![confmatrix](https://github.com/user-attachments/assets/c1658bf5-8251-491f-9e93-7839d48aec30)

**Time Results**
|Time Taken             |
|------------------------------|
|LogisticRegression completed in 3.68s with mean CV accuracy: 0.8866
|Naive Bayes completed in 0.12s with mean CV accuracy: 0.8357 |

**Performance Metrics**
![perfmetrics](https://github.com/user-attachments/assets/8349bd26-837a-4af6-b8f4-9f96ca0b9302)
We decide to measure the performance of both models with key metrics:
* **Time**: Measure the overall time taken to train and implement the model
* **Accuracy**: Accuracy is how close a given set of measurements or readings are to their true value
* **Precision**: Proportion of true positive predictions among positive predictions
* **Recall**: Proportion of actual positives correctly identified.
* **F1 Score**: Harmonic mean of precision and recall, balancing these metrics for cases where false positives or negatives are more impactful.
* **ROC AUC Score**: Measures the model’s ability to distinguish between classes, with values closer to 1 indicating strong performance.

We use all these performance metrics—accuracy, precision, recall, F1 score, ROC AUC, and time—because each provides unique insights into the model’s behavior, ensuring a comprehensive evaluation, especially when dealing with imbalanced datasets or different business needs, where one metric alone may not reflect the full picture of model performance.

## Interpretation of Results
### Outperformance of Logistic Regression vs. Naive Bayes
Across multiple metrics, Logistic Regression generally outperformed Naive Bayes, particularly in accuracy, recall, F1 score, and AUC. However, Naive Bayes showed slightly better precision and faster training times, making it ideal in cases where computational efficiency is crucial.

**Possible Reason**: Logistic Regression generally outperforms Naive Bayes because it models the relationship between features and the output more flexibly, using probabilistic decision boundaries. Naive Bayes, on the other hand, assumes independence between features, which could lead to suboptimal performance if features are correlated. Logistic Regression is more robust to feature interactions, making it more accurate in many cases, particularly when the data is complex or feature dependencies exist.

### General High Performance Metric Scores for Models
From the model evaluation metrics, we see that both models fare very well for all scores, with every metric scoring no lower than `0.8203`. Whilst high scores indicate a well-optimized model for the dataset, there could be other underlying reasons for this.

**Possible Reasons**: There could be some reasons as to why the performance metrics are very high. We propose one positive and one negative reason:
* High-Quality Feature Engineering: _Positive Reason_ – showing the methods of TF-IDF and CountVectorizer have been useful in capturing aspects of the dataset.
* Data Imbalances: _Negative Reason_ – If the dataset is imbalanced with many more positive or negative samples, models may perform well by focusing on the dominant class, giving artificially high accuracy or F1 scores.

## Final Model Selection
**Logistic Regression** was selected as the final model for deployment due to its balanced performance across metrics. With higher accuracy and interpretability, it can provide actionable insights for businesses seeking reliable, real-time sentiment feedback. By continuously learning from new reviews, it offers timely, adaptive sentiment analysis, critical for dynamic customer sentiment tracking.

Furthermore, the lower `precision score` of Logistic Regression will most likely be less costly to firms as compared to say, a lower sensitivity score, as identifying lower true positives from predicted positives would only mean that minimal resources will be wasted going to customers who might already have preconceived sentiments toward products. 

## Evaluation of Model Performance against Objectives
* **Objective**: Our primary objective when developing this predictor was to create a sentiment prediction model that can easily help Bao Tao discern between “positive” and “negative” reviews to monitor real-time sentiment shifts. 

* **Model Contribution**: The model performance was very good, and ultimately, this will be useful in allowing us to predict customer sentiment analysis. This ultimately helps Tao Bao make real time decisions and monitor shifts without the need to collect review scores.

## Limitations of the Current Approach
Dataset Limitations:
* **Language-Specific Challenges**: Using stemming and stopword removal in one language (e.g., Portuguese) might reduce accuracy if applied to other languages or dialects since the Portuguese language might not be able to capture the nuances of 
these languages/dialects.
* **Potential for Overfitting**: Because most of the data is only for certain types of products, when more products (and resultantly, more words) are introduced, the model might not be able to respond well to these predictions

Approach Limitations:
* **Binary Sentiment Classification**: Classifying our reviews as only  "positive" or "negative" can overlook neutral or mixed sentiments, which are often important in nuanced feedback.

* **Time and Resource Constraints**: The team did not have enough time to explore other models which were generally more expensive to run which could have resulted in a better performing model.

## Suggestions for Model Improvements
* **Introduce Neutral Class**: Add a "neutral" class in addition to "positive" and "negative" to capture mixed sentiments.

* **Use Ensemble Techniques**: Consider ensemble methods to combine model strengths, such as blending Logistic Regression and Naive Bayes for higher accuracy and robustness.

* **Training on other Data Sources**: To potentially improve the performance of our model, we could have trained and tested the model with other sources (some of potentially different languages) to increase the predictive accuracy and prevent overfitting on just this dataset.


# Demand Forecasting Model Results and Evaluation

| Model                        | RMSE  | MAPE  | Notes                           |
|------------------------------|-------|-------|---------------------------------|
| **Linear Regression (no EWMA)** | 32.06 | 0.3255 | Lowest MAPE among models |
| **Linear Regression (with EWMA)** | 46.15 | 0.3635 | -  |
| **Random Forest (no GridSearch)** | 37.22 | 0.3314 | Baseline Random Forest |
| **Random Forest (GridSearch)** | 50.21 | 0.4976 | -         |
| **Gradient Boosting (GridSearch)** | 31.01 | 0.3389 | Lowest RMSE among models       |

## Rationale for Choosing MAPE and RMSE as Performance Metrics

To compare and evaluate our models for sales demand forecasting, we chose **Mean Absolute Percentage Error (MAPE)** and **Root Mean Squared Error (RMSE)** as primary performance metrics:

### Mean Absolute Percentage Error (MAPE)
MAPE is ideal for eCommerce demand forecasting for several reasons:

- **Interpretability**: In an eCommerce business, Mean Absolute Percentage Error (MAPE) is often considered the best performance metric for forecasting sales demand MAPE expresses error as a percentage, making it easy to understand and communicate to stakeholders. 
  
- **Scale-Invariance**: Since MAPE provides a percentage-based error, it allows for a consistent comparison across products with varying sales volumes. This feature is especially valuable in eCommerce, where products may range from low- to high-sales categories.

- **Demand Sensitivity**: MAPE's focus on relative error makes it effective for capturing sales fluctuations and trends. It provides an accurate assessment without over-penalizing large-demand products, which can vary significantly in eCommerce environments.

### Root Mean Squared Error (RMSE)
We also included RMSE to capture absolute errors in model performance:

- **Error Penalty**: RMSE emphasizes larger errors by squaring the differences, making it helpful if high-demand products carry significant cost implications when misforecasted. This can be useful for inventory management, where large deviations are more impactful.

- **Absolute Error Measurement**: Unlike MAPE, which is relative, RMSE shows error in actual sales units, providing a clearer sense of absolute deviations for critical products or categories.


## Interpretation of Results
### Linear Regression (no EWMA) vs Linear Regression (with EWMA)
Linear regression without EWMA produced better results than with EWMA. The smoothing effect of EWMA likely obscured short-term fluctuations essential for accurate predictions. Additionally, introducing EWMA may have caused multicollinearity, as it is derived from the original feature, resulting in overfitting and instability in coefficient estimates.

### Random Forest (GridSearch) vs. Random Forest (no GridSearch)
GridSearch tuning caused the Random Forest model to overfit, performing worse than the baseline. Possible reasons include:
- **Overfitting**: GridSearch may have selected hyperparameters that made the model too complex, limiting generalization to new data.
- **Cross-Validation Issues**: Incorrect cross-validation, such as random splits in a time series context, can yield misleading hyperparameters.
- **Parameter Grid Limitations**: A narrow or poorly defined grid can miss optimal parameters.
- **Sensitivity to Noise**: Minor variations in the data may have influenced the selection of suboptimal parameters, especially if the validation set is small.

### Linear Regression (no EWMA) vs. Gradient Boosting
We were surprised to find out that Linear regrrssion and Gradient boosting were similar in performance. This could be the result of the following reasons:

1. Linearity in Data Patterns: If the underlying relationship between the features and target variable is mostly linear, a Linear Regression model would naturally perform well. Gradient Boosting, while more complex, might not add much value in this scenario because the added complexity is not necessary to capture the patterns.

2. Limited Feature Complexity: If the feature set is relatively simple or lacks significant non-linear relationships, Gradient Boosting may have little advantage over Linear Regression. Both models may end up capturing similar information from the available features, leading to close performance results.

3. However, we note that RMSE and MAPE for both these models are still relatively high, indicating that there may be more complex relationships in the data that our current model and limited dataset are not capturing effectively. This suggests room for improvement in our model’s ability to reflect real-world patterns.


## Final Model Selection
Linear regression achieved the lowest MAPE, while gradient boosting delivered the lowest RMSE. While our current dataset did not fully capture the complex patterns needed for optimal model performance, we are confident that with more time and research, we could develop a more informative dataset. Therefore, we chose the Gradient Boosting Regressor as our final model to be used long term, given its ability to capture expected product trends and seasonality that linear regression might overlook.


## Evaluation of Model Performance against Business Objectives

### Alignment with Business Goals
- **Objective**: The primary goal is to forecast sales demand accurately to optimize inventory levels, reduce stockouts, and minimize excess inventory. 
- **Model Contribution**: Although model performance was not as optimal as we hoped, we think that the model minimally allows Bao Tao to get a general sense on what the years demand will look like. We use the predicted demand in our inventory optimization algorithm that aids in inventory planning. This way, Bao Tao  can make informed decisions about stock replenishment and warehouse management, aligning supply with actual demand and improving operational efficiency. 

### Delivery Planning
- **Objective**: Improve logistics and delivery efficiency by aligning transportation resources with expected demand fluctuations.
- **Model Contribution**: Demand forecasts can be used for delivery planning by preparing for high-demand periods. When demand is expected to rise, the business can allocate more vehicles with higher capacity to ensure timely deliveries, meeting customer expectations and optimizing costs.

## Limitations of the Current Approach

* Our dataset has notable limitations, including the absence of key factors such as campaign dates, which can significantly impact demand. This limits the accuracy of our predictions. Additionally, since the Dataco dataset reflects global demand, it has been challenging to find relevant external data on global market trends, which could help the model better capture complex patterns. Despite our efforts to engineer the dataset to improve model performance, the improvements were modest.

- **Limited Data**: The model relies solely on temporal features and historical demand fluctuations for predictions, without incorporating other factors like competitor demand, which could have potentially reduced MAPE values. Unfortunately, these additional factors were not present in our dataset, and finding relevant external data was challenging.

- **Sensitivity to Sudden Demand Shifts**: The model may struggle with sudden demand spikes or drops driven by factors such as promotions, stockouts, or market disruptions, as these events are not captured by the current feature set.

- **Seasonality Assumptions**: While the model includes monthly seasonality features, it may miss intra-month demand fluctuations (e.g., weekly patterns), which could limit the model's forecasting accuracy.

- **Limited Time**: Our team did not have sufficient time to explore focusing on specific markets with more predictable and higher demand, which could have potentially improved the model's performance.


## Suggestions for Model Improvements

- **Continue Exploring Additional Data Sources**: Incorporate external factors such as competitor pricing, marketing spend, economic indicators, and customer demographics to provide the model with a broader context, potentially lowering MAPE and increasing predictive accuracy.

- **Add Event-Based Features**: Include features that account for holidays, sales events, or promotional campaigns to better capture demand fluctuations tied to specific dates, which may help address sensitivity to sudden demand shifts. (The current dataset does not incorporate this information) 

- **Implement Multilevel Seasonality**: Capture demand patterns at different time intervals (e.g., weekly, monthly) to reflect seasonal variations that may occur within or across months, improving the model's ability to capture short-term and long-term demand cycles.

- **Introduce Ensemble Methods**: Use ensemble approaches (e.g., combining predictions from random forests, gradient boosting, and ARIMA) to increase robustness, allowing the model to leverage strengths across various algorithms and reduce reliance on any single model type, this could potentially reduce MAPE.

- **Focus on Specific Markets**: Train models to predict demand for regions that have higher and more stable demand.

# Decision Tree Results and Evaluation

| Model                        | MAPE  | MAE  | Notes                           |
|------------------------------|-------|-------|---------------------------------|
| **Single Product sklearn DT with DataCo**         | 0.04 | 0.0194 | -  |
| **Single Product sklearn DT with DataCo + Olist** | 0.04 | 0.0221 | -  |
| **Product Category sklearn DT with DataCo** | 35.65 | 20.3300 | -  |
| **Product Category sklearn DT with DataCo + Olist** | 35.65 | 20.3300 | -  |
| **Product Category Self Implementation DT with DataCo** | 26.28 | 11.8212 | -  |
| **Product Category Self Implementation DT with DataCo + Olist** | 26.28 | 11.8212 | -  |

## Interpretation of Results
As mentioned in the earlier section of the wiki, our single product DT has low errors due to overfitting, while product category DT have high error due to quality of the data. In the long run, as more data is obtained and the model is ran again, the errors should see improvement as the model has a more extensive data to learn from. 

## Final Model Selection
We attempted to implement our own decision tree from scratch to see how it fared against the sklearn decision tree. While our model does have lower error, sklearn's implementation is more robust, and offers features such as hypertuning. In the long run, we recommend the business to use sklearn's DT, as it offers better tuning and functionalities.

## Evaluation of Model Performance against Objectives
### Alignment with Business Goals
- **Objective**: The primary goal is to provide a dynamic price recommendation system. 
- **Model Contribution**: Although model performance was not as optimal as we hoped, our models allow Bao Tao to price individual products specifically, get general price recommendations by product categories, as well as a scenario based trial and error model. These models are all geared towards maximizing revenue and cutting costs for Bao Tao. 

## Suggestions for Model Improvements
- **Continue Exploring Additional Data Sources**: Incorporate external factors such as competitor pricing, marketing spend, economic indicators, and customer demographics to provide the model with a broader context, potentially lowering MAPE and increasing predictive accuracy.

- **Implement Multilevel Seasonality**: Capture demand patterns at different time intervals (e.g., weekly, monthly) to reflect seasonal variations that may occur within or across months, improving the model's ability to capture short-term and long-term demand cycles. Other models such as LSTM may learn patterns and seasonality during sales.

- **Introduce Ensemble Methods**: Use ensemble approaches (e.g., utilising random forests on random subsets of data, so as to reduce overfitting, especially for the single product DT) to increase robustness, allowing the model to leverage strengths across various algorithms and reduce reliance on any single model type, this could potentially reduce our errors.