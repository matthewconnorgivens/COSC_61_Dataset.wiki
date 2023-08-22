# Data Importation

## Schema contstruction
Database schema was forward-engineered via an SQL Script which can be found as a file in the code tab.

![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/0ead1a48-d828-460a-8a8e-18c106402f7a)

_Schema Data_

![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/9c5fc93a-520d-4f21-94a9-00c64e8026de)

_The created tables_

## Dataset Importation

### Population

For the population dataset, due to the simplicity and low relative size, the data importation wizard was able to be used. To ensure deliberate results and unintended consequences, the data was imported into a dummy table *population_uncleaned*. 

After importation, an alter table command was used to add a primary key ID to the table to help with data decomposition into the premade tables.

```sql
ALTER TABLE population_uncleaned
ADD helper_id INT AUTO_INCREMENT PRIMARY KEY;
```

After this, an INSERT INTO statement was used in conjunction with a SELECT statement to transport certain columns from the *population_uncleaned* table to the main population table. 

```sql
INSERT INTO population (Date, Population)
SELECT date, population
FROM population_uncleaned;
```

Next another statement was used to transport the population over 18 data into the *population_over18* table. This had the added WHERE statement because over-18 data was not available for all population counts, so only tuples with non-zero populations over 18. 

```sql
INSERT INTO population_over_18 (date_id, population_over_18, percent_over_18)
SELECT helper_id, population_over18, cast(pc_over18 as decimal(5,3))
FROM population_uncleaned
WHERE population_over18 > 1;
```

### Background Checks

Due to the size of the Background Checks csv file(13,000 rows), MySQL's data importation wizard was unable to process the data importation and another method needed to be used. Therefore, the LOAD DATA IN FILE method was used for this dataset importation. 

Before the data could be imported though, a table had to be made with which to load the data. Similar to the population data, a *background_checks_uncleaned* table was made with the appropriate attributes and datatypes. 

The background checks csv file needed a little bit of cleanup before it could be cleanly imported though:

* There were blank fields instead of 0's, so blank fields had to be selected and filled with 0's
* The dates were in YYYY-MM format and needed to be in YYYY-MM-DD format to fit the SQL datatype. Therefore '-01' was concatenated onto every tuple's date

After data cleanup and table creation, we can use the LOAD DATA command:

```sql
LOAD DATA INFILE 'C:/nics-firearm-background-checks.csv' INTO TABLE background_checks_uncleaned
FIELDS TERMINATED BY ',' ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES;
```

This command tells MySQL how to read and parse the data and fields, as well as to ignore the header lines. 

After the data was successfully imported, a primary key id was added onto the table for easy decomposition. 

```sql
ALTER TABLE background_checks_uncleaned
ADD helper_id INT AUTO_INCREMENT PRIMARY KEY;
```

The decomposition of the background checks data was very simple and due to the nature of the tables' similarity, the INSERT INTO commands were all very similar. JOIN's were necessary to connect the data from the uncleaned table to the primary keys of the main *background_checks_data_instance* table which was the main table for the background checks in the schema. To create the main *background_checks_data_instance* table, the following command was used:

```sql
INSERT INTO background_check_data_instance (date_state_id, date, state)
SELECT helper_id, month, state
FROM background_checks_uncleaned;
```

After this, the 'date_state_idea' is used as the foreign key 'stat_id' to connect the other tables. For example, in the *prepawn* table, the uncleaned table was joined with the *background_checks_data_instance* table on date_state_idea = stat_id to get the information from the uncleaned table based on the id from the master table:

```sql
INSERT INTO prepawn (stat_id, handgun, longgun, other)
SELECT date_state_id, prepawn_handgun, prepawn_long_gun, prepawn_other
FROM background_checks_uncleaned
	JOIN background_check_data_instance
		ON date_state_id = helper_id;
```

After all of the tables(Permits, Prepawn, Redemption, Rentals, Returned_to_seller, Private_sale, and Totals) were filled with data, the uncleaned data table was dropped:

```sql
DROP table background_checks_uncleaned;
```

### Shootings

For ease of error checking due to the shootings.csv data needing a lot of cleaning up, the LOAD DATA method was used to import the data into the database. 

