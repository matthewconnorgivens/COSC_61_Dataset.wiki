# Database Design

All three data sets will be kept in the same database schema: 'shootings_db' which is modeled via entity-relationship design accessible and downloadable in the shootings_db_erd.mwb file on the main files page.

## Design Choices

### Population

![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/ee6fb055-a457-4cdf-874d-0172426e3b8e)


Starting off with the population CSV table, the smallest of the three, this data is divided into two tables: 'population' and 'population_over_18'. The primary is an auto-incrementing integer, one per date statistic. Not all population instances contain data on the over-18 population, therefore the two tables, such that a population data instance will only exist in the over_18 table if it has over_18 data. 

This data can be easily transferred from CSV format to a rudimentary table via the SQL import wizard, from which it will be cleaned up and split into separate tables.

### NICS Background Checks

![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/8417c975-3348-45cc-9156-166b88248bd9)

Next, we have the NICS Background Checks data. The statistics within this chart represent the number of firearm background checks initiated through the NICS. It should be noted, that this does not account for all information of firearm sales though. Each tuple in the 'background_check_data_instance' table, represents an instance of background check data from the NICS for a state for one month. These tuples are represented throughout the tables via the primary key: 'stat_id'. Other than the 'background_check_data_instance' table, each table represents a type of transaction submitted to the National Instant Criminal Background Check System (NICS). In addition, each type of transaction is broken down by the type of firearm—handgun, long gun, and other.

The following descriptions are provided by the NICS to understand the data:

Weapon Types:

