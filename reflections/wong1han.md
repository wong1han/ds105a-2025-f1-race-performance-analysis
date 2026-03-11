Name: Yihan Wang

Github user name : wong1han

## Section I : Personal Contributions


### 1. [NB01 Section I]( https://github.com/lse-ds105/group-project-ds105a-2025-any-ideas/commit/b86e2f558cffc67180a9211495d2679d169c792e#diff-ca8d965d6f4e0b1b0d2479ae9f4b7611e37b1db9746ab1f88a5d04b097466a38):
 
I collect data for laps,stints, weather from open f1 Api in year 2025, and build a reusable, robust data fetch layer.

### 2. [NB02-data cleaning]( https://github.com/lse-ds105/group-project-ds105a-2025-any-ideas/blob/main/notebooks/02_data_cleaning.ipynb) 

**What I implemented:** Clean the data for laps, stints, weather 

**Technical decisions & Challenges and solutions:**
When trying to create dataframe for laps, stints and weather, I encounter a problem that shows there are strings in these dataset but not all proper dictionary objects, so I checked for data quality to see what these strings are, and it turned out that they are all ‘details/errors’ which seemed to be caused by api error responses, and should be removed. So I then remove these invalid records(non-dictionary entries) and convert them into dataframe as I initially planned to do. After that I cleaned the laps data to convert timestamp to standard format enabling me to merge laps and weather data by time in the next steps. Also, I remove the pit-out laps, because pit-out laps are the laps immediately after a car leaves the pit lane, which means they are artificially slow due to pit lane speed limits and cold tyres, making them unrepresentative of true car performance. With regard to the laps data, I drop all records with missing critical fields, including session_key, driver_number, date_start, lap_number and lap_duration, because without these, we are not sure where this data belong to and unable to complete analysis on these. 


### 3.[NB03-build database]( https://github.com/lse-ds105/group-project-ds105a-2025-any-ideas/blob/main/notebooks/03_build_database.ipynb)
Build Database with 6 tables (laps,stints,weather,session,driver,pip-stop)

**What I implemented:**
We identify which race is it by looking at the session_key, and we identify whom this data belong to by drivers (driver_number).They are both fixed and unique. According to this logic, I created 2 independent reference tables with these 2 entities. 3 dependent tables are link to these reference tables through foreign key relationship: 

Laps stores relevant lap data with a composite primary key (session_key, driver_number, lap_number). During each session, every driver completes multiple laps.
Stints stores tyre compound usage data with similar primary key (session_key, driver_number, stint_number) due to same reasons. During each session, every driver uses different stints with different tyre compounds 
Weather is stored with composite primary key(session_key, date) since we identify each weather reading by session and time. 