The csv file needed some modifications before the importation would run cleanly: First, there were corrupted characters that weren't able to be decoded by MySQL that needed to be removed. Next, the sources column had to be removed because there were multiple sources stored as a list separated by semicolons which also were used in line deliniation, therefore they were messing up the LOAD DATA reader. Finally, the date format was MM/DD/YYY, when it needed to be YYYY-MM-DD. This was done by replacing slashes and then using excel to change date format. After this, the LOAD DATA command could be ran to import the shootings data into a pre-made *shootings_uncleaned* table:

```sql
LOAD DATA INFILE 'C:\shootings_reconverted.csv' INTO TABLE shootings_uncleaned
FIELDS TERMINATED BY ',' ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES;
```

After this, a primary key id was added to the table to help data decomposition:

```sql
ALTER TABLE shootings_uncleaned
ADD helper_id INT AUTO_INCREMENT PRIMARY KEY;
```

Then, the main table which will contain the *case_id* which will be used to connect the rest of the tables for the shootings data is created via an INSERT INTO statement:

```sql
INSERT INTO shooting (case_id, case_name)
SELECT helper_id, CaseName
FROM shootings_uncleaned;
```

Next, the rest of the simple tables(Victims, Summary, Weapon_details, Perpetrator, and Situational attributes) were created with similar INSERT INTO statements that joined data from the uncleaned table with the ID from the main shootings table, the statement used for *Victims* is shown below:

```sql
INSERT INTO victims (case_id, fatalaties, injured, total_victims)
SELECT case_id, Fatalities, Injured, TotalVictims
FROM shootings_uncleaned
	JOIN shooting
		ON case_id = helper_id;
```

The Situational attributes table had a branch table called *shooting_long_lat* that contained longitude and latitude data values for the cases If they were provided. To create this table, all the long/lat values were added to the table and then the tuples were removed if the longitude was equal to 0, leaving only cases with long/lat values:

```sql
INSERT INTO shooting_long_lat (`case_id`, `longitude`, `latitude`)
SELECT `case_id`, `Longitude`, `Latitude`
FROM shootings_uncleaned
	JOIN shooting
		ON case_id = helper_id;
        
-- remove tuples where the longitude and latitude are unknown
DELETE FROM shooting_long_lat
WHERE longitude = 0;
```

The mental health tables required extra work beyond just importing the data. The *mental_health* table was filled with a attribute denoting if there were prior signs of mental illness and another denoting if there are additional details that are contained in the mental health details table. To achieve this, first data was filled into both tables, with yes being the initial default for additional details, then tuples that had details equal to "Unclear" were removed from *mental_health_details*. Then, if a case_id did not appear in *mental_health_details*, the additional details variable was changed to no. The commands that were used:

```sql
-- fill mental health table        
INSERT INTO mental_health (`case_id`, `prior_signs_reported`, `has_details`)
SELECT `case_id`, PriorMentalHealthIssues, 'yes'
FROM shootings_uncleaned
	JOIN shooting
		ON case_id = helper_id;      

-- fill mental health details table
INSERT INTO mental_health_details (`case_id`, `mental_health_detailscol`)
SELECT `case_id`, MentalHealthDetails
FROM shootings_uncleaned
	JOIN shooting
		ON case_id = helper_id; 

-- clear tuples from mental health details that don't have any details
DELETE FROM mental_health_details
WHERE mental_health_detailscol = 'Unclear';

-- update mental_health table to show whether or not a case has mental health details avaliable
UPDATE mental_health
SET `has_details` = 'no'
WHERE `has_details` = 'yes'
AND case_id NOT IN (SELECT case_id FROM mental_health_details);
```

For the Perpetrator table, the information was filled in, with *shooter_number* defaulted to 1 because there was only one case with a second shooter, therefore it would be manually added into the perpetrator table via value editor. Then, the data from the uncleaned table was joined with the *case_id* and *shooter_number* to fill out the perpetrator details table, and the second shooter's details were added manually via value editor. The code is as follows:

```sql
-- fill perpetrator table        
INSERT INTO perpetrator (`case_id`, `shooter_number`)
SELECT `case_id`, 1
FROM shootings_uncleaned
	JOIN shooting
		ON case_id = helper_id; 
        
-- fill perpetrator table        
INSERT INTO perpetrator_details (`case_id`, `shooter_number`, `race`, `gender`)
SELECT `case_id`, shooter_number, SuspectRace, SuspectGender
FROM shootings_uncleaned
	JOIN perpetrator
		ON case_id = helper_id; 
```

After all of the data was added, the uncleaned data table was dropped:

```
DROP TABLE shootings_uncleaned;
```



