
Having set the context for the business problem, identified the key stakeholders and their needs to be addressed, and defined our goals and success criteria, we proceed with sourcing and working with the data to start tackling the problems.

# Rationale Behind using different datasets
To cover a wide breadth for the project, the datasets we selected were tailored to different analysis and questions due to the specific types of information they contain.

Dataco dataset: This dataset provides order-level data on specific products, making it a strong fit for Subgroup B's analysis. Having granular order data allows for in-depth insights into product-specific trends, purchase patterns, and customer behaviour at a detailed level, which is critical for answering Subgroup B’s questions.

Brazil dataset: In contrast, this dataset is organised around product categories rather than individual products. While this structure is less suited for detailed product-level analysis, it contains valuable marketing data that aligns well with the objectives of Subgroup A. The broader category-based insights are ideal for addressing high-level marketing questions, making it the right choice for Subgroup A's focus.

These datasets ensure that each subgroup can leverage the strengths of the data that best matches their analysis goals. 

Refer to [Data Dictionary](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/blob/main/data_dictionary.md#data-dictionary) to view the each Table's Contents, sources and additional information. 

# Sub-group A Tables

##  [Brazil Dataset](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/blob/main/data_dictionary.md#dataset-4-olist_customers_dataset) (Dataset 4 - 13)

Sub-group A’s analysis involves the use of multiple tables, all under the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce/data). In total there are 9 different tables within the main dataset – `olist_customers_dataset.csv` , `olist_geolocation_dataset.csv`, `olist_order_items_dataset.csv`, `olist_order_payments_dataset.csv`, `olist_order_reviews_dataset.csv`, `olist_orders_dataset.csv`, `olist_products_dataset.csv`, `olist_sellers_dataset.csv`, `product_category_name_translation.csv`. Where each table, apart from `olist_sellers_dataset`, will be used for EDA to derive insights as we chose to focus on business-to-consumer (B2C) analysis because the primary objective of our project was to gain insights into customer behavior, enhance customer retention, and improve customer lifetime value (CLTV).

![image](https://github.com/user-attachments/assets/34a1ca87-8201-413b-bf28-3740c31a0413)
 
The diagram illustrating the Brazilian E-Commerce Public Dataset by Olist showcases the relationships and key linkages between different tables, helping us understand the data structure and how various entities interact.

## Key Relationships and Their Importance 

* Customer and Order Relationship: The `olist_customers_dataset` links to the `olist_orders_dataset` via `customer_id`. This connection is crucial for analyzing customer purchasing behavior, retention, and lifetime value.

* Order and Order Items Relationship: The `olist_orders_dataset` links to the `olist_order_items_dataset` via `order_id`. This relationship allows us to dive into the specifics of what products were ordered and in what quantity, providing granular insights into product sales and preferences.

* Order and Payment Relationship: The `olist_orders_dataset`connects to the `olist_order_payments_dataset` via `order_id`, enabling analysis of payment methods and financial trends.

* Product and Category Relationship: The `olist_products_dataset` links to `product_category_name_translation`, facilitating a better understanding of product categories and aiding in standardized reporting.

* Seller and Order Item Relationship: The `olist_order_items_dataset` connects with `olist_sellers_dataset` via `seller_id`, allowing us to assess seller performance, identify top-selling sellers, and analyze the geographical distribution of sellers. However, as mentioned, we will not be using this relationship in our analysis.

## Customer Behaviour Analysis Table
To analyze the purchasing behaviour of customers, we will be using `olist_customers_dataset`, `olist_orders_dataset`, `olist_order_items_dataset`,`olist_products_dataset`, `olist_order_payments_dataset`, `olist_products_dataset` and `product_category_name_translation`.

### Step 1: Pre Processing EDA
* Our initial analysis revealed that there were not many missing values in key columns and tables. However, the date columns in `olist_orders_dataset` contains missing values.
* We also noticed a significant drop in the number of recorded transactions and entries in the dataset starting from September 2018 as the data showed a sharp decline in the volume of orders and transactions, suggesting that there might have been a possible issue with data collection or reporting errors for this period, leading to unreliable and sparase data.


### Step 2: Routine Data Cleaning
Upon closer examination, we discovered that the missing values in columns such as order_delivered_customer_date were correlated with the order_status column. For orders marked as "canceled" or "unavailable", it is expected that delivery-related fields would be empty because these orders were either never processed or completed. For instance:

* Canceled Orders: If an order is marked as "canceled," it implies that the transaction was terminated before the product could be shipped. As a result, columns indicating the delivery dates (e.g., order_delivered_customer_date) do not have any valid data and remain empty.
* Unshipped or Pending Orders: Similarly, orders with statuses like "created" or "approved" may also have missing delivery dates if the shipment process had not yet started at the time the dataset was collected.

Given this context, we opted not to impute or drop these missing values blindly, as doing so could distort the analysis. Instead, we:

* Retained the Missing Values: We decided to preserve the missing entries where the order_status indicated a canceled or pending order. These missing values are informative, as they reflect the actual status of the order and provide insights into customer purchasing behavior, such as cancellation rates and delays.

### Step 3: Additional Data Processing
In our analysis, we made the decision to use data only up to 31 August 2018. This is to:
* Ensure Data Consistency: By limiting the analysis to a period with consistent and complete records, we maintain the integrity of our findings.
* Avoid Misleading Trends: We prevented the inclusion of data anomalies that could obscure genuine patterns in customer behavior and sales trends.
* Enhance Predictive Model Accuracy: Our models and forecasts were based on a stable dataset, leading to more reliable and actionable insights.

## Customer Churn

### Step 1: Data Generation
To address the gaps in the original dataset, we generated synthetic data, enabling a more thorough analysis. More information can be found in the Synthetic Data Generation section below for Subgroup A [here](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/02-Data-Preparation#sub-group-a-synthetic-data-generation).

### Step 2: Data Preprocessing:
We started by carrying out standard data cleaning tasks to refine our dataset. This involved:
* Creating a new column `churned`.
* Renaming `price` column to `price_after_discount` column.
* Rounding synthetic `discount_rate` to 2 decimal places.
* Creating a new column `discount_before_discount`.

Our `churned` column is a categorical variable, as it indicates whether a customer has churned or not. We chose to use **label encoding** to convert each category into an integer. In this case, customers who have churned are assigned a value of `1`, while those who have not churned are assigned a value of `0`. This transformation allows the categorical data to be represented numerically, simplifying further analysis and processing that require numerical input.

## [Reviews Table](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/blob/main/data_dictionary.md#dataset-9-olist_order_reviews_dataset)
### Step 1: Pre Processing EDA
Our initial analysis revealed insights about the structure and contents of the column cells, where the table consists of `7 total columns` and `99,224 entries`.
Our Initial EDA led us to identify key issues:
* Columns `review_comment_title` and `review_comment_message` are mostly empty with 87,656 and 58,247 `null values` respectively.
* The values in the `review_comment_message` are not formatted well with `regular expressions (RegEx)` being present in the reviews – i.e. presence of Line Breaks, Hyperlinks, Numbers, Special Characters, Irregular Negation Phrases and Whitespaces.
* The date columns – `review_creation_date` and `review_answer_timestamp` were in  types – "object"
* We are planning to do analysis not only by total products, but also by product categories, so we need to merge other tables to obtain category features
*The review comments are written in `Portuguese (Brazilian)` which might be less interpretable and harder to analyze

### Step 2: Data Cleaning & Pre-Processing of Text 
1. Since we are looking to do Sentiment Analysis by Categories as well, we decide to merge the main `olist_order_reviews_dataset.csv` tables with other tables – `olist_order_items_dataset.csv`, `olist_products_dataset.csv`, `product_category_name_translation.csv` by their common keys to help us get all other required columns – `product_id` and `product_category_english` we need.

2. After which we decided to drop the `NaN` values of the `review_comment_message` column since these `null` values are largely irrelevant to our analysis. When comparing the original table of non-null review messages, we saw that the number of non-null `review_comment_messages` in the final merged tables had decreased by `3.20%`. Since the information loss is relatively insignificant, we choose to proceed our analysis with the `merged tables` as the **impact on analysis integrity would be minimal**.

3. Then we decided to format the customer reviews such that they do not contain RegEx, to help with easier and efficient analysis by ensuring that inaccurate results and findings are prevented. We created and applied functions including:
* `re_breakline`: Which removes Line Breaks between words, sentences or phrases
* `re_hyperlinks`: Which removes Hyperlinks in reviews and replaces them with the word ‘link’
* `re_dates`: Which removes Dates in the reviews 
* `re_money`: Which removes Money Values and Symbols by replacing them with ‘dinheiro’ which is Portuguese for ‘Money’
* `re_numbers`: Which removes remaining numbers from the reviews
* `re_negation`: Which removes não (or related words) and replaces them with a standardized word ‘negação’
* `re_special_chars`: Which removes symbols like Punctuations, Math Symbols and Emojis
* `re_white_spaces`: Which removes all Whitespaces (whether from before or created due to the other functions) in each review

Where implementing these functions and formatting method is widely used and adopted for text-preprocessing for sentiment analysis (Aydin, 2023).

4. Furthermore, we also applied two functions to help make tokenizing the individual words in the review much more efficient and representative.
* `stopwords_removal`: A function that removes common StopWords in the reviews
* `stemming_process`: A function that stems words in the comments, reducing them to their base form

### Step 3: Additional Pre-Processing for more Analysis & Insights
Since we plan to explore greater insights apart from sentiment analysis, we also decide to apply extra pre-processing steps to help with this. 

**Time Series Analysis**
We intend to do some time series analysis, in doing so, we 
* parse the date columns, `review_creation_date` and `review_answer_timestamp` as ‘dates’ using the `datetime` library, enabling us to create a new column `response_time_hours` which gives the total time (in hours) between the review creation date and the review answer date.

**Adding Sentiment Labels** 
A key part to review and sentiment analysis is assigning “positive-ness” and “negative-ness” to each respective comment. However, the dataset does not explicitly define what a “positive” or “negative” comment is, hence we decide to label the sentiments of these review comments according to their `review_score` as such:
```
score_map = { 1: ‘negative’,
2: ‘negative’,
3: ‘positive’,
4: ‘positive’,
5: ‘positive’ }
```
This means that reviews with a score of 1 and 2 are considered ‘negative’ sentiments, whilst reviews with scores of 3, 4 and 5 are considered ‘positive’ sentiments. Almansour et. al. (2022) believes that this method of categorization aligns well with perceived sentiment and is a common approach in sentiment analysis due to its high accuracy.

**Translation of Portuguese Reviews**
To enhance efficiency and interpretability of our sentiment and review analysis, we decided to translate Portuguese reviews that had been processed up to the point of their stop words being removed. We created a function `apply_translation_with_retry` which uses GoogleTranlsator to translate the reviews from Portuguese to English.

We ultimately decided to use Portuguese reviews that have their stop words removed rather than the stemmed words since this process often leads to the formation of incomplete or ambiguous words that could affect translation quality.

### Step 4: Final Look at Table for Analysis
After applying the functions for cleaning, formatting RegEx and translating reviews, we have a dataframe, `df_sentiment_analysis` containing all of our columns for EDA and subsequently, building our machine learning model for predicting sentiment

## Sub-group A: Synthetic Data Generation

To enhance our analysis, we generated synthetic data to address the missing information in the original dataset:

* **Discount Rate Data**: The original datasets did not contain any information regarding the discount rates for each product in Olist.
* **Marketing Data**: The original dataset did not contain information regarding campaign types and marketing channels. 

Creating synthetic data enabled us to include these variables, allowing a more comprehensive analysis of customer behavior and marketing effectiveness.

### [Discount Rate Data](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/blob/main/data_dictionary.md#dataset-7-olist_order_items_dataset)
The synthetic discount rate data in the `olist_order_items_dataset` table was generated by **mirroring the distribution** of discount rates in DataCo.

A histogram of the DataCo discount rates revealed a uniform distribution between **0 and 0.25**, with certain discount values having no occurrences. To replicate this pattern, valid ranges were determined using histogram bins. Using the GaussianCopulaSynthesizer from **Synthetic Data Vault** library in Python and metadata copied from DataCo, an initial set of data was generated. This data was then filtered to ensure discount rates fell between 0 and 0.25 (inclusive), followed by additional filtering to match the valid histogram bins, so that the generated data does not contain invalid discount values. The resulting synthetic discount rate values were then finalised and written back to the database in a new column, `discount_rate`. 

A key benefit in this approach of copying the distribution is that it allows the generated data to maintain the same statistical characteristics as the original dataset, ensuring it mirrors the patterns, relationships, and variability found in the original data.

Furthermore, during our analysis, we identified a significant spike in orders on Black Friday. E-commerce events like Black Friday are known for offering high discounts (Huang, 2024). To reflect this, we adjusted the generated discount rates to account for the typically larger discounts offered on that day.

### [Marketing Data](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/blob/main/data_dictionary.md#dataset-6-olist_marketing_dataset)
As there was no marketing data in the original dataset, we took reference from a marketing dataset found on [Kaggle](https://www.kaggle.com/datasets/sinderpreet/analyze-the-marketing-spending/data) that contains on various campaigns and their performance metrics in Digital Marketing. This allowed us to utilise this a realistic dataset to set the foundation, and modify it to suit the information in the Brazilian Olist Dataset. 

- **Olist Order Distribution**: The insights from the trend of orders and sales allowed us to simulate the `start_date` of our campaigns, where high revenue campaigns matched the periods with high number of orders.
- **Proportion of Revenue to Budget**: Utilising the proportions in the kaggle dataset, we calculated a more realistic campaign revenue suited to the Brazilian Olist data on a weighted calculation basis. 
- **Common Campaign Types**: Simulated common e-commerce campaign types and their distribution within an e-commerce company.
- **Industry Benchmark Durations**: To create an appropriate `end_date`, we simulated real-life campaign durations from other companies. 

These meticulously modified columns allow us to gain marketing insights valuable in the real world, while also being logically coherent with the Brazilian Olist Dataset. 

# Sub-group B Tables

##  [Order Data Table](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/blob/main/data_dictionary.md#dataset-1-cleaned_order_data)

For Sub-group B’s analysis, we performed several data analysis and preparation steps on the `raw_order_data` from DataCo to ensure data quality and relevance. To view information on the raw dataset, click this [link](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis/code)

### Step 1: Pre Processing EDA
Our inital analysis revealed that there were not many missing values in key columns. 

Our Initial EDA lead us to identify these key issues: 
* Identified `Product Description` and `Order Zipcodes` are mostly empty 
* Some duplicated columns (Same values but different column names)
* Customer Personal Data Redacted 
* Some `Order Country` values were in Spanish
* Many wrongly categorized products 
* Wrong datatypes 

### Step 2: Routine Data Cleaning
We began by performing routine data cleaning. This involved:

* Removing Uninformative Columns: We excluded columns like `Customer Email` and `Product Image` that provided no analytical value or contained sensitive customer information irrelevant to our analysis.
* Handling Missing Values: We ensured no important columns had NaN values that could impact analysis integrity.

### Step 3: Data Preprocessing: 
Next, we refined the data further by:

* Renaming Columns: We standardized column names to improve readability and consistency across analyses.
* Correcting Data Types: Ensured all fields had the appropriate data types, enabling accurate calculations and comparisons.
* Re-mapping Product Classifications: During this phase, we translated non-English terms and corrected mislabeled products, all while retaining the original set of product categories to preserve data continuity.

### Step 4: Additional Data Processing
* **Consolidating Warehouse locations**: Through exploratory data analysis (EDA), we identified nearly 3,000 warehouse locations, most clustered within the United States. Due to the sparse distribution and low order frequency per warehouse, this high volume of locations added unnecessary complexity to our analysis and appeared unrealistic. To streamline the data, we chose to designate each supplier’s most-used warehouse location as their primary one. This decision simplified the dataset and allowed for a more practical analysis of logistical patterns.

* **Focusing on Data from 2015-01 to 2017-09** We decided to limit our analysis to data from 2015 to September 2017. Starting in October 2017, sales volume showed an unexpected and substantial drop, with minimal activity until the dataset’s end in January 2018. Additionally, a sudden shift in the product assortment appeared in late 2017, making it difficult to identify consistent trends. This gap and lack of continuity suggested a possible business shutdown after January 2018. Since our goal is to simulate actionable strategies for an ongoing e-commerce company, we excluded data after September 2017. This choice allows us to model a scenario where Bao Tao continues to operate without disruptions, enabling a more realistic and constructive analysis. 


## Sub-group B: Synthetic Data Generation

To enhance our analysis, we generated synthetic data to address gaps in the original dataset:

* **Stock Level Data**: Daily stock level data was unavailable in the original datasets.
* **Detailed Product Information**: The DataCo dataset did not include critical details like product weights or manufacturing times, which were essential for addressing Sub-group B’s questions on inventory and logistics.

Generating synthetic data allowed us to incorporate these variables, enabling a more comprehensive analysis.


### [Inventory Data](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/blob/main/data_dictionary.md#dataset-2-stock_data)

Our synthetic inventory data is designed to simulate realistic restocking patterns based on industry research. Logistical distribution companies typically restock at regular intervals, often monthly, to maintain sufficient inventory levels. Additionally, they use a safety stock buffer to account for unexpected demand surges.

- **Restocking Model**: The data follows a basic restocking model to ensure continuity without unnecessary complexity.
- **Restocking Frequency**: Regular, typically monthly restocks.
- **Safety Stock**: A buffer to handle demand fluctuations and prevent stockouts.
- **Faker Library**: Used to introduce controlled variations in restock and inventory levels, ensuring adequate restocks and preventing negative stock instances.
  
This simplified model lays the foundation for optimizing inventory management, providing room for suggestions and improvements without the complexity of overly intricate systems. 


### [Product Data](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/blob/main/data_dictionary.md#dataset-3-product_info)

Our synthetic product data is specifically designed to support inventory optimization. Given the diverse range of products, manually assigning unique weights to each would have been impractical. Instead, we used an algorithmic approach based on product names and categories to assign weights and prices.

#### Weight Assignment

- Products labeled as **"Bike"** were assigned a weight range between **5 and 20 kg**, reflecting real-world averages.
- Smaller items like **"Glove"** were assigned a weight range between **0.1 and 0.5 kg**.

A custom algorithm powered by Python's **random** package introduced controlled variations in weights, balancing realism with efficiency.

#### Cost Estimation

Product cost prices were determined based on the product’s weight and category, offering a reasonable cost approximation for each item.

#### Daily Storage Rate

- A uniform daily storage rate of **0.2 units per kilogram** was applied to calculate daily storage costs for each product.
  
#### Manufacturing Time

- Manufacturing times were estimated based on broad product categories, allowing for practical lead time estimation without excessive manual effort.


This setup provided a strong foundation for inventory-related analysis, while leaving scope for proposed optimization strategies.

---

# Data Storage
After completing the data preprocessing, we decided to store the main tables, which were used across multiple analyses, in a `.db` format. This approach ensures centralized querying from a single data source. For certain models, analyses, and algorithms, the data has undergone additional feature engineering. For these datasets, they were process separately and fed directly into our models. 

> **Why did we choose `SQLite`?**

> `SQLite` is a lightweight and efficient relational database management system. SQLite offers a straightforward setup and is highly compatible with Jupyter Notebooks, allowing us to seamlessly connect, query, and manipulate our data within our notebooks. This setup enables efficient data retrieval and processing, making it easier to carry out complex analyses without cumbersome data import/export steps. 

---

# Querying Our Data

To streamline access to both original and synthetic tables, we stored our data in a databases for easy querying and integration. We decided to separate the databases used for Subgroup A and Subgroup B to streamline practical usage and minimize any potential issues related to differing processing steps. This approach reduces unnecessary complications, allowing each subgroup to work more efficiently with its specific data.

| Table              | Database      | Source     |
|--------------------|---------------|------------|
| raw_order_data (Raw Data)   | supply_chain  | DataCo     |
| cleaned_order_data (Order Data) | supply_chain  | DataCo     |
| stock_df (Inventory Data)          | supply_chain  | Synthetic  |
| product_info (Product Data)     | supply_chain  | Synthetic  |
| olist_customers_dataset (Customer Data)     | brazil_dataset  | Brazil dataset  |
| olist_geolocation_dataset (Geolocation Data)     | brazil_dataset  | Brazil dataset  |
| olist_marketing_dataset (Marketing Data)     | brazil_dataset  | Synthetic  |
| olist_order_items_dataset (Item Data)     | brazil_dataset  | Brazil dataset and Synthetic  |
| olist_order_payments_dataset (Payment Data)     | brazil_dataset  | Brazil dataset  |
| olist_order_reviews_dataset (Review Data)     | brazil_dataset  | Brazil dataset  |
| olist_orders_dataset (Order Data)     | brazil_dataset  | Brazil dataset  |
| olist_products_dataset (Product Data)     | brazil_dataset  | Brazil dataset  |
| olist_sellers_dataset (Seller Data)     | brazil_dataset  | Brazil dataset  |
| product_category_name_translation (Product Translation Data)     | brazil_dataset  | Brazil dataset  |

## Example Query

To retrieve data from a database follow the following SQL Query:

```sql
SELECT * 
FROM cleaned_order_data;
```

## Data Transformation Queries

### Customer Churn Calculation
This SQL query creates the `churned` column in the `olist_order_items_dataset` table to indicate whether a customer has churned or not. 

```sql
UPDATE olist_customers_dataset
    SET churned = (
        SELECT 
            CASE 
                WHEN c.last_purchase_date < DATE(m.last_available_purchase_date, '-6 months') THEN 1
                ELSE 0
            END
        FROM (
            SELECT 
                cust.customer_unique_id,
                MAX(ord.order_purchase_timestamp) AS last_purchase_date
            FROM 
                olist_orders_dataset ord
            JOIN 
                olist_customers_dataset cust 
            ON 
                ord.customer_id = cust.customer_id
            GROUP BY 
                cust.customer_unique_id
        ) c,
        (
            SELECT 
                MAX(order_purchase_timestamp) AS last_available_purchase_date
            FROM 
                olist_orders_dataset
        ) m
        WHERE 
            olist_customers_dataset.customer_unique_id = c.customer_unique_id
    );
```

The query first calculates the last purchase date for each customer by joining the `olist_orders_dataset` (which contains order details) with the `olist_customers_dataset` (which contains customer information). It groups the data by `customer_unique_id` and retrieves the most recent purchase date for each customer.

Then, it compares this last purchase date with the `last_available_purchase_date`, which is the most recent order date across all customers. If a customer's last purchase date is more than six months prior to the `last_available_purchase_data`, the customer is considered to have churned, and the `churned` column is updated with a value of `1`. If the last purchase is within the last six months, the `churned` column is updated with a value of `0`.

### Renaming Price Column and Adding Price Before Discount Column

```sql
CREATE TABLE olist_order_items_dataset_new AS 
SELECT 
    `index`,
	order_id,
	order_item_id,
	product_id,
	seller_id,
	shipping_limit_date,
    price AS price_after_discount,
	freight_value,
	discount_rate
FROM olist_order_items_dataset;

DROP TABLE olist_order_items_dataset;

ALTER TABLE olist_order_items_dataset_new RENAME TO olist_order_items_dataset;

ALTER TABLE olist_order_items_dataset ADD COLUMN price_before_discount REAL;

UPDATE olist_order_items_dataset
SET discount_rate = ROUND(discount_rate, 2);

UPDATE olist_order_items_dataset
SET price_before_discount = ROUND(price_after_discount / (1 - discount_rate), 2);
```

This SQL query, creates a new table, `olist_order_items_dataset_new`, by selecting relevant columns from the existing `olist_order_items_dataset` table and renaming the price column to `price_after_discount`. The original table is then dropped, and the new table is renamed to `olist_order_items_dataset` to replace the old one. 

The `discount_rate` column is rounded to two decimal places for consistency. 

Lastly, a new column, `price_before_discount`, is added to the table to store the original price before any discounts. The column is calculated using the formula `price_before_discount = price_after_discount / (1 - discount_rate)` and updated with the rounded values to reflect the price before the discount was applied.