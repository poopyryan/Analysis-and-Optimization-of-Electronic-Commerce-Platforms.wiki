# What is Feature Engineering 
Feature engineering is a critical step in preparing data for machine learning models. In this process, we create new features or transform existing ones to improve the performance of the model.

# Customer Lifetime Value Predictor Model
_This section details the methodology behind our Customer Lifetime Value (CLV) forecasting model, inspired by the advanced Bayesian approach outlined in the referenced article (Takeda, 2024)._

## Objective and Motivation
Our goal was to develop a robust and accurate model for predicting the **Customer Lifetime Value (CLV)** of Bao Tao’s users. CLV forecasting helps identify high-value customers early and allows for better allocation of marketing resources, enhancing customer retention and maximizing long-term profitability. We chose a Bayesian modeling approach using **PyMC**, as it provides probabilistic insights, captures uncertainties, and allows for more accurate forecasts based on both observed and unobserved data.

## Data Preparation and Feature Engineering
To build the CLV model, we used transaction data from Bao Tao’s platform, focusing on key metrics such as purchase frequency, recency, and monetary value. Thus, we engineered the following features:

* Recency (T): The time since the customer's last purchase, providing an indication of customer engagement.
* Frequency (F): The total number of repeat purchases made by the customer, indicating their purchase behavior.
* Monetary Value (M): The average transaction value per customer, which contributes directly to the expected CLV.

These features capture the core aspects of customer behavior and align well with the RFM (Recency, Frequency, Monetary) framework, a widely recognized approach for CLV forecasting. By using RFM metrics, we can effectively segment customers and forecast their future value based on historical data.

## Model Selection: The Bayesian Gamma-Gamma and Beta-Geometric Model
We implemented a Bayesian Gamma-Gamma and Beta-Geometric model using PyMC, chosen for its ability to handle uncertainty and provide probabilistic forecasts of CLV.
* **Beta-Geometric Model for Purchase Behavior**:

The Beta-Geometric component models the repeat purchase behavior of customers, estimating the probability of making a repeat purchase based on recency and frequency. This model assumes that the likelihood of a customer making a repeat purchase follows a geometric distribution, with the purchase probability drawn from a Beta distribution. 

* **Gamma-Gamma Model for Monetary Value**: 

The Gamma-Gamma model estimates the expected monetary value per transaction, assuming that the transaction value for each customer follows a Gamma distribution.
This model uses average transaction values and the number of purchases to forecast future spending, accounting for individual differences in spending behavior. 

## Model Training and Inference 
We trained the Bayesian CLV model using Markov Chain Monte Carlo (MCMC) sampling within PyMC. This method allows us to draw samples from the posterior distribution of the model parameters, capturing the uncertainty in the data and providing probabilistic forecasts.
* **Segment-Based Evaluation:**

As we lacked actual data, we validated the predicted CLV values across different customer segments (Low Value, Mid Value, High Value) derived from our RFM analysis. The evaluation focused on checking if the predicted CLV aligns with expected segment behavior: High-value segments should show significantly higher predicted CLV compared to mid or low-value segments, reflecting their increased purchase frequency and monetary value.

## Additional Considerations and Model Enhancements

Although our primary models were the Gamma-Gamma and Beta-Geometric components, we explored additional possibilities for future iterations:

* **Hierarchical Bayesian Models**: These could incorporate customer-level covariates (e.g., demographic information), allowing for even more personalized CLV predictions.
* **Recurrent Neural Networks (RNNs)**: While promising, we decided against using RNNs due to the computational complexity and time constraints of the project.
Ultimately, we opted for the simpler Bayesian approach to maintain interpretability and computational efficiency. This choice aligns with our objective of creating a model that is easily reproducible and adaptable for other e-commerce platforms facing similar resource constraints.

By leveraging this Bayesian CLV model, Bao Tao gains a powerful tool for predicting customer value, enabling strategic decision-making to enhance retention and optimize marketing investments.

