# Prioritized List of Recommendations
## Supply Chain Optimization
* [Demand Forecasting](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/03-Modelling#demand-forecasting-model)
* [Inventory Optimization Algorithm](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/07-Recommendations#inventory-control-model)
* [Delivery Priority System and Route Optimization](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/07-Recommendations#delivery-priority-system-and-route-optimization)

## Customer Behaviour Recommendations
* [Dayparting for Price-Sensitive Customers](#dayparting-for-price-sensitive-customers)
* [Tiered Loyalty Program](#tiered-loyalty-program)
## Marketing Recommmendations
* [Optimizing Social Media Ad Placements](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/07-Recommendations#optimizing-social-media-ad-placements)
* [Combining Seasonal Sale and Referral Program Campaign Types](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/07-Recommendations#combining-seasonal-sale-and-referral-program-campaign-types)
## Customer Understanding
* [Developing Real Time Feedback to Understand Customers’ Preferences](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/07-Recommendations#developing-real-time-feedback-to-understand-customers-preferences)


----

# Implementation Roadmap
## Dayparting for Price-Sensitive Customers
### Understanding Customer Behaviour
* Price-sensitive customers are more likely to respond positively to promotions and discounts during specific times of the day, particularly during periods when they are most active and receptive (12-4pm from our analysis)
* In addition, the analysis shows that while some high-priced categories have low order counts, there is potential to increase engagement by strategically offering limited-time discounts during peak hours

### Implementation of Dayparting
* Use targeted promotions during high-engagement periods such as lunchtime (12 PM - 4 PM) and on weekdays so as to leverage the increased likelihood of customers browsing during breaks or after their workday.
* For high-priced, low-demand categories (e.g., "furniture_decor," "watches_gifts"), schedule discounts and flash sales during these times to entice price-sensitive customers who might hesitate due to the higher price points.

### Impact on Customer Engagement and Sales
* This approach could drive higher conversion rates, especially for categories with lower order counts but higher average prices, as price-sensitive customers are incentivized to purchase during promotional windows.
* Timed promotions and discounts during peak shopping periods can act as strong incentives for new, price-sensitive customers who may not have previously considered purchasing due to higher prices.
* By appealing to the price sensitivity of potential customers and utilizing the right timing for promotions, Bao Tao can effectively lower the barrier to entry, making it easier for new customers to take the leap and make their first purchase.

## Tiered Loyalty Program
Implementing a loyalty program for Bao Tao can effectively address key objectives such as reducing churn, increasing customer retention, and rewarding high-value customers as such a program will provide incentive for customers to stay engaged with Bao Tao.

### Implementation
* The program can include a points-based system, where customers earn points for every purchase, review, or referral. Points can be redeemed for discounts, free delivery, or exclusive products, increasing the perceived value of shopping with Bao Tao.
* Additionally, sending targeted reminders and exclusive offers to customers who haven’t made a purchase recently can help re-engage them and reduce the churn rate.
* This tiered approach not only incentivizes customers to keep purchasing but also increases their lifetime value as they progress through the loyalty tiers.

### Rewarding High Value Customers
* High-value customers (identified through customer segmentation and lifetime value) are critical to Bao Tao’s revenue.
* The loyalty program should include personalized rewards for these customers, such as: Birthday Rewards and Exclusive Access

### Expected Outcomes
* Reduced Churn Rate: By providing consistent rewards and personalized offers, customers are less likely to leave, improving retention.
* Higher Customer Lifetime Value (CLTV): The tiered rewards system encourages customers to increase their spending to unlock higher levels of benefits.
* Stronger Customer Relationships: Personalized rewards for high-value customers foster a deeper connection with the brand, enhancing customer satisfaction and loyalty.

This loyalty program aims to create a win-win scenario: customers feel valued and rewarded, while Bao Tao get to enjoy increased sales, retention, and a stronger brand community.


## Optimizing Social Media Ad Placements 
<u>**Phase 1: Finding out Top Product Categories**</u><br>
Objective: Find out which product categories were most engaged with customer purchases, in terms of Revenue or Number of Orders.<br>
Action: Use the top few categories to then look into Phase 2.<br>
Example:<br> 
![toppdtcat](https://github.com/user-attachments/assets/eb0a08e5-781e-4215-8da7-dab28fcff9df)
Based on customer purchasing behaviour analysis of Bao Tao, while revenue is relatively evenly distributed across all product categories, we take the top 2 categories here as an example of how we can effectively allocate ads: <br>
1. Bed, Bath, and Table
2. Health and Beauty <br>

<u>**Phase 2: Customer Segmentation and Social Media Preference Analysis**</u><br>

Objective: Segment customers based on attributes such as demographics (age, location, income), purchasing behavior, and engagement with previous campaigns.<br>
Action: Use this data to create customer profiles, identifying which social media platforms are most frequently used by each segment.<br>
Example:<br> 

- In categories like Bed, Bath, and Table, we look at popular well-known businesses that thrive in this category and note the age demographics in this sector. Based on Bed, Bath, and Beyond, a company selling products similar to this category, their target demographic is those of aged 35 - 64. (bedbathandbeyond.com website analysis, n.d.). Customers in that age range commonly use, in order, YouTube, Facebook, and Instagram. It is recommended to prioritise ads within this category to the 3 platforms for increased engagement. (Social Media Usage Statistics by Age [Updated Apr 2024], n.d.)
- Secondly, for Health and Beauty, based on Satista, leading social media platforms for online purchases related to health and beauty are Tiktok, Instagram, and YouTube. (PYMNTS, 2023)
It is evident that different categories focus on different target audiences, which therefore also lead to different use of social media platforms.

<u>**Phase 3: Ad Allocation and Testing**</u><br>

Objective: Allocate advertising budget to the most relevant platforms based on the insights from Phase 2.<br>
Action: Develop a targeted ad campaign for each segment and platform, ensuring product categories are aligned with the preferences of each segment. Implement A/B testing to assess ad performance across platforms. Use metrics like ROI, Revenue Per Click, etc to determine if the segmentation and specified ad targetting was useful or not.<br> 


## Combining Seasonal Sale and Referral Program Campaign Types
To take advantage of the high seasonal sales during peak periods towards the end of the year, we should first focus on testing to find the most effective incentives that has the most positive feedback when combining the 2 together, and this should be done during NON-peak periods. 

<u>**Phase 1: Pre-Peak A/B Testing**</u><br>

Objective: Test the effectiveness of stacking Referral Programs with Seasonal Sales before the peak season.<br>
Actions:<br> 
- Experiment with different combinations of incentives (e.g., discount vs. free shipping vs. loyalty points).
Monitor key metrics like conversion rate, average order value (AOV), and ROI for the stacked campaigns.
- Experiment with timing: Test if launching the referral program at different stages of the seasonal sales period impacts results.
Goal: Understand which combination and incentives drive the most engagement and ROI with minimal seasonal noise.

<u>**Phase 2: Campaign Optimization**</u><br>

Objective: Analyze the A/B test results to optimize both the Referral Program and Seasonal Sales.<br>
Actions: Refine messaging, targeting, and campaign mechanics based on the insights gathered.<br>
Adjust the timing of the referral program (e.g., should it run throughout the sale or be introduced midway?).

<u>**Phase 3: Launch During Peak Season**</u><br>

Objective: Deploy the optimized referral + seasonal sales campaign during peak shopping times (e.g., Black Friday, Cyber Monday, or other high-demand periods).<br>
Actions:Launch the stacked campaign at full scale, targeting customers with the optimized incentives and at the prime timing.<br>
Monitor key metrics in real-time (e.g., revenue, ROI, conversion rates) to track immediate performance.

<u>**Phase 4: Post-Peak Evaluation and Refinement**</u><br>
Objective: After the peak season ends, assess the impact of the stacked campaigns.<br>
Actions:<br>
Analyze the overall performance of the campaign across both the referral program and seasonal sales.
Compare actual performance against baseline (pre-peak) data to determine the ROI and increase in size of customer network.

## Developing Real Time Feedback to Understand Customers’ Preferences
To better understand customer’s purchasing behavior, and hence effectively target solutions to increase the company’s sales, we can develop a Real-Time Feedback System to Understand Customer Preferences.

We recommend implementing a **[real-time sentiment analysis predictor](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/03-Modelling#sentiment-analysis-predictor-model)** based on customer reviews to enhance customer-centric decision-making. This system would process feedback instantly, providing actionable insights into consumer preferences and allowing the business to better discern between positive and negative sentiments toward different products or seasonal events, promotions etc. thus, allowing TaoBao to address evolving trends and concerns more effectively.

An example of how "positive" and "negative" reviews would be classified would be as such
```
#Example of a Positive Review and its Prediction (and confidence of prediction)
comment = ‘I loved it and it really lived up to expectations. I bought it for a cheap price. Wonderful’
sentiment_analysis_predictor_english(comment, pipeline, vectorizer, model)
```
![positive](https://github.com/user-attachments/assets/16ef3254-a5f2-49c9-948d-6aec8afaf381)

```
#Example of a Negative Review and its Prediction (and confidence of prediction)
comment = ‘Very bad product! i dont buy on this store anymore, the delivery was late and cost me so much money!’
sentiment_analysis_predictor_english(comment, pipeline, vectorizer, model)
```
![Negative](https://github.com/user-attachments/assets/a3b74bed-aaaf-4b56-bc2a-994cb3a83058)

By individually classifying between “positive” and “negative” sentiments, we can immediately understand how effective or dissatisfied customers are.  

In implementing the real-time predictor, we are able to continuously monitor sentiment trends, and TaoBao can identify what customers value most and detect dissatisfaction early. This insight empowers targeted interventions, such as product adjustments, promotional strategies, or improved service responses.

**Expected Impact**:
Since customers enjoy quick and fast implementations of solutions to their questions, requests and problems to different issues they might have (Ahmed et. al., 2022), these real-time insights will help strengthen customer satisfaction and retention by demonstrating BaoTao’s responsiveness to their needs. This approach positions the business as a leader in customer experience, enhancing brand reputation, improving customer loyalty, and driving long-term revenue growth.

## Delivery Priority System and Route Optimization
_This section explains the logic behind our solution to Delivery Optimization_
_This section helps to answer Subgroup B's q3b_

This system addresses two primary tasks:  
1. Deciding which undelivered orders should be dispatched each day based on vehicle capacity.
2. Optimizing the routes for each delivery vehicle. Each warehouse runs this system independently, ranking only orders stored within that warehouse.


### Extract Metrics and Weights:

* The current goal is to reduce the number of late deliveries and minimize delivery times. This means the “Order Profit” metric has a lower weight, while metrics linked to delivery timeliness have a higher priority.
* Due to different scales of these metrics, we normalize them before calculating Priority score. 


| Metric                     | Weight | Remarks                                                                                              |
|----------------------------|--------|------------------------------------------------------------------------------------------------------|
| Late Delivery Probability   | 0.5    | Based on product and shipping mode; percentage of deliveries that have been late for each product and shipping mode |
| Days Till Scheduled Delivery | 0.4    | Number of days remaining until the scheduled delivery date                                          |
| Avg Shipping Time           | 0.3    | Average shipping time for the specific product and region                                           |
| Order Profit                | 0.1    | Profit gained from the order                                                                        |


### Calculating Priority Score
*Priority Score* determines which orders should be prioritized for delivery based on specific metrics and weights. `extract_priority_metrics.py` captures how these metrics are calculated, and `generate_priority_score.py` shows how priority score is generated for each undelivered order.

The `priority_score` is calculated using the following weighted formula:

<img width="899" alt="Screenshot 2024-11-14 at 4 41 49 PM" src="https://github.com/user-attachments/assets/9e4c511f-a6fc-42c0-8753-899b40df57ed">

#### Explanation:
* **Late Delivery Probability**: Multiplied by a weight of **0.5** (higher weight means more importance).
* **Days Till Scheduled Delivery**: Normalized using **inverse normalization**, where fewer days left means higher priority, multiplied by **0.4**.
* **Avg Shipping Time**: Normalized using **inverse normalization**, where shorter shipping times mean higher priority, multiplied by **0.3**.
* **Order Profit**: Normalized directly, where higher profit increases priority, multiplied by **0.1** (lowest weight).



### Priority Ranking and Order Selection
1. **Priority Ranking**: Calculate a priority score for each order using the above metrics.
2. **Order Selection**: Rank the orders by highest priority and select a batch that fits into the total daily vehicle capacity (vehicles x capacity minus a buffer).
3. **Daily Rollover**: Unselected orders are rolled over to the next day, where they are re-ranked with recalibrated priority scores.


### Route Optimization Algorithm
1. **Attain Customer Locations**:
    * Since exact customer locations are replaced with placeholder data, we use the next best alternative: `Customer City`
    * Initially, we used the `ArcGIS` geocoder from `geopy.geocoders` to retrieve latitude and longitude coordinates for customer cities with undelivered orders each day.
    * This approach proved inefficient, so we developed a script, `update_lat_long.py`, which outputs a CSV of global cities with their coordinates. Now, we simply merge our daily undelivered orders with this CSV to efficiently obtain latitude and longitude data.
2. **Distance Matrix**: Calculate the distance between each customer location (using city centroids for simulation) and the warehouse. Distances are calculated using the haversine function in `optimize_route.py`.
3. **Local Search with Simulated Annealing**: Start with a random route and attempt swaps to minimize the total distance. Simulated annealing allows initial acceptance of worse solutions to escape local minima, becoming more “greedy” over iterations to reach an optimized solution.  This algorithm is stored in `optimize_route.py`
4. Print the solution


### Sample Output
* The output of this pipeline includes: 
1. Calculated Priority scores in a CSV format 
2. Optimized routes 
3. Route Map

**Example of Optimized Routes:**
```
Route for vehicle 1: [0, 34, 23, 18, 17, 49, 50, 48, 43, 42, 38, 15, 14, 53, 51, 58, 57, 0] Distance: 5955
Route for vehicle 2: [0, 16, 52, 37, 35, 19, 20, 26, 29, 45, 46, 47, 60, 63, 13, 40, 62, 0] Distance: 4124
Route for vehicle 3: [0, 31, 1, 30, 24, 7, 5, 4, 3, 2, 25, 21, 22, 6, 8, 9, 10, 12, 0] Distance: 5160
Route for vehicle 4: [0, 61, 64, 59, 28, 33, 39, 32, 41, 44, 36, 65, 56, 11, 27, 55, 54, 0] Distance: 5841

Total Distance: 21080km
```

**Example of Route Map**:  
The route map provides a visual representation of the optimized paths, aiding in monitoring and further refinement.  
![Route Optimized](https://github.com/user-attachments/assets/a0bff4ad-b17e-469a-878b-f5be405e4f57)



## Other Business Recommendations
* We note that this optimization algorithm may not tackle all sources of the delivery timeliness problem. Thus, we have a curated list of business recommendations for Bao Tao e-commerce to consider implementing.

* [Key Recommendations](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/06-Analytical-Findings#key-recommendations-1)

# Expected Impact of Recommendations

1. **Enhanced Delivery Timeliness**: By minimizing distances, this system reduces travel time, which can lead to faster deliveries and reduced instances of late deliveries.
   
2. **Cost Efficiency**: Shorter routes lower fuel expenses, vehicle wear-and-tear, and labor costs, translating into overall operational savings.
   
3. **Improved Resource Utilization**: The system’s prioritization and route optimization ensure that each vehicle operates at optimal capacity without overloading, preventing underutilization or strain on resources.
   
4. **Scalability and Adaptability**: The system can adjust to changing vehicle capacities, delivery demands, or new warehouse locations, ensuring flexible and scalable logistics management. 

5. **Customer Satisfaction**: With improved delivery time, customer satisfaction levels are likely to increase, which will hopefully be reflected in future sentiment analysis. This could bring about increased customer retention and in turn increase Sales profits in the future.

5. **Customizability**:  Weights for priority score can also be changed according to business goals. If the company decides they want to focus on a particular shipping mode, this can be easily done by changing the inputs to this pipeline. 

* Each shipping mode has unique prioritization needs based on its specific requirements and customer expectations. Prioritization strategies should align with business goals, focusing on specific modes (e.g., speed, cost-efficiency) or aiming for an overall balanced approach across all modes. To decide on specifications, further discussion with stakeholders is needed.

## Visualization of Impact

To benchmark our optimized route planning approach, we simulated a day’s deliveries and compared our results with standard methods commonly used by similar companies (based on industry research).

- **Method 1: First-In, First-Out (FIFO)** — This method dispatches orders based on arrival time, serving as a baseline and demonstrating the least efficient outcome.
- **Method 2: Regional Grouping** — In this approach, orders are grouped by region, providing a more organized, realistic delivery sequence compared to FIFO.

![FIFO vs Order By Region](https://github.com/user-attachments/assets/2f5607c2-8aec-4f74-84ea-108c9f68ea73)

### Results and Comparison

#### Assumptions
1. **Average Delivery Speed**: Assumed to be **60 km/h** for calculating hypothetical time savings.
2. **Fuel Efficiency**: Assumed to be **10 liters per 100 km** for estimating hypothetical fuel savings.

#### Analysis
- **Distance Efficiency**:
  - **Compared to FIFO**: The optimized route showed a **400% improvement in distance** efficiency over the FIFO method.
  - **Compared to Regional Grouping**: The optimized route demonstrated a **20% improvement in distance** efficiency compared to the regional grouping method.

- **Hypothetical Time Savings**:
  - **Compared to FIFO**: The optimized route saved **1379.01 hours**, achieving approximately **79% less time** than the FIFO method.
  - **Compared to Regional Grouping**: The optimized route saved **97.24 hours**, achieving approximately **21% less time** than the regional grouping method.

- **Hypothetical Fuel Savings**:
  - **Compared to FIFO**: The optimized route saved **8274.03 liters of fuel**, resulting in approximately a **79% reduction** in fuel consumption compared to the FIFO method.
  - **Compared to Regional Grouping**: The optimized route saved **583.44 liters of fuel**, resulting in approximately a **21% reduction** in fuel consumption compared to the regional grouping method.



### Limitations to this Implementation 
- **Route Data**: Our analysis lacks precise “before” data on actual routes used, making direct comparisons challenging.
- **Customer Location Data**: We relied on customer city centroids instead of exact locations, which would further enhance accuracy.
- **Overseas Shipments**: This optimization approach does not apply as effectively to overseas shipments due to differing vehicles, logistical pipelines, and customs requirements, which may require distinct planning and routing.
- **Unrealistic Delivery Timelines**: The approach cannot reduce lateness for orders with inherently unrealistic delivery promises. More accurate initial timeline estimates are essential to prevent late deliveries.


### Future Work
* **Incorporate Traffic and Seasonal Factors**: Future improvements could include real-time traffic data and seasonal demand patterns, along with other logistical considerations, to enhance route precision and delivery timing. 
  
- **Real-Time Traffic Prediction Models**: Research real-time traffic prediction models using machine learning to better account for traffic variability and reduce delivery delays.

* **Optimize Vehicle Allocation with Demand Forecasting**: Utilize demand forecasting to determine the optimal number of vehicles needed each day. This approach will support long-term planning and resource allocation.

- **Feedback Mechanisms for Continuous Improvement**: Establish data-driven feedback mechanisms that allow for iterative adjustments and improvements based on real-world performance and delivery outcomes.


## Inventory Control Model
_This section explains the metrics behind our solution to Delivery Optimization_
_This section helps to answer Subgroup B's q1_

Goals for this model:
1. Optimize Inventory Levels
2. Reduce Inventory Costs
3. Enhance Demand Responsiveness

### Reorder Point (ROP)
*ROP* indicates the inventory levels at which a new order should be placed to avoid stockout. `inventory_optimization.py` captures how this is calculated for each unique product. This formula ensures that there is enough stock to cover demand during the lead time to prevent stockout.

ROP = Average Weekly Demand × Manufacture Time (in weeks)

**Average Weekly Demand**: This is the average quantity of a product that is demanded or sold each week.

**Manufacture Time (in weeks)**: Manufacture time is the time it takes to make the product and from when an order is placed until it is received and ready for use.

### Economic Order Quantity (EOQ)
*EOQ* indicates the the optimal order quantity that minimizes total inventory costs. `inventory_optimization.py` captures the EOQ for each unique product. EOQ formula is based on finding a balance between holding and ordering cost. Ordering cost decreases with larger order sizes because fewer orders are placed and holding cost increases with larger order sizes as more inventory is kept on hand.

EOQ = √((2 * Demand Rate * Ordering Cost) / Holding Cost)

**Demand Rate**: Number of units sold in a year. Increase Demand means there is a need to order more frequently.

**Ordering Cost**: This is the fixed cost associated with placing an order, which might include administrative expenses, shipping costs, or setup costs.

**Holding Cost**: This is the cost of keeping one unit in inventory for each day.

### Inventory Optimization Algorithm
1. **Updates for Unique Products**:
    * Business to update product overview table if there changes to Manufacture Time, Order Cost etc.
2. **Training Demand Forecast Model**:
    * To feed weekly demand to model to attain most accurate forcasted demand for the rolling 12 months using `demand_forecasting_model.py`. This will make forecasted weekly average demand slightly more accurate which will affect ROP and EOQ.
3. **Attaining New ROP and EOQ**:
    * Using `inventory_optimization.py`, we can get the most updated ROP and EOQ values.
4. **Updating Real-Time Dashboard**:
    * After attaining the latest excel with the latest updated values, we will need to manually update and overide the old files on Power BI such that all viewers are able to view the updated Dashboard. Implementing formulas through Power BI, the Dashboard provides clear visuals for users if current inventory levels is below ROP and the EOQ to order if inventory levels is below ROP.

**Example of Dashboard:**

![image](https://github.com/user-attachments/assets/fb60c08a-ff85-4b20-b752-ecfa5d0d4358)

### Result and Comparisons

#### Proof of Concept
To validate the effectiveness of the Reorder Point (ROP) and Economic Order Quantity (EOQ) implementation, a proof of concept was conducted by comparing the actual 2015 inventory costs with a simulated scenario that applies the new ROP and EOQ strategy.

#### Methodology
**Baseline Date**: Historical inventory costs from 2015 were used as the baseline. These costs included holding costs, ordering costs.

**Simulation with ROP and EOQ**: The 2015 data was then re-simulated using the newly implemented ROP and EOQ model, adjusting inventory levels and ordering frequencies based on optimized reorder points and economic order quantities.

#### Findings
The simulation results showed a notable reduction in inventory costs for 2015 when using the ROP and EOQ model. Key savings included:
Orignal 2015 Inventory Cost: $464,793

Simulated ROP EOQ Inventory Cost: $428,700

This showed a decrease of **7.8%** indicating that this implementation improve inventory efficiency.

### Expected Impact of Recommendations
1. **Enhanced Demand Responsiveness**: By forecasting demand, we can anticipate customer needs and adjust inventory levels accordingly. This enables us to respond quickly to fluctuations in demand, minimizing the risk of stockouts during peak periods and reducing overstock during slower times. Improved demand responsiveness can lead to higher customer satisfaction, as products are more likely to be available when needed.
   
2. **Reduced Cost Inventory**: Utilizing the EOQ and ROP models allows us to optimize order quantities and reorder timing, which helps in reducing both holding and ordering costs. By ordering the optimal quantity at the right time, we avoid excess inventory buildup and reduce storage costs. This, in turn, contributes to overall cost savings and a more efficient use of resources.
   
4. **Scalability and Adaptability**: The model is built to dynamically accommodate shifts in delivery volumes and the integration of additional warehouse locations. This design ensures that logistics management remains flexible and scalable, adapting easily to evolving operational needs without requiring significant reconfiguration.

### Limitation to Implementation
- **Unpredictable Demand Patterns**: Sudden changes in customer behavior, economic conditions, or external factors (e.g., global events) can cause demand forecasts to become inaccurate, leading to inventory issues.
- **Inflexibility to Sudden Demand Spikes**: ROP is based on average demand and lead times, so unexpected demand surges may result in stockouts.
- **Limited Flexibility**: EOQ is designed for steady demand products and may not adapt well to products with fluctuating demand or rapid obsolescence.
- **Ignores Bulk Discounts**: EOQ doesn’t account for potential cost savings from bulk purchases or supplier discounts, which may sometimes make larger orders more economical.

### Future Work
* **Use a Hybrid Inventory Management Approach**: Combine ROP and EOQ with other inventory control models, like Just-in-Time (JIT) or Vendor-Managed Inventory (VMI), to support high-demand or fast-moving products. A hybrid approach allows greater flexibility and responsiveness in environments with high demand variability.
  
- **Evaluate Bulk Purchasing Opportunities**: Incorporate bulk purchasing options into the EOQ model to capture discounts and lower costs when demand warrants it. This may require building cost-benefit scenarios to balance inventory costs with the benefits of bulk purchases, especially for high-demand periods.

* **Pilot Testing and Continuous Monitoring**: Implement pilot testing for each adjustment and monitor outcomes to identify improvements. By tracking cost and efficiency metrics over time, you can fine-tune the models and make data-driven adjustments to the forecasting, ROP, and EOQ processes.

We have attached a user-guide for the real time dashboard [here](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/11-Additional-Content-Reports#real-time-dashboard).