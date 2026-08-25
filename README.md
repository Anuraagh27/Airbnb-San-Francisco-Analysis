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
    1. 7,332 total listings
    2. 5,932 listings with price
    3. 1,400 listings missing price
    4. availability_365 : 0 missing
    5. neighbourhood_cleansed : 0 missing
    6. room type : 0 missing
    7. host_id : 0 missing
    8. number_of_reviews : 0 missing
    9. calculated_host_listings_count : 0 missing
    
CORE ANALYSIS :
1. PRICE Distribution By Neighborhood and Room type
   With this analysis we understand the way price fluctuates across he neighborhood with respect to the room type . Precisely , this analysis presents top 20 neighborhoods with highest median per night prices .

2. Listings availability and booking insights
   To understand which neighborhoods have less availability , and simultaneously do those areas show stronger guest activity . Basically, where in San Francisco does the data suggest that guest demand is relatively strong compared with the amount of availability?

3. HOST PORTFOLIO
   This analysis helps us understand the composition of listings by portfolio types .

4. Review Quality and Guest experience
   Which neighborhood has listings that have reputation of providing the best guest experience and the variation in review activity .

5. GHOST HOTEL DETECTION 
   To understand if certain hosts are running a proper ghost hotel operation disguised as normal listings in SF .

6. SUPERHOST PERFORMANCE VS AVAILABILITY ADVANTAGES
   Do Super hosts listings differ from the Non host listings in prices , availability , reviews .

7. MINIMUM NIGHTS CLUSTERING
   We're trying to understand whether certain Airbnb hosts have multiple listings and use the minimum 30 nights stay ; i.e. is there a professional rental network being operated .

KEY FINDINGS :
1. Premium neighborhoods have expensive nightly rates, while the wide price ranges within some areas demonstrates that property type and listing characteristics also contribute significantly to pricing.
2. A significant chunk of San Francisco's Airbnb listings composition is made up of hosts managing multiple properties .
3. Localities such as Castro/Upper Market, West of Twin Peaks and Potrero Hill maintain strong review quality, while South of Market and Bayview show weaker guest satisfaction.
4. There are several listers similar to 'Blueground' who could possibly be corporate/investor hosts who lease and run short term rentals .
5. A repeated 30-night minimum across a large number of listings suggests a distinct long-stay or commercial rental strategy rather than occasional short-term home sharing. This pattern is particularly notable among hosts managing large portfolios.

RECOMMENDATIONS :
1. Use neighborhood-level pricing, review quality, availability, and host portfolio patterns to improve pricing and market positioning.
2. Hosts and operators should also monitor long-stay requirements and Superhost performance to identify opportunities and operational patterns.

CONCLUSION :
The analysis highlights significant differences in pricing, availability, guest experience, and host structure across San Francisco's Airbnb market . Overall, the project demonstrates how listing-level data can be transformed into actionable business insights using Python.
