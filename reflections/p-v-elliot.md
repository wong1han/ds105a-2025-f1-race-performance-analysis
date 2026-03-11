Name: Poppy Elliot

Github user name: p-v-elliot

## Section I: Personal Contributions

### 1. [NB01 Data Collection - Pit Stop Strategy Data](https://github.com/lse-ds105/group-project-ds105a-2025-any-ideas/blob/main/notebooks/01_data_collection.ipynb)

I collected data for pit stops, race control events, and position tracking from the OpenF1 API for the 2025 season to analyze pit stop strategy and race performance. This involved making sequential API calls across multiple session keys with appropriate rate limiting and error handling to ensure complete data coverage.

### 2. [NB02 Data Cleaning - Pit Stop Data](https://github.com/lse-ds105/group-project-ds105a-2025-any-ideas/blob/main/notebooks/02_data_cleaning.ipynb)

**What I implemented:** Clean the data for pit stops, race control events, and position tracking.

**Technical decisions & Challenges and solutions:**
When creating dataframes for my three datasets, I encountered the same issue as Yihan with string records mixed in with dictionary objects. Following the group's established pattern, I checked for data quality and filtered out these malformed records which appeared to be API error responses. After converting to dataframes, I handled datetime conversions using `pd.to_datetime()` with `format='mixed'` to accommodate varying timestamp formats. For pit stops, I filtered out records with null pit_duration values since these likely represent incomplete stops or data collection errors that would distort the analysis. I used the IQR method to remove outliers in pit duration because extremely long stops (caused by technical issues or penalties) don't reflect normal strategic pit stops and would skew the timing analysis. I dropped all records missing critical fields including session_key, driver_number, date, and lap_number because without these we cannot properly link pit stops to race context or analyze timing effects.

### 3. [NB03 Build Database](https://github.com/lse-ds105/group-project-ds105a-2025-any-ideas/blob/main/notebooks/03_build_database.ipynb)

I contributed my three cleaned datasets (pits, race_control, positions) to the database structure that Yihan designed, ensuring they integrated properly with the existing reference tables through foreign key relationships on session_key and driver_number.

### 4. [NB04(3) Pit Stop Strategy Analysis](https://github.com/lse-ds105/group-project-ds105a-2025-any-ideas/blob/main/notebooks/04(3)_pit_stop_analysis.ipynb)

**What I implemented:** Analyzed the relationship between pit stop timing and race performance by joining pit stop data with race control events, categorizing pit timing strategies, and implementing regression analysis to quantify timing effects.

**Technical decisions:**
First, I needed to identify which pit stops occurred during safety car periods since teams often pit under safety cars to minimize time loss. This required iterating through pit stops and checking race control events for safety car flags. I chose a 2-minute tolerance window, though this was challenging because race control categorization was inconsistent - I had to use LIKE operators to catch variations like 'SAFETY CAR DEPLOYED' vs 'SC'. 

I categorized pit stops into three timing windows: Early (laps 1-15), Mid (laps 16-35), and Late (lap 36+). These bins reflect typical F1 race strategy where most teams pit mid-race when tyre degradation balances against track position loss. The bin edges are based on average race lengths of 50-60 laps.

For the regression analysis, I implemented OLS regression to quantify the effect of lap number on pit duration, controlling for safety car periods. The control variable was essential because safety car periods are a confounding factor - they influence both when teams choose to pit and how long stops take (more pit lane traffic during safety cars). Without this control, the lap number coefficient would be biased.

I set a threshold for filtering pit stops - only including those from Race sessions (not practice or qualifying) because pit strategy is only strategically meaningful in races where position and fuel load matter.

**Challenges and solutions:**
The biggest challenge was identifying safety car periods from race control data. Initially I tried using merge_asof for datetime matching between pit times and race control events, but timestamp precision issues made this unreliable. The iterative approach checking lap numbers was more transparent even if less efficient - with our dataset size (hundreds of pit stops rather than tens of thousands of laps) the performance penalty was negligible.