# Sentiment Analysis Predictor Model
_This section is part of the Subgroup A's optional question on sentiment analysis_

This model takes in input from cleaned and processed `Reviews Table`

## Objective and Motivation
Our primary goal was to develop a model that classifies customer reviews into positive or negative sentiments based on textual content. By relying solely on the review text (and not the score), our Sentiment Analysis Predictor model can independently assess sentiment and work in real-time, providing automated feedback analysis. This approach is valuable for Bao Tao as it allows us to monitor sentiment shifts and customer satisfaction trends continuously, even before specific review scores are published.

## Feature Engineering
To effectively transform raw text data into meaningful numerical representations for model training, we applied two feature extraction methods:
1. **CountVectorizer**: This method transforms the text into a matrix where each row represents a review, and each column represents a word’s frequency in that review. We selected parameters like max_features=300 to limit dimensionality and min_df=7 and max_df=0.8 to filter out infrequent words or overly common words that might not provide significant insights.

**Rationale**: CountVectorizer is quick and computationally efficient, making it a good baseline to assess word presence.

2. **TF-IDF (Term Frequency - Inverse Document Frequency)**: While CountVectorizer only considers word frequency, TF-IDF assigns weights based on a word's importance in a document relative to its overall presence in the corpus. This ensures that commonly used but less informative words carry lower weights, allowing more distinguishing words to have a greater impact in the model. We integrated TF-IDF within a processing pipeline that includes cleaning steps (like stopwords removal and stemming) to streamline data preprocessing.

$$TF=\frac{\text{Frequency of a word in the document}}{\text{Total words in the document}}$$
$$IDF = \log\left({\frac{\text{Total number of documents}}{\text{Number of documentss containing the words}}}\right)$$

**Rationale**: TF-IDF provides more nuanced insight by prioritizing unique, informative terms, which often improves model accuracy in sentiment analysis. Together, these methods capture both basic and context-driven word importance, enhancing model interpretability and performance.

These Feature Engineering methods are then parsed onto the ‘stemmed_review’ column which we had converted to a list. 

We ultimately decided to use the Portuguese reviews rather than the English ones as we wanted to preserve the original data for training as much as possible. Furthermore, we decided that in using the original Portuguese language, it would later turn out to be more efficient for us in building our model pipeline.

Additionally, we decide to use the stemmed words as compared to the other processed words as this not only improves interpretability in our model, but also reduces computational load since unstemmed words could create a matrix that would take longer for training.

## Model Selection and Comparisons
We chose **Logistic Regression** and **Naive Bayes** due to their effectiveness in text classification tasks. These models are simple, interpretable, and computationally efficient, which suits the sentiment analysis problem:

1. **Logistic Regression**: Logistic Regression is a linear model used for binary classification that predicts the probability of a sample belonging to a particular class. It applies a logistic (sigmoid) function to model the relationship between features and the likelihood of the binary outcome

