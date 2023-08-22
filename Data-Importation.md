# Data Importation

## Schema contstruction
Database schema was forward-engineered via an SQL Script which can be found as a file in the code tab.

## Dataset Importation

### Population

For the population dataset, due to the simplicity and low relative size, the data importation wizard was able to be used. To ensure deliberate results and unintended consequences, the data was imported into a dummy table *population_uncleaned*. 

After importation, an alter table command was used to add a primary key ID to the table to help with data decomposition into the premade tables.

```
ALTER TABLE population_uncleaned
ADD helper_id INT AUTO_INCREMENT PRIMARY KEY;
```

After this, an INSERT INTO statement was used in conjunction with a SELECT statement to transport certain columns from the *population_uncleaned* table to the main population table. 

```
INSERT INTO population (Date, Population)
SELECT date, population
FROM population_uncleaned;
```

Next another statement was used to transport the population over 18 data into the *population_over18* table. This had the added WHERE statement because over-18 data was not available for all population counts, so only tuples with non-zero populations over 18. 

```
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

```
LOAD DATA INFILE 'C:/nics-firearm-background-checks.csv' INTO TABLE background_checks_uncleaned
FIELDS TERMINATED BY ',' ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES;
```

This command tells MySQL how to read and parse the data and fields, as well as to ignore the header lines. 

After the data was successfully imported, a primary key id was added onto the table for easy decomposition. 

```
ALTER TABLE background_checks_uncleaned
ADD helper_id INT AUTO_INCREMENT PRIMARY KEY;
```

The decomposition of the background checks data was very simple and due to the nature of the tables' similarity, the INSERT INTO commands were all very similar. JOIN's were necessary to connect the data from the uncleaned table to the primary keys of the main *background_checks_data_instance* table which was the main table for the background checks in the schema. To create the main *background_checks_data_instance* table, the following command was used:

```
INSERT INTO background_check_data_instance (date_state_id, date, state)
SELECT helper_id, month, state
FROM background_checks_uncleaned;
```

After this, the 'date_state_idea' is used as the foreign key 'stat_id' to connect the other tables. For example, in the *prepawn* table, the uncleaned table was joined with the *background_checks_data_instance* table on date_state_idea = stat_id to get the information from the uncleaned table based on the id from the master table:

```
INSERT INTO prepawn (stat_id, handgun, longgun, other)
SELECT date_state_id, prepawn_handgun, prepawn_long_gun, prepawn_other
FROM background_checks_uncleaned
	JOIN background_check_data_instance
		ON date_state_id = helper_id;
```

After all of the tables(Permits, Prepawn, Redemption, Rentals, Returned_to_seller, Private_sale, and Totals) were filled with data, the uncleaned data table was dropped:

```
DROP table background_checks_uncleaned;
```

### Shootings

For ease of error checking due to the shootings.csv data needing a lot of cleaning up, the LOAD DATA method was used to import the data into the database. 

The csv file needed some modifications before the importation would run cleanly: First, there were corrupted characters that weren't able to be decoded by MySQL that needed to be removed. Next, the sources column had to be removed because there were multiple sources stored as a list separated by semicolons which also were used in line deliniation, therefore they were messing up the LOAD DATA reader. Finally, the date format was MM/DD/YYY, when it needed to be YYYY-MM-DD. This was done by replacing slashes and then using excel to change date format. After this, the LOAD DATA command could be ran to import the shootings data into a pre-made *shootings_uncleaned* table:

```
LOAD DATA INFILE 'C:\shootings_reconverted.csv' INTO TABLE shootings_uncleaned
FIELDS TERMINATED BY ',' ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES;
```