Another issue was database schema mismatches. The sessions table used `session_type` rather than `session_name` which caused multiple OperationalErrors until I checked actual column names with PRAGMA queries. This taught me to always verify schema before writing complex SQL joins rather than assuming structure.

Initially my regression results showed a weak relationship between lap number and pit duration. After adding the safety car control variable, the lap number effect became clearer, demonstrating how confounding variables can mask true relationships. This aligns with the causal inference concepts from week 7 about controlling for factors that influence both predictor and outcome.

### 5. [NB04(3) Pit Stop Strategy Visualizations](https://github.com/lse-ds105/group-project-ds105a-2025-any-ideas/blob/main/notebooks/04(3)_pit_stop_analysis.ipynb)

**What I implemented:**
To explore pit stop timing patterns, I created four main visualizations. First, a dual-panel plot showing pit duration across race distance (separated by timing category with polynomial trend lines) and a bar comparison of pit duration under normal racing vs safety car conditions. Second, a distribution chart showing that mid-race pit stops dominate F1 strategy. Third, a horizontal bar chart comparing team pit stop performance with error bars showing consistency. Fourth, a hexbin density plot showing where pit stops cluster across race distance.

**Challenges and solutions --> Technical decisions:**
For the timing analysis plot, I initially tried a single scatter plot but it was cluttered and masked strategic variation between early, mid, and late race phases. Separating by timing category with distinct colors (blue for early, red for mid, green for late) made patterns much clearer. Polynomial trend lines (degree 1) for each category helped visualize the relationship without overfitting.

I chose hexbin plots over scatter plots for the density visualization because with hundreds of overlapping points, individual markers would create a solid blob obscuring the true data distribution. The hexbin with a gridsize of 30 balanced detail with readability. The color gradient (YlOrRd colormap) makes it easy to identify where pit stops cluster without explicitly counting.

For team comparison, horizontal bar charts work better than vertical because team names can be quite long. Error bars showing standard deviation were essential because mean alone doesn't tell the full story - some teams might have fast average stops but high variance suggesting inconsistency in pit crew performance or strategy execution.

The safety car comparison used both box plots and violin plots because they complement each other - box plots clearly show quartiles and outliers while violin plots reveal the full distribution shape. You can see safety car periods have a different distribution suggesting teams behave differently strategically during these windows, rushing to capitalize on the opportunity to pit with minimal time loss.

All visualizations were saved at 300 dpi to ensure crisp quality in final reports, following professional data visualization standards.

## Section II: Learning Integration

In mini-project 2 feedback, I was encouraged to be more rigorous about checking data quality and handling edge cases. In this project, I implemented systematic checks at every stage - verifying column names with PRAGMA queries before writing SQL joins, using `.describe()` to check distributions after each transformation, and explicitly filtering for Race sessions only rather than assuming all data was relevant. This prevented several potential errors that would have produced misleading results.

I was also advised to think more carefully about confounding variables in my analysis. In this project, I made sure to control for safety car periods when analyzing pit stop timing effects. Initially I didn't include this control and the lap number effect was weak and unclear. After adding the safety car indicator, the true relationship emerged. This demonstrated the importance of understanding the data generating process - teams don't pit randomly, they respond to race conditions, so those conditions must be accounted for in the model.

The feedback about improving code readability led me to structure my SQL queries more clearly with proper formatting and comments explaining the join logic. Breaking complex operations into smaller steps with intermediate variables also made debugging much easier when I encountered the schema mismatch issues.

In previous projects, I sometimes jumped straight to visualization without thorough exploratory analysis. This time I spent more effort on understanding distributions, checking for outliers with the IQR method, and validating assumptions before modeling. For instance, discovering the extremely long pit stops (60+ seconds) early on and understanding they represented technical issues rather than strategy helped me make an informed decision about outlier filtering rather than just removing arbitrary percentiles.