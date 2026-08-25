# Airbnb-San-Francisco-Analysis

Project Overview :
The presented projects aim is to analyze the San Francisco city's Airbnb marketplace at various levels such commercial and individual listings alongside various portfolio sizes . This project uses 'listings.csv.gz' dataset from Inside Airbnb for the analysis . The purpose was to understand the pricing and availability patterns , concentration of hosts and guest review activity . 

Project objectives :
1. Analyze the listings prices across different room type and neighborhoods of San Francisco
2. Identify high performing neighborhoods in terms of availability , ratings , reviews and listing prices .
3. Examine the relationship between reviews , ratings , prices , availability , prices and room types .
4. Identify unusual stay and listing patterns in order to detect ghost hotel detection with respect to the local SF rental laws and regulations .
5. Identify business opportunities and patterns from the listings data .
6. Translate the findings and translate it into useful recommendations .

DATASET:
  Source : Inside Airbnb San Francisco ; listings.csv.gz

  Description : 
  The dataset contains detailed level listing information of San Francisco Airbnb properties . Each row represents a Individual Airbnb listing and contains information such as host name , host id , host URL , price , reviews , ratings , super host , neighborhood , availability etc. . The dataset was used to analyze pricing patterns, host behavior , listing availability , and other business-related patterns within the San Francisco Airbnb market.

  Data scope :
  1. Listings: 7,332
  2. Location: San Francisco
  3. Unit of analysis: Individual Airbnb listing
  4. Dataset used: listings.csv
  5. Analysis: Listing-level only
  6. Excluded: Calendar, reviews, and separate neighborhood datasets

TOOLS :
1. Pandas 
2. Matplotlib 
3. Jupyter Notebook

PROJECT WORKFLOW :
1. Data Exploration
2. Data understanding
3. Data cleaning
4. Feature engineering
5. Business Analysis
6. Data Visualizations and mapping
7. Key insights
8. Business recommendations
9. Conclusions

EDA :
 1. Data Structure :
    This dataset was explored to understand and evaluate the data structure , types , characteristics , and overall data quality for conducting business analysis .

 2. Missing Values :
    Missing-value analysis was performed on the key variables used throughout the project analysis . The main missing values were found in :
    " prices " , "review_score_ratings" , "reviews_per_month" , "host_is_superhosts" , "minimum_nights" .

    The variables needed for certain analyses were conducted appropriately by using non-null / valid values for calculations rather than replacing missing values with assumptions .

    The data was also checked for missing values , duplicate values , Data types , usual or invalid values price related inconsistencies and outliers .These checks helped ensure that the subsequent business analysis was
    based on appropriate and reliable records.

 3. EDA Result:
    7,332 total listings
    5,932 listings with price
    1,400 listings missing price
    availability_365 : 0 missing
    neighbourhood_cleansed : 0 missing
    room type : 0 missing
    host_id : 0 missing
    number_of_reviews : 0 missing
    calculated_host_listings_count : 0 missing
    
