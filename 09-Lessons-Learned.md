

# Challenges Faced and How They Were Overcome

*  **Data Limitations (e.g., Stock and Marketing Data)**  
   * Challenge: We initially struggled to generate synthetic data that accurately mirrored real-world distributions due to limited access to actual data.  
   * Solution: Through additional research and by making informed assumptions, we were able to create synthetic data that resembled realistic patterns, enabling our analyses to proceed with more accuracy.

* **Defining Key Terminology (e.g., Churn)**
   * Challenge: We encountered difficulties in deciding the meaning of certain terms that is in our business questions, as various studies use different definitions of these terms.
   * Solution: By reviewing multiple sources regarding industry standards, we were able to agree on clear and consistent definitions that suited our specific analysis needs.

* **Limited Resources (e.g. Machine Learning Models)**
   * Challenge: Due to the tight timeline and only having our own personal computers, we struggled to explore more and compare different machine learning models. This resulted in our models not being where we would like it to be performance wise.
   * Solution: We found a balance between expending computational power and timing by trying out different models and also researching on the most viable ones that were suited for our needs, also highlighting our shortcomings in our [model evaluation page](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/04-Model-Evaluation).


# Insights Gained During the Project

The project offered a deep dive into the complexities of e-commerce analytics, providing us with several key insights that extended beyond the technical aspects of data modeling and analysis. By addressing a range of business problems such as customer sentiment analysis, demand forecasting, dynamic pricing, and delivery optimization, we developed a nuanced understanding of the interconnected challenges and strategic opportunities in managing an e-commerce platform.

#### 1. **The Need for a Holistic Approach in E-commerce Analysis**
A major realization was the importance of treating e-commerce analytics as a holistic, interconnected system rather than as isolated tasks. For instance, our initial separation of customer churn analysis, inventory optimization, and demand forecasting proved to be a limitation. We found that these areas are deeply interdependent; an effective demand forecast is crucial for inventory planning, and both directly affect customer satisfaction and churn. This interdependency required us to re-evaluate our approach, leading us to integrate these models to create a unified framework that aligns demand forecasting with inventory control and pricing strategies.

#### 2. **Balancing Model Complexity with Business Interpretability**
Our project underscored the trade-off between complex, high-performing models and the need for business interpretability. While advanced models like Gradient Boosting and Random Forests offered strong predictive capabilities, they often lacked the transparency required for actionable business insights. Conversely, simpler models like Decision Trees provided clearer, more intuitive explanations of pricing and demand dynamics, making them more suitable for practical decision-making. We learned that aligning our model choices with the needs of stakeholders and the business context was critical in delivering actionable insights, even if it meant sacrificing a small degree of accuracy.

#### 3. **The Impact of Data Quality and the Limitations of Synthetic Data**
Working with a combination of real and synthetic data highlighted the challenges of data quality. The limitations of our dataset, especially the absence of key external factors like competitor pricing and marketing campaign dates, led to some inconsistencies in our analysis. For example, our pricing elasticity analysis occasionally showed unexpected results, such as inelastic demand for typically elastic product categories. These anomalies were often due to the synthesized nature of competitor data, which did not fully capture market realities. This experience emphasized the importance of validating synthetic data against known industry patterns and supplementing it with external data sources whenever possible.

#### 4. **The Importance of Iterative Feature Engineering**
The success of our models was heavily influenced by the quality of feature engineering. Initially, our models underperformed due to limited and unrefined features. Through iterative feature engineering, including the creation of new variables like monthly Price Elasticity of Demand (PED) and enhanced temporal features, we were able to significantly improve the accuracy of our pricing and demand forecasting models. This iterative process reinforced the critical role of domain-specific knowledge and creativity in feature engineering, particularly when dealing with complex, non-linear relationships in e-commerce data.

#### 5. **Insights from Customer Behavior Analysis**
Our analysis of customer churn and sentiment provided valuable insights into the underlying factors driving customer retention. Despite initial expectations that discounts would significantly reduce churn, our analysis showed a weak correlation between discount rates and churn reduction. Instead, factors like delivery timeliness and product availability had a much stronger impact on customer loyalty. This finding prompted us to shift focus from pricing incentives to operational improvements, such as optimizing delivery times and reducing stockouts, as a more effective strategy for enhancing customer retention.

#### 6. **The Value of Scalable and Modular Code Design**
One of the key technical insights was the importance of developing scalable and modular code. Early in the project, we faced challenges with maintaining and updating our codebase due to a lack of modularization. By restructuring our scripts into reusable modules, such as separate components for feature extraction, model training, and evaluation, we improved the efficiency of our development process. This modular approach also made it easier to integrate new data sources and adjust model parameters, enhancing the adaptability of our solutions to evolving business needs.

#### 7. **Addressing Delivery Optimization Challenges**
Our deep dive into delivery performance analysis revealed systemic issues across multiple shipping modes, particularly with high late delivery rates in First and Second Class shipments. Initial assumptions about demand fluctuations causing delays were disproved by our analysis, which pointed instead to inefficiencies in delivery prioritization and route planning. By implementing a dynamic route optimization algorithm using simulated annealing, we were able to suggest significant improvements in delivery efficiency. This experience highlighted the importance of combining demand forecasting with real-time logistics planning to tackle operational bottlenecks effectively.