This model is well-suited for binary classification (in this case, ‘positive’ or ‘negative’ and provides a probabilistic interpretation of results. Hyperparameters (like regularization term C, penalty, and solver) were tuned to improve accuracy, and class weights were adjusted to handle potential class imbalances.

2. **Naive Bayes**: Naive Bayes is a probabilistic model based on Bayes' Theorem, assuming independence between features. It calculates the probability of a class given the observed data by combining individual feature probabilities.

Based on the conditional probability of words given a sentiment, Naive Bayes handles large datasets efficiently and has been proven effective for text classification. This model doesn’t require extensive tuning, making it computationally lightweight, especially useful in larger-scale applications or with rapidly arriving new data.

## Model Training and Testing Methods
For our sentiment analysis model, we decided to use **n-fold cross-validation (CV)** to compare models. More specifically, we used **5-fold cross-validation** – where the dataset is divided into 5 equal parts, or folds and the model trains on 4 folds and validates on the remaining fold, repeating until each fold has been used for validation. The average performance across all folds is then calculated. 

This approach provides a more accurate estimate of model performance than a single train-test split by ensuring that all data points contribute to both training and validation.

## Other Model Considerations
We ultimately decided to compare between Logistic Regression and the Naive Bayes model. However, we also considered the possibility of using:
* Recurrent Neural Networks (SimpleRNN): However we decided against it due to heavy computational resources and the time constraint we were under.
* Support Vector Machines (SVMs): However, SVMs are sensitive to the choice of kernel and hyperparameters, which might require precise fine tuning.

Although it would definitely be better to train and test more models to determine the best one given the dataset, we also wanted to maintain the simplicity of our model as it means that our models can be easily reproducible for other resource-constrained companies and uses, where an emphasis on accurate and fast predictions are crucial.

Details of the Model Results and Interpretation can be found in [Model Results and Evaluation](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/04-Model-Evaluation#sentiment-analysis-predictor-model-results-and-evaluation).

# Demand Forecasting Model
_This section helps to answer Subgroup B's q1a and q1b_

The forecasted demand is used as an input to the Inventory Optimization Algorithm. 

## Feature Engineering for Demand Forecasting 
1. **Encoding Order Month as Numeric**  
   **Rationale:** The 'Order Month' column is categorical, with 12 months. Mapping them to numeric values (1-12) makes the data suitable for machine learning models, which typically perform better with numeric data.

2. **Creating Cyclical Features for Order Month**  
   **Rationale:** Months are cyclic (e.g., January is similar to December in terms of seasonality). We use sine and cosine transformations to encode this cyclic behavior and help the model understand seasonality patterns.

3. **Creating a Lag Feature: Quantity from Previous Month**  
   **Rationale:** Past demand is a key predictor of future demand. The 'Quantity from previous month' feature captures previous purchase patterns, improving the model’s ability to forecast future demand.

4. **One-Hot Encoding of Product Id**  
   **Rationale:** Product Id is categorical. One-hot encoding transforms it into binary columns for each product, allowing the model to handle product-specific information and make predictions for individual products.

> #### Final Processed Data
> **Temporal Features**: 
>  - `Order Month`
> - `Order Year`
> - `Month_sin`
>  - `Month_cos`
  
> **Other Features**: 
>  - One-hot encoded `Product Id`
>  - `Quantity from Previous Month` (lagged demand value for previous month)

> **Target Variable**: 
>  - `Total Quantity Purchased`

## Additional Techniques

### **Exponentially Weighted Moving Average (EWMA)**
EWMA is a smoothing technique that emphasizes recent data points by applying a decaying weight to past observations. It assigns higher weights to more recent values, while older data points contribute less. This approach is commonly used in time series analysis to capture trends and reduce noise, as it allows the model to focus on recent changes.

However, in our case, applying EWMA to linear regression worsened performance compared to using the raw data. This could occur because:
- **Loss of Information**: EWMA smooths out fluctuations, which may remove short-term variations essential for accurate predictions. This can lead to the model ignoring important patterns, reducing prediction accuracy.
- **Multicollinearity**: Adding EWMA as an additional feature can introduce multicollinearity, as it’s derived from the original data. High collinearity can lead to overfitting and affect the accuracy of the linear regression’s coefficient estimates. The model may struggle to differentiate between the information in the original feature and the EWMA-transformed feature, thus decreasing performance.

Given these results, we chose not to continue using EWMA with other models.

### **Rolling Predictions**
Rolling predictions are used to predict sequentially over a specific timeframe by iteratively using previous predictions as inputs. In our case, this method was applied monthly for a year:
1. In January, we used the actual values from the previous month (December) to predict January.
2. For February and beyond, we used the predicted January value as input for February, then February’s prediction for March, and so on.

This method was used for all model types. 


## Model Training

- **Training Data**: The model was trained on data from **2015**.
- **Testing and Validation Data**: The model was tested and validated using data from **2016**.

We chose to predict **year-on-year** rather than monthly to provide the company with ample time to leverage this forecast in strategic business decisions. Monthly predictions would allow limited time for actionable responses based on the results.

## Hyperparameter Tuning with Grid Search
Grid Search is a hyperparameter tuning technique that systematically evaluates all possible combinations of a predefined parameter grid. This allows us to identify the optimal set of parameters by exhaustively testing each combination, typically using cross-validation to ensure robustness. While Grid Search can improve model performance, it may also lead to overfitting, especially when the grid includes complex parameters. 


## Models Considered
We experimented with three models to determine which best fits the data and optimally balances accuracy and complexity:
- **Linear Regression**: We selected linear regression for its simplicity, interpretability, and ability to serve as a baseline model.
- **Random Forest Regressor**: This model was chosen for its flexibility and robustness in handling nonlinear data relationships and potential interactions between features.
- **Gradient Boosting Regressor**: We chose gradient boosting as it builds sequentially on errors from previous trees, making it well-suited to capture complex patterns and trends in time series data.

Our goal was to select the best-performing model for each type. Details of the Model Results and Intepretation can be found in [Model Results and Evaluation](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/04-Model-Evaluation#demand-forecasting-model-results-and-evaluation).


# Dynamic Pricing Model
_This section helps to answer Subgroup B's q2b_

## Feature Engineering for Pricing Model
1. **Created 'Final Price' column**  
   **Rationale:** Final Price of products have to be derived from dividing 'Order Item Total' (total spendings on items bought) by 'Total Quantity Purchased' (total number of items bought).

2. **Calculating PED by month**  
   **Rationale:** The Price Elasticity of Demand (PED) calculation should be performed on a monthly basis to capture short-term demand shifts and provide a more dynamic view of elasticity. This accounts for any seasonality or short-term fluctuations that might impact demand. For instance, consumer responses to discounts might be higher during specific months, such as holiday seasons or summer sales. Monthly PED calculations help identify these patterns more accurately, and hence enables the business to adjust pricing strategies in near real-time, ensuring that decisions remain aligned with current demand conditions.

3. **Calculating PED by individual product first, before category**  
   **Rationale:** PEDs for individual products should be calculated before aggregating them by their categories. Aggregating discount and quantity changes across categories immediately can introduce distortions due to varying product proportions/magnitudes and differences in consumer responsiveness to discounts among products. Directly averaging discount and quantity changes across products within a category could misrepresent PED if some products receive larger discounts or experience greater demand fluctuations. By calculating PED at the individual level first, we prevent aggregation bias and achieve a more realistic measure of each product’s price sensitivity.

4. **Calculating PED by product category**  
   **Rationale:** After obtaining PEDs for each product, we can get the average demand sensitivity to price changes for the entire category, potentially providing insights for broader pricing strategies. Additionally, if products within a category exhibit similar elasticity patterns, a category-level PED can serve as a proxy for decision-making, saving time and effort when individual product-level granularity is not required. This approach can be particularly useful for pricing managers looking to adjust discounts across an entire category.


## Pricing Models Considered: Linear Regression, Rule-Based Algorithm, _Decision Tree_
Initially, we considered using a linear regression model for our pricing model thanks to its simplicity and eas of use. However, as we examined the complexity and depth of our data, we realized that linear regression might not fully capture the factors affecting our pricing and demand as there is no clear linear relationship. Our pricing is influenced by multiple factors—like product category, seasonality, and promotional events—that interact in complex ways. 

Another consideration we made was to make a rule-based algorithm for price recommendation. But once again, due to the complexity, there would be too many rules or scenarios to catch to be able to implement a robust rule-based algorithm that will recommend the optimal prices every single time. This Rule-Based approach would fail in reliability and confidence in recommending reasonable prices.

## Model Selection Criteria 
### Selected Model for Pricing Recommendation: _Decision Tree_
Recognizing the above limitations, we decided to use a decision tree model, which is essentially a merger of the two aforementioned models. The decision tree also offers several advantages that better align with our needs:
- **Captures Non-Linear Relationships**: Decision trees can identify non-linear patterns and segment customers or products based on unique conditions. This is particularly useful in pricing, where the impact of discounts, seasonality, and product type don’t follow a simple, linear path. 

- **Handles Interactions Between Variables**: Decision trees can naturally combine multiple factors, such as "if it’s holiday season and demand is high, then set a higher price." This flexibility helps us capture the nuanced influences on pricing and demand without manually engineering interactions.

- **Interpretable and Intuitive**: Unlike more complex models, decision trees provide an intuitive and interpretable representation of the decision pricing process. This transparency helps us communicate the pricing recommendations clearly and align them with our business strategy.

Business Value: The Decision Tree model is able to automatically detect and adapt to nuanced patterns in customer behavior across various features and complexity, helping us make pricing decisions that maximize revenue or sales volume based on current market conditions, while providing an interpretable and easy to use model for the business.

We also opted to implement two decision tree pricing models — one at the single-product level and another at the product category level — which addresses different strategic objectives, allowing the business to take a flexible approach to pricing and maximize revenue opportunities. 

### **Single-Product Decision Tree Model**
The single-product decision tree model focuses on the pricing and demand dynamics of individual products. This model is highly specific, capturing unique factors that affect the demand and optimal pricing of a particular product. The model is particularly useful for products of high-value or high-profit margin items where the trait below is an important feature:

- Granular Precision: Each product has its unique demand drivers, unique demand lifecycles, and customer perception. By building a decision tree specifically for a single product, we can capture these unique characteristics and tailor the pricing to maximize revenue for that particular product. 

An example is flagship smartphones such as iPhones. As a product in the 'Electronics' category, it is expected to be price elastic. However, during some periods such as initial launches, it may see high demand regardless of discounts. Various other factors such as brand loyalty and status also maintains demand for this product, and make it less sensitive to price changes (inelastic property). In such cases, single pricing recommendations are more tailored to this needs, rather than being generalized across the category.

### **Product Category Decision Tree Model**
The product category model, on the other hand, provides a broader, more generalizable view, capturing demand patterns and pricing sensitivities across multiple products within a specific category. This approach aggregates data for products within the same category (e.g., all fitness accessories, or all electronics) and uses this to identify trends that might apply across majority of the board.

- Simplified Decision-Making: With a category-level model, pricing decisions can be streamlined. Instead of analyzing individual products one by one, the model can guide pricing adjustments across all products within a category, saving time and effort. This approach is beneficial for categories with many similar items or lower-margin products where individual optimization may not justify the effort.

- Better Demand Forecasting for Inventory Management: Category-level demand insights also help with inventory forecasting and planning. For example, if the category model predicts a high elasticity for outdoor equipment during summer, inventory and logistics planning can be adjusted accordingly to prevent stockouts or overstocking.

### **Benefits of using both models**
- Targeted Optimization: Single-product models provide precise pricing for high-margin or high-volume products, maximizing their individual revenue potential without being influenced by broader category trends.

- Scalable Pricing Strategies: Product category models make it feasible to set scalable, general pricing strategies across similar products, ensuring efficient pricing adjustments for categories with many products or those that are less differentiated.

- Flexibility and Responsiveness: These models provide a flexible pricing toolkit that adapts to both detailed and broad pricing needs. If a category-level model shows that "Electronics" as a whole is highly elastic during holiday seasons, the business can plan a promotion for the entire category. But if a specific model in the "Electronics" category (like a flagship laptop) requires a different pricing strategy, the single-product model can be used to set a more tailored price for that product.

- Risk Management: Category-level strategies can be applied to new or lesser-known products where historical data is limited, while single-product models can focus on optimizing high-stakes, well-understood products. This reduces the risk of over-relying on individual price sensitivity data that might not be available for all products.

By using both single-product and category-level decision tree models, the business benefits from a layered, adaptive pricing approach. The single-product model captures highly detailed demand dynamics for key products, while the category-level model provides strategic guidance for broader groups of products, allowing for both precision and scalability. Together, they create a robust pricing strategy framework that can flexibly respond to different products’ needs, market conditions, and business goals.

## Pricing Model Performance and Interpretation
### **Single-Product Decision Tree Model**

During our model training for the Single-Product Decision Tree Model, we achieved a low Mean Absolute Percentage Error (MAPE) of **0.04%**. However, this is not a good thing as we suspect there is overfitting, with the possible causes explained in the following:
- Lack of proper data and features: Since we only have a few years of data, and we are considering the individual products, it is very likely that the pool of data per product is very little. There is simply insufficient material for the model to learn any notable intricacies. 

- Lack of quality data: Our models take into account the business' demand and prices, as well as competitors' demand and pricing data. However, we had to synthesize an estimate of the competitor's data, as these information is not readily available. On top of that, we are only considering 1 competitor (from olist dataset), while in reality, there are many other e-commerce competitors. These factors contribute to the low MAPE .

But as a proof of concept, we will use the model to illustrate its usefulness for the business. As mentioned previously, to use the model, the company needs to provide input data. As an example, we generated the table below with varying values across all our features. 

<img width="1021" alt="Screenshot 2024-11-15 at 2 07 32 PM" src="https://github.com/user-attachments/assets/6c34e7a6-a63b-4ab1-9da9-b35b51aeaa4c">

The table is then put through our model to recommend us a pricing that maximizes revenue (illustrated below), by multiplying the best price with the best demand. From this, it gives the business a price for consideration for this specific product. 

<img width="277" alt="Screenshot 2024-11-15 at 2 11 07 PM" src="https://github.com/user-attachments/assets/888275cb-2d83-4d01-827b-f02dd2719dd1">

The recommended prediction suggests the appropriate average discount rate for the item, while considering its price elasticity, competitor information, as well as the best time (Seasonality_Encoded) where demand is expected to be high, and recommends the price to sell the item and its projected revenue. It is important to note that the model's recommendations will get better and better as more data is being run on the testing phase.

### **Product Category Decision Tree Model**

Next, we move on to our Product Category Decision Tree Model, which achieved a Mean Absolute Percentage Error (MAPE) of **35.65%%**. There are many factors affecting the error of the model, and we expected the high error to be caused mainly by the quality of the data and features. 
- A large MAPE may indicate issues with the feature columns put into the model. For example, the price_bins may be too broad, or the variance in discounts and prices exhibit no clear patterns. It could also indicate that seasonal trends are more complicated than accounted for. These are all possible points that cause the model to struggle to capture finer pricing nuances for the categories, resulting in a high MAPE. 

Despite these, the model is still useful in helping the business in determining their prices. We intended for the model to be used as a scenario-based checker, to determine how product categories will fare in the market given the inputs. By inputting trial features, such as discount rate, expected target demand, seasonality (when to sell the product or create campaigns to increase sales), the model predicts the price that the categories should be sold at. This price indicates that given the conditions (from the user), sales or demand will increase if it is sold at the predicted price (within the price bin). 

To illustrate this, we use the following example:
<img width="659" alt="Screenshot 2024-11-15 at 6 28 41 PM" src="https://github.com/user-attachments/assets/70e055b3-ee8a-4ac9-a440-f48d801df3aa">

We take a hypothetical scenario that Bao Tao wants to increase overall demand for products in category 10, price bin 5 by a factor of 5. By inputting a discount rate of 10%, and selling during Summer, the model predicts a base price of $34.69. This price is an indicator of how much to price the products to be able to increase demand within the given conditions. However, price bin = 5 is within the range of $400 to $500. With a price this low, the model is signalling that the given conditions is non ideal for this price bin and category. From this, the business can decide if they want to test other parameters, or focus their efforts on other categories or non price related changes. 