## Section 1: My Major Contributions

**Most significant commits:** 
1. [7f7f6a366](https://github.com/lse-ds105/group-project-ds105a-2025-any-ideas/commit/7f6a3664ea2e59c35dfafdf6e85a26d1c38c2338) 
**Q2 data collection: sessions and drivers data:**

This commit involved API data collection workflow for weather analysis, fetching session metadata and driver information from OpenF1 API across all 2025 F1 sessions. I created 'sessions_2025.json' and 'drivers_2025.json' in 'data/raw/' directory with proper error handling and progress logging. This complemented the existing laps/stints/weather data to enable comprehensive weather-performance analysis. Additionally, this data was collected for the sake of the other team members in case it was needed for their analysis.

2. [5578d04](https://github.com/lse-ds105/group-project-ds105a-2025-any-ideas/commit/5578d04fc755582f3070e7bb3433e92c7910e0bb) 
**Final Analysis and plots for weather factors controlled for tyres:**

This commit was done after I completed comprehensive weather impact analysis in '04_data_analysis_q2.ipynb', implementing OLS regression with compound controls to quantify marginal effects of weather variables on lap performance. During this I created three publication-quality visualisations (temperature effects hexbin, rainfall violin plot, weather summary bar chart). This commit was significant as my plots were controlled for just tyre compound as it allowed me to create my plots on an x y plane efficiently rather than controlling for all variables e.g including drivers and teams. I did this as tyre compound seemed the most important control regarding weather effects on lap performance.

3. [699c462](https://github.com/lse-ds105/group-project-ds105a-2025-any-ideas/commit/699c462e81a3a2b5ca474abd05d6c18492f9da1b)
**Plot 3 Finished:**

This commit involved me finalising my complete analysis on the 'findings3.html' page ensuring that everything was ready for presentation. I remained consistent with Yihan's format to ensure that the website presentation remains fluid. To do this I checked Yihan's 'findings1.html' and used the same cell blocks but changed it to fit my analysis.

**What I implemented:**

I was responsible for Research Question 2: Quantifying how weather variables impact lap times during Formula 1 races.

I extended the team's data collection by fetching session metadata and driver information from the OpenF1 API, creating 'sessions_2025.json' and 'drivers_2025.json' files. I then built SQL queries to merge five database tables (laps, weather, stints, drivers, sessions) using session_key and driver_number as join keys, creating an integrated dataset where each lap's performance metrics were linked to its corresponding weather conditions, tyre information, and driver/team details.

I implemented a two-stage cleaning process. First, I identified and resolved the duplication issue by using composite keys (session_key + driver_number + lap_number) to extract 52,400 unique laps from the inflated dataset. Second, I applied IQR-based outlier filtering to remove pit stops, safety car laps, and other anomalous entries. By calculating Q1 - 1.5×IQR and Q3 + 1.5×IQR bounds for lap_duration, I filtered out extreme values (including laps exceeding 1900 seconds) while retaining 94% of valid racing data, producing a final clean dataset of 49,108 laps suitable for regression analysis.

I built the regression analysis workflow using Python's statsmodels library, implementing both simple regressions (to understand individual weather effects) and multiple regression with tyre compound controls (to isolate weather impacts while accounting for compound performance differences). I created dummy variables for HARD and SOFT compounds with MEDIUM as the reference category, then fit the model: 'lap_duration ~ air_temperature + track_temperature + humidity + wind_speed + rainfall + compound_HARD + compound_SOFT'. I extracted and interpreted the regression coefficients to quantify marginal effects for each weather factor.

Finally, I worked on developing visualisations ensuring that I was able to communicate findings effectively through the use of 3 unique plots. I did this to ensure my plots had a variety but were also insightful and clear for readers to understand. For the summary, I designed a bar chart displaying all five weather variable effects side-by-side.

**Technical decisions:**

I chose to use compound-controlled regression rather than fully controlling for teams and drivers to maintain model interpretability while still isolating weather effects from key confounding factors. Tyre compound was the most theoretically relevant control variable—different compounds have inherently different performance characteristics that could mask weather relationships. Controlling for all 10 teams and 20 drivers would have added complexity without substantially improving the weather effect estimates, and more importantly, would have made visualization impossible on standard 2D plots. By limiting controls to compound, I could create interpretable hexbin scatter plots with visible trend lines for each tyre type, allowing readers to see the weather-performance relationship directly rather than relying solely on regression coefficients.

For outlier removal, I selected IQR-based filtering over arbitrary threshold cutoffs to ensure the filtering criteria had statistical justification. Setting bounds at Q1 - 1.5×IQR and Q3 + 1.5×IQR is a standard approach that adapts to the data's actual distribution rather than imposing fixed lap time limits that might inadvertently remove legitimate variation across different circuit types. This method removed clear outliers while preserving 94% of racing laps.

For the weather-lap merge, I chose to deduplicate by keeping the first weather reading per lap rather than attempting to match lap timestamps to closest weather readings. Weather updates every minute and laps average 90 seconds, so perfect temporal alignment wasn't feasible. The first-occurrence deduplication was computationally simpler and avoided introducing errors from timestamp matching logic, while still providing representative weather conditions for each lap since weather changes gradually rather than second-by-second.

I selected hexbin plots over standard scatter plots for temperature visualizations because with 49,108 data points, traditional scatter plots become unreadable. Hexbin density plots show both the relationship trend and data concentration patterns, revealing where most laps cluster while still displaying the full range. For rainfall comparison, I chose violin plots over box plots to show the complete distribution shape, making it visually apparent that rain not only shifts the mean but also increases variability.

**Challenges and solutions:**

The main challenge was handling the weather-lap merge which initially created massive duplication—the query returned 7.5 million rows from what should have been 52,400 unique laps. This happened because weather data updates every minute while laps occur every ~90 seconds, causing each lap to match with multiple weather readings when joining on session_key alone. I debugged this by checking unique lap counts versus total rows. I resolved it by deduplicating on composite keys (session_key + driver_number + lap_number), which correctly identified unique laps and reduced the dataset to the expected size.

Another significant challenge was missing data in the processed database. The tyre_age_at_start field was entirely null (100% missing) and wind_direction was absent from the weather table despite being mentioned in our research plan. Rather than attempting to recalculate these fields from raw data or waiting for database fixes, I adapted my analysis to just include tyre compound and removed 'wind_direction' as I didn't think it was as important as the other weather variables.

I encountered difficulties implementing the visualizations, particularly matching statistical results to visual representations. Initially, I created scatter plots with trend lines showing simple regression relationships, but labeled them with compound-controlled coefficients, creating a mismatch between what viewers saw and what the numbers represented. After recognizing this inconsistency, I redesigned the temperature plot to show compound-specific trend lines. This allowed me to display the controlled effects visually rather than just numerically. 

The HTML documentation presented its own challenges as I was not familiar with using this. I needed to match Yihan's findings page structure and F1-themed styling while adapting it for different content. I looked at her 'findings1.html' code to understand the section layout and formatting. I then replicated this in my 'findings3.html' to ensure our website remained consistent throughout.

## Section 2: Learning Integration 

## Learning Integration

Throughout the course, I received feedback on code organization and documentation practices that directly shaped my approach to this final project. In Mini Project 1, Jon noted that there were scattered imports and vague commit messages that made the code difficult to follow and review. For this project, I consolidated all imports at the top of each notebook section and wrote commit messages that provided value for the reader to understand what the commit consistented of. This change was especially useful as this project involved working with others so commit messages are quite important. 

Another piece of feedback I received from earlier projects concerned the depth of my analysis. In Mini Project 2, it was noted that my analysis wasn't that strong. For this project, I addressed this by implementing a comprehensive regression analysis workflow rather than relying solely on descriptive statistics. I went beyond simple correlations to build controlled regression models that isolated weather effects from confounding factors like tyre compound. I also ensured my data cleaning process was systematic and well-documented, using IQR-based filtering with clear statistical justification rather than arbitrary thresholds. This focus on depth on analysis, which was a weakness in earlier work, became a strength in demonstrating thorough understanding of the weather-performance relationships in the final project. Finally, I ensured my plots had narrative titles and consice analysis for readers to understand what is being illustrated.