# Repository Structure

Our repository is organized into these main parts:

### 1. `requirements`
Contains all dependencies:
* **Common dependencies**: Shared across modules.
* **Module-specific dependencies**: Required by specific modules.

> #### **Benefits of a `requirements` Folder for Dependency Management**  
> * **Centralized Management**: Documents all dependencies in one place, simplifying tracking and updates.
> * **Version Consistency**: Avoids version conflicts by specifying exact dependency versions.
> * **Streamlined Updates**: Makes it easy to track and document library updates.
> * **Easier Dockerization**: Provides a clear list for consistent environment setup in Docker.

* We intended to have only one common `requirements` file. However due to clashes in dependencies, we created module specific dependencies as a quick solution.


### 2. `Subgroup_A` &  3. `Subgroup_B`
The work was split between two subgroups tackling different business problems. We used separate branches which were merged closer to the deadline. The analysis and solutions are organized into subfolders by questions for clarity.

### 4. `.env`
- Stores our static variables that are called in the functions within our scripts (e.g., vehicle capacity for route optimization module, date of interest for delivery prioritization module).
- These inputs can be changed.
- It also stores local directories of input and output folders, which you must change accordingly before building and running the containers.

### 5. `Dockerfile`
The `Dockerfile` defines multiple stages for building Docker images, one for each module of the application. Each stage is set up to build an environment tailored to the specific needs of a module while sharing common dependencies when possible. 

- **Base Stage**: 
  - This stage, based on a Python image (`python:3.11-slim`), sets up a common environment with shared dependencies installed from `common_requirements.txt`. 
  - The `WORKDIR` is set to `/app`, and Jupyter is included here to support notebook executions across all modules.
  
- **Target Stages for Modules**: 
  - The Dockerfile contains stages that build environments tailored for the modules that we have created for each section of our project.

> Example: 
>  - **Order Fulfillment Process Module**:
>    - This stage builds an environment tailored for the `order_fulfillment_process_module`.
>    - Specific dependencies are installed from `order_fulfillment_process_requirements.txt`.
>    - Scripts, notebooks, and resources related to order fulfillment, including delivery locations, priority score, and route optimization, are copied into the container.
>    - Permissions are set for all executable scripts and notebooks used within this module.
>    - The default command (`CMD`) for this module runs `run_delivery_plan.sh`, which could also execute Jupyter notebooks for additional processing.

### 6. `docker-compose.yml`
The `docker-compose.yml` file orchestrates the deployment and interaction of multiple containers, each representing a distinct module of the application. It defines services for the `order_fulfillment_process` and `inventory_management` modules, configuring each with its build context, environment variables, volumes, and commands.

> Example: 
>  - **order_fulfillment_process service**:
>    - This service builds from the `Dockerfile`, targeting the `order_fulfillment_process_module` stage.
>    - Environment variables are loaded from an `.env` file to allow for dynamic configuration.
>    - Volumes are mounted to persist notebook outputs and allow access to input/output directories as specified by `INPUT_DIR` and `OUTPUT_DIR` environment variables.
>    - The container command runs `run_delivery_plan.sh`, which can be followed by a Jupyter command to execute specific notebooks.

Using `docker-compose.yml` in tandem with this multi-stage `Dockerfile` allows us to manage and run each module independently or together, simplifying development, testing, and deployment. This setup provides a modular approach, where updates to one module can be made without affecting others, and shared resources are managed centrally.

### 7. Content Files
* **Notebooks**: Used for analysis with visualizations and insights. Key insights can be found [here](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platformsy/wiki/06-Analytical-Findings).
* **Python Scripts**: Modularized code for reusability and Dockerization.
* **Shell Scripts**: Each module and submodule includes a shell script:
  * **Automation**: Automates setup, dependency installation, and execution.
  * **Docker Integration**: Runs necessary commands inside Docker containers for consistency.

> #### Benefits of Bash Over Python in Dockerization:
> * **Lightweight**: Faster execution without needing extra libraries.
> * **Direct Access to System Tools**: Easily installs dependencies (e.g., `apt-get`, `pip`).
> * **Docker Commands**: Integrates smoothly with Docker commands.
> * **Portability**: Works across Unix-based systems (Linux, macOS).
> * **Simplicity**: Easy to use for automating setup and managing system commands.

