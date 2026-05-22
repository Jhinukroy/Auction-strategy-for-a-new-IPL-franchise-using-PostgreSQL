**IPL Auction Analytics: Building a Winning Franchise**

**🏏 Project Overview**

This project focuses on developing a data-driven auction strategy for a new IPL franchise. By analyzing historical player performance data using SQL, we identify high-impact players, consistent run-scorers, and wicket-taking bowlers to build a balanced and competitive squad.

**📊 Key Insights**

The analysis provides actionable insights into player categories:

**High-Impact Batsmen:** Identified by strike rates with a minimum of 500 balls faced.

**Consistent Performers:** Identified by batting averages over at least 28 matches.

**Bowling Specialists:** Evaluated based on economy rates and wicket-taking frequency.

**🛠️ Tools & Environment**

**Database:** PostgreSQL (or MySQL)

**Data Source:** IPL Historical Ball-by-Ball Data (2008-2020)

**Visualization:** Charts generated via Excel

**📖 Data Dictionary**

Understanding the underlying data is crucial for the analysis. Below are key columns used in the SQL queries:

**batsman_runs:** The number of runs scored by the batsman on a specific ball.

**extra_runs:** Runs awarded via extras (wides, no-balls, etc.).

**wicket_ball:** A binary flag (1 or 0) indicating if a wicket fell on that delivery.

**total_runs:** The sum of batsman runs and extra runs.

**📜 License**

This project is licensed under the MIT License. You are free to use, modify, and distribute this code as long as the original author is credited.
