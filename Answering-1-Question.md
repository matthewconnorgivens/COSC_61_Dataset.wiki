## Question:

### What percent of shootings are done by people with mental health issues?

To answer this question we will use the compound query:

```sql
SELECT
    (COUNT(CASE WHEN `prior_signs_reported` = 'yes' THEN 1 END) / COUNT(*)) * 100 AS percentage
FROM
    mental_health;
```

* The _COUNT(CASE WHEN prior_signs_reported = 'yes' THEN 1 END)_, counts the number of rows where the specified column has the value 'yes'.
* The _COUNT(*)_ This part of the query counts the total number of rows in the table.
* Therefore this calculates the percentage by dividing the count of 'yes' rows by the total row count and then multiplying by 100 to get the percentage.

This query finds how many shootings' perpetrators had prior mental health issues reported before the shooting was committed. 

![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/81ee83b6-07c4-4e32-a008-3d820897e19d)

The results are very telling, of the data we have, we can see over 50% of the shootings were done be people who had prior mental health issues.

There is something that might detract from this data though, some cases don't have information on the shooter's mental health and therefore there is no way to know if the shooter had or didn't have mental health issues. Therefore we can modify the query to only look at tuples that are 'yes' or 'no':

```sql
SELECT
    (COUNT(CASE WHEN prior_signs_reported = 'yes' THEN 1 END) / COUNT(CASE WHEN prior_signs_reported IN ('yes', 'no') THEN 1 END)) * 100 AS percentage
FROM
    mental_health;
```

This query contains a big difference: The yes-counting clause is only divided by all of the columns that are 'yes' or 'no', excluding 'unclear'. The result is we are only looking at data that we have, painting a more accurate picture of the statistics. The new result as we can see is shocking. Nearly 75% of shooters with mental health data available had reported mental health issues prior to their incidents. 

![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/14c35949-4ccb-4b7a-8a34-3a4d14e0db83)

Important things to note about this statistic though:

* The severity of the issues is unknown and could vary widely between cases. Mental health is a nuanced and multifaceted topic, and individuals with varying levels of mental health concerns might not all pose the same level of risk for violent behavior. Many people with mental health issues lead productive and nonviolent lives, and it's important not to stigmatize or generalize about individuals based solely on their mental health status.

* Many people with mental health issues choose not to seek treatment and therefore those go undiagnosed and unreported. 

* While the statistic indicates a high percentage of shooters with reported prior mental health issues, it's essential to remember that correlation does not necessarily imply causation. Just because a high percentage of shooters have prior signs of mental health issues doesn't mean that mental health issues are the direct cause of their actions. 

* What constitutes a "prior sign" and how it's reported--if it even is reported--might differ, introducing inconsistency and potential inaccuracies into the data.