### 8. `data_dictionary.md`
* This document contains detailed information about database structure, final table structure and its contents.


### 9. Important Folders outside of Repository

1. **Input folder**  
   - Contains datasets in .db format and additional CSV files used in certain modules. This input folder can be downloaded onto your local machine from our Google Drive.

2. **Output folder**  
   - After successfully running all scripts within the repo, outputs are stored in the output folder on your local machine.
   - [Click here to see output folder structure](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/05-Technical-Implementation-and-Deployment#end-points---output-folder)

----

# Starting Points - Input Folder

```
$INPUT_DIR/
├── DataCoSupplyChainDataset.csv
├── brazil_dataset.db
├── brazil_dataset_raw.db
├── reviews_stemmer.json
├── supply_chain.db
├── syntheticmarketingraw.csv
└── worldcities.csv
```

* Above is the structure of the Input Folder. If you have not already downloaded it, please download it [here](https://drive.google.com/drive/folders/1sz4cY5a2JpFrcXni-9ORfn1vDuE4_p9K) 



# End Points - Output Folder 
This section provides a detailed explanation of the structure and contents of the output folder.

```
$OUTPUT_DIR/
├── dashboard_data
│   ├──subgroup_a_dashboard.xlsx
│   ├──subgroup_b_dashboard.xlsx
├── inventory_management_module
│   ├── 2016
│   │   ├── 2016_demand_forecast.png
│   │   ├── demand_forecast.csv
│   │   ├── log
│   │   │   ├── demand_forecasting.log
│   │   │   └── inventory_optimization.log
│   │   ├── product_EOQ_ROP.csv
│   │   └── products_for_immediate_restocking.csv
│   ├── models
│   │   └── 2016_demand_forecasting_model.pkl
│   └── reports
│       ├── demand_forecasting_model_report.html
│       └── inventory_optimization_report.html
├── order_fulfillment_process_module
│   ├── delivery_route
│   │   └── 2016-05-04
│   │       ├── 2016-05-04_priority_scores.csv
│   │       ├── Optimized_Route.txt
│   │       └── route_map.html
│   ├── log
│   │   └── 2016-05-04
│   │       ├── delivery_locations
│   │       │   └── update_lat_long.log
│   │       └── delivery_optimization
│   │           ├── extract_priority_score.log
│   │           ├── generate_priority_score.log
│   │           └── optimize_route.log
│   ├── references
│   │   ├── avg_shipping_time.csv
│   │   └── late_delivery_summary.csv
│   └── reports
│       ├── bottleneck_analysis_report.html
│       └── delivery_optimization_report.html
├── pricing_strategy_module
│   ├── pricing_results
│   │   ├── max_predicted_revenue.txt
│   │   └── pricing_for_product_categories.csv
│   └── references
│       ├── dataco.csv
│       ├── dataco_olist_prepped.csv
│       ├── dataco_olist_single_product.csv
│       ├── dataco_prepped.csv
│       └── dataco_single_product.csv
└── reports
    ├── PED_analysis_report.html
    ├── customer_behaviour_analysis_report.html
    ├── customer_churn_analysis_report.html
    ├── customer_review_exploratory_data_analysis_report.html
    ├── marketing_analysis_report.html
    ├── pricing_for_product_categories_report.html
    ├── pricing_for_single_product_report.html
    └── sentiment_analysis_model_report.html
```

## 1. **`dashboard_data/`**
This folder contains CSV files that are automatically updated when the relevant modules are run. These files are used as inputs to the [dashboard](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/11-Additional-Content-Reports#real-time-dashboard) for displaying key metrics and insights.

---

## 2. **`inventory_management_module/`**
This folder contains all outputs related to [**inventory optimization** and **demand forecasting**](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/03-Modelling#demand-forecasting-model).

### `YYYY/`
This subfolder is named after the year for which the forecast was made and contains the following files:
- **`YYYY_demand_forecast.png`**: Line graph of the forecasted demand for the year.
- **`demand_forecast.csv`**: CSV file containing the forecasted demand data.
- **`product_EOQ_ROP.csv`**: Inventory planning metrics (e.g., Economic Order Quantity (EOQ) and Reorder Point (ROP)) for each product.
- **`products_for_immediate_restocking.csv`**: CSV file listing products that need immediate restocking based on the forecast.

### `models/`
Stores trained models that are used for future predictions or references, eliminating the need to retrain the models:
- **`YYYY_demand_forecasting_model.pkl`**: Pre-trained model for demand forecasting.

### `reports/`
Contains HTML reports related to inventory management:
- **`demand_forecasting_model_report.html`**: Report on the demand forecasting model performance.
- **`inventory_optimization_report.html`**: Report on the results of the inventory optimization process.

---


## 3. **`order_fulfillment_process_module/`**
This folder contains all outputs related to **[delivery route optimization](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/07-Recommendations#delivery-priority-system-and-route-optimization)**.

### `delivery_route/`
This subfolder contains delivery route plans, with a folder created for each delivery date:

#### `YYYY-MM-DD/`
When a the script is run for a new date , a new subfolder corresponding to the new date will appear in the output directory 
- **`YYYY-MM-DD_priority_scores.csv`**: Priority scores assigned to the deliveries for the day.
- **`Optimized_route.txt`**: Text file showing the optimized routes for vehicles, including distances and vehicle assignments.
- **`route_map.html`**: HTML file displaying the map of the optimized routes.

### `reports/`
Contains HTML reports related to order fulfillment:
- **`bottleneck_analysis_report.html`**: Report on bottlenecks in the delivery process.
- **`delivery_optimization_report.html`**: Report on the optimized delivery routes and their effectiveness.

---

## 4. **`pricing_strategy_module/`**
This folder contains the outputs from the **[pricing strategy analysis](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/03-Modelling#dynamic-pricing-model)**.

### `pricing_results/`
Contains files related to pricing strategy results:
- **`max_predicted_revenue.txt`**: Text file with the predicted maximum revenue based on the pricing strategy.
- **`pricing_for_product_categories.csv`**: CSV file with recommended prices for different product categories.

---

## 5. **`reports/`**
This folder contains all **HTML reports** generated from various analysis and insights. The reports provide detailed findings for different business areas.

- **`PED_analysis_report.html`**: Price Elasticity of Demand (PED) [analysis](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/06-Analytical-Findings#price-elasticity-analysis).
- **`customer_behaviour_analysis_report.html`**: Report on customer behavior [analysis](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/06-Analytical-Findings#customer-behaviour-analysis).
- **`customer_churn_analysis_report.html`**: Analysis of [customer churn](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/06-Analytical-Findings#customer-churn-analysis).
- **`customer_review_exploratory_data_analysis_report.html`**: Exploratory data analysis of [customer reviews](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/02-Data-Preparation#reviews-table).
- **`marketing_analysis_report.html`**: [Analysis](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/06-Analytical-Findings#marketing-analysis) of marketing data and strategies.
- **`pricing_for_product_categories_report.html`**: Detailed report on pricing for [product categories](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/03-Modelling#product-category-decision-tree-model-1).
- **`pricing_for_single_product_report.html`**: Report on pricing for a [single product](https://github.com/poopyryan/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/03-Modelling#single-product-decision-tree-model-1).
- **`sentiment_analysis_model_report.html`**: Report on [sentiment analysis](https://github.com/poopyryran/Analysis-and-Optimization-of-Electronic-Commerce-Platforms/wiki/03-Modelling#sentiment-analysis-predictor-model) model performance.

---

* **`log` folders**: Contains log for each pipeline run
* **`references` folder**: Contains CSV files used in intermediate steps within the pipeline

---

# Monitoring and Maintenance Considerations

- **Log Files**: Log files are used to track midpoint outputs, aiding in debugging and providing visibility into the pipeline's progress.
- **Docker Logs**: The Dockerfile generates logs during execution, helping to identify the source of errors and streamline troubleshooting.
- **Long-Term Storage**: Output data is systematically organized and archived by date or year, ensuring efficient storage and easy access for future retrieval.
- **Dashboard Integration**: The system is connected to an automated dashboard, enabling real-time updates and providing continuous visibility into key metrics and insights.
