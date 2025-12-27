# Zomato Pulse - Zomato Bangalore Restaurant
This repository contains a complete end to end data analysis project built using the Zomato dataset. All the work is implemented using Python notebooks. The main goal of this project is to understand restaurants, understand user behaviour, and extract useful insights from data that can support real business decisions.

The project is handled like a real world data problem. First, the raw dataset is cleaned to handle missing values, incorrect formats, and noisy text. Next, visual analysis is performed to study locations, cuisines, ratings, cost patterns, and customer engagement. After that, machine learning models are applied to predict restaurant popularity. Finally, a recommendation system and a sentiment analysis pipeline are built to suggest similar restaurants and understand customer opinions from reviews.

The necessary files used in this project are available through Google Drive links below for easy access.

Dataset
- [Original Dataset](https://drive.google.com/file/d/1l0DTKKNeCDrmqXRt2RxEEU-Dp2KGGJtl/view?usp=sharing)

Models
- [Random Forest](https://drive.google.com/file/d/1-4iBmDGb-Mm0g34OX2I8g4c_1rRo0GMi/view?usp=sharing)
- [Vectorizer](https://drive.google.com/file/d/1m3YbJy8ICMgu9FkM4glj853x0Y6exNsu/view?usp=sharing)
- [XGBoost](https://drive.google.com/file/d/1UF2i5ByCv0_Hbhv240TGZDuYLDI8Sk2W/view?usp=sharing)

Notebooks
- [main.ipynb](https://colab.research.google.com/drive/1tTG057vw3oP6xREdtVWNAJKm971OOAaY?usp=sharing)
- [recommendation_system.ipynb](https://colab.research.google.com/drive/1-D1qF0hdUjG1DHpYryW-zgqryI8uBVtM?usp=sharing)
- [sentiment_analysis.ipynb](https://colab.research.google.com/drive/1SDAV3e8G_QdCNiYwn9zWvY4xaiKwJeIx?usp=sharing)

These resources together represent the full workflow of the project, from raw data to insights, predictions, and intelligent recommendations.

## Project Objective

The main objective is to analyze restaurant data and user reviews to answer practical questions.

- Which locations have more restaurants  
- Which cuisines are popular  
- What affects ratings and popularity  
- How cost relates to rating  
- How users feel about restaurants  
- How to recommend similar restaurants  

Think of it like this.  
You walk into a city with no food knowledge. This project becomes your food guide.

## Dataset Overview

The dataset contains restaurant level information and user reviews.

Main columns include

- Restaurant name  
- Location  
- Cuisines  
- Cost for two  
- Rating  
- Votes  
- Online order availability  
- Table booking availability  
- User reviews  

The raw dataset is not clean and cannot be used directly for analysis. It contains many missing values, noisy text fields, and mixed data formats across different columns. Because of these issues, data cleaning becomes the first and most important step in the project. This process ensures the data is consistent, reliable, and ready for meaningful analysis and modeling.

## Main (IPYNB)
Handling Missing Values and Exploratory Data Analysis

### Data Cleaning

We start by checking missing values in all columns.

Key steps

- Clean rating column by removing NEW and dash values  
- Extract numeric ratings and convert to float  
- Fill missing ratings using median  
- Remove commas from cost values and convert to numeric  
- Fill missing cost using median  
- Fill missing cuisines and dish liked as Unknown  
- Fill missing restaurant type and location using most frequent value  

After completing the data cleaning process, the dataset becomes fully structured and reliable. All missing values are handled, formats are standardized, and inconsistencies are removed. At this stage, the data is clean, stable, and ready to be used for analysis, visualization, and machine learning tasks.

### Location Based Analysis

We analyze restaurants by location in multiple ways.

Top locations by restaurant count

- Count restaurants per location  
- Select top fifteen locations  
- Visualize using bar charts  

Top locations by restaurant diversity

- Count unique restaurant names per location  
- Shows how varied food options are  

Popular locations by votes

- Sum votes per location  
- Highlights user engagement  

This helps answer one question. Where do people really eat and engage.

### Cuisine and Dish Analysis

Cuisine popularity

- Count cuisines across all restaurants  
- Identify top fifteen cuisines  

Most liked dishes

- Split multiple dishes  
- Remove unknown values  
- Count dish frequency  

Restaurant types

- Split multiple restaurant types  
- Count most common types  

This analysis clearly shows what people actually like to eat based on real user data. The insights are driven by observed choices and preferences, not assumptions or guesses, making the results practical and reliable.

### Cuisine by Location Analysis

We go one level deeper.

- Split cuisines properly  
- Group by location and cuisine  
- Focus on top locations  
- Build treemap visualization  

This analysis helps in understanding regional food preferences across different locations. It highlights the popularity of cuisines such as North Indian, Chinese, and cafe style food. Overall, it makes local food trends clear and easy to observe using real data.

### Cost and Rating Relationship

We create cost ranges from zero to six thousand rupees.

Steps

- Create cost bins  
- Calculate average rating per cost range  
- Visualize rating vs cost  

The insight is straightforward and easy to understand. Higher cost does not always mean better quality or better ratings. Many affordable restaurants also receive high ratings, showing that good food and service are not limited to expensive places.

### Rating Distribution

We study how ratings are spread.

- Create histogram  
- Use multiple bins  
- Observe concentration  

This shows whether most restaurants are average or excellent.


### Online Order and Table Booking Analysis

We analyze two business features.

- Online ordering  
- Table booking  

We visualize

- Pie charts for availability  
- Box plots for rating comparison  

This helps understand if digital features impact ratings.

### Binary Conversion for Modeling

We convert categorical Yes No columns to numeric.

- Online order to one or zero  
- Book table to one or zero  

This is required for machine learning models.

### Popularity and Efficiency Metrics

Popularity score analysis

- Clean restaurant names  
- Calculate average popularity score  
- Identify top restaurants  

Cost efficiency analysis

- Calculate cost per vote  
- Lower value means better efficiency  
- Identify budget friendly popular places  

Engaged locations

- Calculate votes per rating  
- High value means active users  

This gives business friendly insights. Very practical.

### Restaurant Type Cost Analysis

We analyze average cost by restaurant type.

- Split restaurant types  
- Calculate average cost  
- Identify premium categories  

Useful for both customers and owners.

### Location Clustering Using KMeans

Objective is to group locations by similar behavior.

Steps

- Aggregate data by location  
- Use cost votes rating popularity  
- Scale features  
- Apply KMeans with four clusters  
- Visualize in three dimensional plot  

This helps identify similar areas in the city. Very useful for expansion planning.

### Machine Learning Model  
Popularity Score Prediction

Features used

- Location  
- Cuisines  
- Restaurant type  
- Cost  
- Votes  
- Online order  
- Book table  

Steps

- One hot encoding  
- Train test split  
- Train multiple models  

Models used

- Linear Regression  
- Decision Tree Regressor  
- Random Forest Regressor  

Evaluation metrics

- Mean absolute error  
- Root mean squared error  
- R squared  

Random Forest performs best due to ensemble learning.

## Recommendation System (IPYNB)

This notebook focuses on recommending similar restaurants.

### Mean Rating Calculation

- Calculate average rating per restaurant  
- Assign it to all rows of that restaurant  

### Rating Scaling

- Apply Min Max scaling  
- Scale ratings between one and five  
- Helps fair comparison  

### Review Text Cleaning

Steps applied

- Remove punctuation  
- Remove stopwords  
- Remove URLs  

This improves text quality for analysis.

### Keyword Extraction

We extract top words from reviews.

- Use CountVectorizer  
- Support unigrams and bigrams  
- Ignore common English words  

Helps understand what users talk about most.

### Similarity Based Recommendation

Core logic

- Convert reviews using TF IDF  
- Reduce dimensions using SVD  
- Calculate cosine similarity  

Recommendation function

- Input a restaurant name  
- Find similar review profiles  
- Filter duplicates  
- Return top ten restaurants  

This works like  
People who liked this also liked that.

### Budget Recommendation Function

Purpose is very practical.

- Filter by location  
- Filter by restaurant type  
- Cost below six hundred fifty  
- Rating above three point eight  

If nothing found  
Clear message is shown.

This helps real users make quick decisions.

## Sentiment Analysis (IPYNB)

This notebook focuses on understanding user feelings.

### Text Cleaning

- Remove numbers  
- Remove extra spaces  
- Standardize reviews  

### Remove Unwanted Words

Words like rated ordered are removed.  
They add noise not meaning.

### Sentiment Scoring

We use VADER sentiment analyzer.

- Each review gets a compound score  
- Score ranges from minus one to plus one  

This captures emotional tone of reviews.

### Sentiment Categorization

Rules used

- Positive if score above zero point zero five  
- Negative if below minus zero point zero five  
- Neutral otherwise  

A new sentiment category column is created.

### TF IDF for Sentiment Model

Steps

- Convert reviews to TF IDF features  
- Use unigrams bigrams trigrams  
- Limit features to eight thousand  

Then split data into training and testing.

### Handling Class Imbalance

Sentiment data is usually imbalanced.

We apply SMOTE.

- Balance positive negative neutral classes  
- Avoid biased model  

This improves classifier learning.

## Final Outcome

This project delivers

- Clean and reliable dataset  
- Deep exploratory insights  
- Visual understanding of food trends  
- Popularity prediction using machine learning  
- Content based restaurant recommendation  
- Sentiment understanding of reviews  

This project is built step by step, following the approach of a real data analyst working on a real data problem. Each stage is handled carefully, starting from basic cleaning to advanced analysis and modeling. The work is based on simple logic, strong fundamentals, and leads to practical outputs that can be applied in real world scenarios.

