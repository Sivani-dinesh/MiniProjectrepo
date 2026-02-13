# MiniProjectrepo
This project analyzes movie data using Microsoft Excel and Power BI to identify trends in audience preferences, financial performance. The aim is to understand factors influencing movie success and support better business decisions in the film industry.
Tools Used
•	Microsoft Excel
•	Power BI
Dataset
•	Source: movie_metadata.csv (sample dataset)
•	Size: Nearly 5,000 rows and 28 columns
•	Key Columns Used:
o	Color
o	Director_name
o	Movie_title
o	Genres
o	Duration
o	Gross
o	Budget
o	Country
o	Title_year
o	IMDB_score
o	Content_rating



Steps Followed
The dataset was cleaned using Microsoft Excel and Power Query by removing blanks, handling missing values, correcting data types, formatting columns, and renaming and reordering fields for better structure. Excel formulas were applied to improve data quality and consistency. Additionally, new calculated and conditional columns were created to derive meaningful insights and enhance the overall analysis.
New Derived Columns
•	Movie Age (from Title Year)
•	Profit_Loss = Gross – Budget
•	Profit Category (Profitable / Loss)
•	Movie Length Category (Short / Medium / Long)
•	IMDb Rating Category (Excellent / Good / Average-Poor)
•	Age Group (Recent / Mid-Age / Old)
These transformations improved analysis accuracy and helped generate meaningful business insights in Power BI.
The cleaned dataset was imported into Power BI, where a new genres table was derived from the existing movie_metadata1 table. A relationship was created between the two tables to establish a proper data model and eliminate duplication of movie titles caused by multiple genre entries in the main table.
An interactive dashboard was then developed using various visualizations such as charts, slicers, KPI cards, gauges, maps, and summary cards to effectively present financial performance, audience ratings, and genre-based insights.
Created a drill- through option to a hidden page “Director’s Details”, to know the details of the Top 10 Directors.
Global Movie Analytics Dashboard – Key Insights
📌 Overall Dashboard Insights
💰 Financial Performance
•	49.74% of films are loss-making.
•	45.81% are profitable.
•	Higher budgets often generate higher gross revenue.
•	Significant profit outliers exist in low-budget films.
________________________________________
👑 Top Director Performance
•	Steven Spielberg dominates with $2.5bn net gain and significantly outpaces George Lucas and James Cameron.
________________________________________
🎭 Genre Popularity
•	Fantasy is the most prolific genre.
•	Biography and Animation are also highly produced.
•	Some genres remain niche with limited production.
________________________________________
⭐ Ratings & Trends
•	Most films fall under the “Good” category (3.17K titles).
•	IMDb scores peaked between the 1920s–1960s (often above 8.0).
•	Ratings have gradually declined toward the 6.0 range in recent decades.
________________________________________
🌍 Global Impact
•	Over 406 million global votes recorded in the database.
•	Overall average IMDb score: 6.37.
•	Indicates large audience engagement but moderate overall ratings.







Screenshots – 
Cleaned data
 
Dashboard
 
 
 

Files Included 
“movie_metadata1.csv” - Cleaned data and basic analysis
“Project_tableg_visualization” - Power BI dashboard
“Mini_Project_Documentation.md” - Project description
How to Use
 Open “movie_metadata1.csv” to view the cleaned data. 
 Open “Project_tableg_visualization” in Power BI Desktop to explore the v