#### 8. **Effective Communication with Stakeholders**
Throughout the project, we learned the importance of translating technical findings into business implications. While our models delivered strong performance metrics, presenting these results in terms of their impact on business KPIs—such as cost savings from improved inventory turnover or increased revenue from dynamic pricing—was crucial for stakeholder buy-in. This reinforced the need for clear, outcome-focused communication that bridges the gap between data analysis and strategic decision-making.

### Conclusion
This project was an invaluable learning experience that deepened our understanding of the dynamic landscape of e-commerce analytics. We learned to navigate the complexities of integrating various analytical models, from customer sentiment analysis to delivery optimization, while balancing technical rigor with business applicability. By adopting an iterative, feedback-driven approach, we developed scalable, data-driven solutions that align with real-world business challenges. Ultimately, these insights will guide our future projects, equipping us with a robust framework for tackling complex, interdisciplinary problems in the field of data science.




# Reflections on the Team’s Approach and Process

Reflecting on the overall approach and process of our project, we identified several areas where we excelled, as well as opportunities for improvement. By assessing both the positive aspects and the challenges faced, we gained a deeper understanding of the project dynamics and our team's performance.

### 1. Collaborative Timing and Early Integration

One of our primary reflections is the importance of early integration. Initially, we divided our tasks into subgroups, focusing independently on distinct business problems (e.g., customer analysis, demand forecasting, and pricing strategy). While this allowed each team to delve deeply into specific areas, it also created silos, resulting in redundancy during data cleaning and preprocessing stages. We realized later that aligning our efforts earlier—particularly for tasks like data cleaning—could have saved time and ensured consistency across our entire pipeline. Despite this, the eventual merging of efforts demonstrated strong adaptability, with team members effectively collaborating to resolve discrepancies and standardize our processes.

### 2. Diverse Skill Sets and Differences in Tool Usage

The varied backgrounds and expertise within our team were both a strength and a challenge. On the positive side, the diversity of skills allowed us to leverage different analytical techniques, from advanced machine learning models to SQL-based data manipulation. However, this diversity also led to inconsistencies, particularly in our SQL queries and data handling practices. Early in the project, different subgroups adopted different SQL approaches, resulting in varied data outputs. Although we eventually standardized our methods, this experience highlighted the need for setting clear guidelines and aligning on data management practices from the start.

### 3. Strength in Flexibility but Initial Lack of Modularity

The flexibility and willingness of the team to pivot and refine our approach were clear strengths. When simpler models, such as linear regression, did not perform well, we quickly adapted by exploring more complex algorithms like gradient boosting and decision trees. This iterative process showcased our team's ability to respond to the data's demands. However, the initial lack of modularization in our scripts presented challenges. Early on, we focused on building analysis in a sequential manner, which made it difficult to scale and integrate different models seamlessly. In hindsight, starting with a more modularized codebase would have allowed for greater efficiency, easier debugging, and better reusability of components.

### 4. Effective Work Allocation and Exploration Beyond Comfort Zones

Work allocation was initially based on interests and availability, which allowed team members to engage with parts of the project they were eager to learn about. This approach fostered a positive learning environment and encouraged the exploration of unfamiliar areas in data science, such as sentiment analysis and optimization algorithms. However, we also recognized that a task allocation based on individual strengths might have led to faster progress and higher-quality outputs in certain areas. Balancing interest-driven learning with skill-based task assignment is something we could improve on in future projects.

### 5. Strong Communication but Missed Opportunities for Early Brainstorming

Throughout the project, our communication channels were effective, with regular updates and check-ins to discuss progress. This consistent communication was vital in identifying issues early, such as data inconsistencies or model underperformance. However, we noticed a missed opportunity for more comprehensive brainstorming sessions at the outset. While we had initial meetings to outline the project plan, deeper discussions on model selection, feature engineering strategies, and integration points could have streamlined our process further and prevented some of the mid-project pivots.

### 6. Adaptability Under Resource Constraints

The project timeline and limited computational resources presented notable constraints, particularly when running complex models like gradient boosting and extensive route optimization simulations. Despite these limitations, our team showed resilience and adaptability by finding workarounds, such as leveraging proxy data and focusing on the most impactful analyses. The ability to prioritize tasks effectively and make strategic decisions under time pressure was a key strength. However, these constraints also highlighted the importance of setting realistic expectations and planning for potential resource limitations in future projects.

### 7. Balancing Theoretical Insights with Practical Implementation

Our project produced robust data-driven recommendations, including inventory optimization strategies, dynamic pricing models, and delivery route enhancements. While these insights were well-grounded in our analysis, we recognized the challenges in translating theoretical solutions into practical, real-world applications. For instance, implementing dynamic reorder points and route optimization algorithms would require significant changes to existing business operations, supplier coordination, and logistical planning. This realization underscored the importance of considering implementation feasibility and potential business constraints when developing recommendations.

### Final Thoughts

Overall, the project was a valuable learning experience, providing deep insights into the complexities of e-commerce analytics and the importance of a structured, collaborative approach. By embracing a mindset of continuous learning and improvement, we were able to navigate challenges effectively, deliver meaningful insights, and gain a deeper appreciation for the intricacies of data-driven decision-making. This reflection will serve as a guide for future projects, helping us to refine our processes, enhance collaboration, and achieve even better outcomes.