By designing in this way, data integrity is assured(e.g. can't add laps for non-existent drivers/sessions) preventing orphaned records where laps or stints reference non-existent drivers or sessions. This enables further analytical queries that we can join lap performance with tyre strategies and weather conditions across different sessions and drivers.

### 4. [NB04(1)tyre degradation analysis](https://github.com/lse-ds105/group-project-ds105a-2025-any-ideas/blob/main/notebooks/04(1)_tyre_degradation_analysis.ipynb)
**What I implemented:** Merged lap data with weather observations, cleaned outliers, integrated stint data with lap records, corrected for fuel burn effects, and implemented Theil-Sen regression to calculate tyre degradation rates.

**Technical decisions:**
First of all, I tried to merge lap data with weather, by matching each lap to the nearest weather observation within 2 minutes, joining on session_key and using the closest date/date_start timestamps. 2 minutes is chosen because the typical lap duration is around 90 seconds and weather data is collected roughly every minute therefore, in order to make sure there is weather data assigned to each lap, 2 minutes is the closest we could choose.
I decided to remove the slowest 1% of the laps because, in F1 races, there are various reasons to cause slow lap time (e.g. safety car laps/ Incidents/traffic issues) which do not reflect the actual performance.
Next, in order to calculate the degradation rate of tyres, I tried to merge lap with stints data (where compound and tyre age lie by performing an inner join between laps_with_weather and stints on ['session_key', 'driver_number'] and filter the result to retain only rows where lap_number falls within the stint's range: lap_start <= lap_number < lap_end. This associates each lap with its corresponding stint characteristics (compound, stint_number, etc.).
Then I calculated the tyre age, which is quite confusing at first. I used lap_end-lap_start+1 at first but then I realized this is actually calculating the age of each stint but not the tyre age at this exact lap.
I moved on to the most important part, calculation of tyre degradation rate. Initially, after the creation of this index, I checked for its distribution, which turns out that a lot of values fall in the negative range. I wonder if there are other factors that would significantly change the lap time, and I discovered this fuel burn effect, which simply states that cars get lighter and faster with less fuel. Therefore, I took that into my calculation and corrected fuel burn effects by adding back the time advantage from reduced weight (0.03 sec/kg), normalizing all laps to a 110kg baseline.
A minimum threshold of 8 laps per stint was required for degradation modelling. This follows established statistical practice: Jenkins and Quintana-Ascencio (2020) demonstrated through simulation studies that simple linear regression requires a minimum of N=8 observations to reliably identify data patterns and avoid both false positives and false negatives when estimating slope coefficients. Stints with insufficient variance (standard deviation < 0.01) in either tyre age or lap times were excluded, as these indicate measurement errors or incomplete data.

**Challenges and solutions:**
At first, when it came to modelling degradation rate in seconds per lap of tyre age, I was thinking if there is any linear regression that I can use, because apparently, directly plotting all lap time against tyre age and finding a best fit line is the simplest way of finding the degradation rate as the slope of this graph. This brought me to ordinary least squares (OLS) after a little research on linear regression models. But after actually implementing this model, I get a negative mean for degradation rate which indicates a big failure in my modelling or at least represents that I should find a better way to do so. I need a model that could remove the outliers reasonably, so I searched for robust linear regression model, which led me to Theil-Sen Regression.
It fits better compared to OLS due to its outlier robustness: F1 lap time data contains frequent outliers due to traffic (dirty air), yellow flags, brief off-track excursions, and driver errors. The Theil-Sen estimator calculates the median of slopes between all point pairs, making it highly resistant to outliers (breakdown point of ~29% vs. 0% for OLS). This means up to 29% of laps can be anomalous without significantly biasing the degradation estimate. Unlike OLS, Theil-Sen does not assume normally distributed errors, which is appropriate given that lap time deviations in F1 are asymmetric (more likely to be slower due to traffic than faster due to tow effects).


### 5.[NB04(2)tyre degradation visualisations]( https://github.com/lse-ds105/group-project-ds105a-2025-any-ideas/blob/main/notebooks/04(2)_tyre_degradation_visualisation.ipynb)
**What I implemented**
The initial plan for this project was to find the relationship between tyre degradation and track temperature; the assumption was that at higher track temperatures, tyres degrade faster. The first visualisation simply plots degradation rate against track temperature, which shows a weak positive relationship. I then investigated whether this relationship differs by compound.
To further explore degradation across compounds, I plotted a violin graph showing the distribution and variability of degradation by compound.
Considering other factors which may affect tyre degradation, such as how tyre usage is managed (which is determined by each team), I plotted a heatmap and a bar chart comparing how different teams manage different tyre compounds from two dimensions: degradation rate by compound, and consistency (coefficient of variation).
Another interesting aspect to examine is which circuit is the most demanding across all 21 countries (i.e., highest degradation rate). Therefore, I plotted a bar chart ranking the top 15 circuits.

**Challenges and solutions -->  Technical decisions**
To ensure that the weak positive relationship between degradation rate and track temperature is not random,  I calculated the Pearson correlation coefficient between track temperature and tyre degradation across 18,989 stints and obtained a p-value of essentially zero (p < 0.0001), which means there's less than 0.01% probability this positive correlation occurred by random chance. I then want to investigate whether this relationship differ by compound, I got a negative relationship for soft compound, which is unexpected, so I wonder if there is possibility that compound shows different characteristics pass a specific point, which is quite common in physics. Therefore, I analysed if they are suitable for using a piecewise regression based on a decision framework evaluating six criteria: AIC(Akainke information criterion) preference, BIC (Bayesian information criterion) preference, statistical significance (Chow test p-value), evidence strength (ΔAIC > 10), practical improvement (RSS improvement > 5%), and adjusted R² improvement. A model must satisfy all criteria to be recommended over the simpler linear model. The Chow test was selected as the primary hypothesis test for detecting structural breaks because it specifically tests whether regression coefficients differ significantly between two subsamples (before and after the breakpoint). The F-statistic and p-value provide rigorous statistical evidence for whether a temperature threshold truly exists. This conservative approach prevents overfitting whilst ensuring that any additional complexity is justified by substantial improvement in predictive power. With n=18989 data points (n=2269,8710,8010 for soft, medium, hard compound respectively), hexbin plots were used instead of traditional scatter plots to address severe overplotting issues where thousands of overlapping markers would create a solid mass obscuring the true data density and relationship patterns.

## Section II : Learning Integration 

In mini-project 2 feedback, I was shown how to improve my use of pandas code to a more advanced level—"use method chaining more extensively to create readable 'data recipes'." In this project, I tried my best to condense all my one-line codes into these kinds of "data recipes," which actually helps me understand what I've written more efficiently; I can easily see what has been included in each action. I was also suggested to "Test with Different Parameters" (i.e., test whether my conclusions still held true if I changed some factors). In this project, I make sure every conclusion I reach is tested from at least two dimensions. For example, when witnessing a weak positive relationship between tire degradation and track temperature, I tested whether this conclusion still held for each tire compound and found that it is not stable and actually varies across compounds.

In previous projects, I received comments about methodological flaws almost every time. I tried my best this time by checking and writing out the logic behind every critical step, comparing different methods, and checking every new variable I constructed with .describe(). For instance, when calculating the degradation rate, I applied fuel correction, but at first I phrased the effect as fuel penalty and added it the reverse way to lap time (i.e., I added extra penalty time to initial laps when the car is the heaviest), but then I checked the change in degradation rate before and after this implementation, realized the problem, and fixed it. Similar mistakes occurred several times in this project due to its complexity, but I think as far as I can tell, I managed to solve all of them.



