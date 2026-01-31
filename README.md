# 📊 Project Observations – Step-by-Step Explanation

## 1️⃣ Data Collection (Web Scraping / Dataset Acquisition)
Used car data was collected covering multiple cities and brands, including attributes such as:

Brand

Model & Variant

Manufacturing Year

Fuel Type

Drive Mode

Kilometers Driven (KM)

Price

🔍 **Observation**

Real-world used car data is highly unstructured.

Many records contain missing or inconsistent values.

Price and KM show large variability, reflecting real market conditions.

This confirmed that raw data cannot be analyzed directly without cleaning.

## 2️⃣ Data Understanding (Initial Exploration)

The dataset was examined for:

Shape and size

Data types

Missing values

Outliers

Unique categories across fuel type, year, and transmission

🔍 **Observation**

Price and KM distributions were highly skewed.

Categorical variables had imbalanced distributions.

Outliers were present in both KM and Price.

This step highlighted the need for EDA and transformations.

## 3️⃣ Data Cleaning & Preprocessing

### ✔ Handling Missing & Invalid Values
Removed or handled missing entries.

Standardized numeric columns for KM and Price.

🔍 **Observation**

Cleaning improved clarity without removing meaningful trends.

### ✔ Outlier Handling & Transformation
Boxplots revealed extreme values.

Log transformation was applied to Price to reduce skewness.

🔍 **Observation**

Log-transformed Price followed a near-normal distribution, enabling statistical analysis.

### ✔ Feature Standardization
Fuel Type and Drive Mode categories were standardized.

Year and KM were converted to numeric formats.

🔍 **Observation**

Clean features revealed consistent patterns across plots.

## 4️⃣ Univariate Exploratory Data Analysis (EDA)

### ✔ Kilometers Driven (KM)
KM shows a right-skewed distribution.

Most cars fall within moderate usage ranges.

### ✔ Price
Price is heavily right-skewed with premium outliers.

Majority of listings fall in affordable price ranges.

### ✔ Fuel Type & Drive Mode
Petrol and Manual cars dominate volume.

Automatic and alternative fuel vehicles are fewer but premium.

🔍 **Observation**
Univariate EDA shows what is common, but not why prices differ.

## 5️⃣ Bivariate Exploratory Data Analysis

### ✔ KM vs Price
Weak negative relationship observed.

Mileage alone does not strongly determine price.

### ✔ Price vs Year
Strong positive trend for newer years.

Year captures depreciation better than KM.

### ✔ Price vs Fuel Type
Hybrid and Electric vehicles command higher prices.

Diesel vehicles perform better in mid-to-high price ranges.

🔍 **Observation**
Bivariate analysis reveals which factors truly influence price.

## 6️⃣ Multivariate Exploratory Data Analysis

### ✔ Drive Mode × Brand × Price
Automatic cars are priced higher across all brands.

Brand amplifies price differences when combined with technology.

### ✔ Correlation Analysis
Price vs Year → Moderate positive correlation

Price vs KM → Very weak negative correlation

🔍 **Observation**
Price is influenced by multiple interacting factors, not a single attribute.

## 7️⃣ Hypothesis Testing (Advanced Statistical Validation)

Statistical tests were conducted to validate visual patterns:

### ✔ KM vs Price (Pearson Correlation)
No statistically significant relationship.

### ✔ Fuel Type vs Price (ANOVA)
Significant differences in mean price across fuel types.

### ✔ Drive Mode vs Price (t-test)
Automatic cars are significantly more expensive than Manual cars.

🔍 **Observation**
Statistical results confirm that visual trends are real, not random.

## 8️⃣ Key Overall Observations

Manufacturing year is the strongest predictor of used car price.

Kilometers driven have limited influence compared to year and technology.

Automatic, Hybrid, and Electric cars form a premium segment.

Pricing behavior is multi-dimensional, not KM-driven.

Statistical validation strengthens business confidence in insights.

## 🔚 Final Takeaway
For value-conscious used car buyers like Ramesh:

- Prefer newer manufacturing years over very low mileage.

- Do not judge price based on kilometers driven alone.

- Automatic transmission cars justify higher prices.

- Diesel, Hybrid, and Electric vehicles retain better resale value.

- Compare cars using year, fuel type, and drive mode together, not assumptions.
