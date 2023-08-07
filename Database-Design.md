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

* Handgun—(a) any firearm which has a short stock and is designed to be held and fired by the use of a single hand; and (b) any combination of parts from which a firearm described in paragraph (a) can be assembled.
* Long Gun—a weapon designed or redesigned, made or remade, and intended to be fired from the shoulder, and designed or redesigned and made or remade to use the energy of the explosive in (a) a fixed metallic cartridge to fire a single projectile through a rifled bore for each single pull of the trigger; or (b) a fixed shotgun shell to fire through a smooth bore
either a number of ball shot or a single projectile for each single pull of the trigger.
* Other—refers to frames, receivers, and other firearms that are neither handguns nor long guns (rifles or shotguns), such as firearms having a pistol grip that expel a shotgun shell, or National Firearms Act firearms, including silencers

The transaction types indicated in yellow on the chart are for background checks initiated by an officially-licensed Federal Firearms Licensee (FFL) or criminal justice/law enforcement agency prior to the issuance of a firearm-related permit or transfer. The indication of “multiple” denotes a background check where more than one type of firearm is associated to a
single background check and “admin” denotes the administrative checks that are for other authorized uses of the NICS.
Other types of transactions are explained below:

* Pre-Pawn—background checks requested by an officially-licensed FFL on prospective firearm transferees seeking to pledge or pawn a firearm as security for the payment or repayment of money, prior to actually pledging or pawning the firearm.
* Redemption—background checks requested by an officially-licensed FFL on prospective firearm transferees attempting to regain possession of a firearm after pledging or pawning a firearm as security at a pawn shop.
* Returned/Disposition—background checks requested by criminal justice/law enforcement agencies prior to returning a firearm in its possession to the respective transferee, to ensure the individual is not prohibited.
* Rentals—background checks requested by an officially-licensed FFL on prospective firearm transferees attempting to possess a firearm when the firearm is loaned or rented for use off the premises of the business.
* Private Sale—background checks requested by an officially-licensed FFL on prospective firearm transferees attempting to possess a firearm from a private party seller who is not an officially-licensed FFL.
* Return to Seller-Private Sale—background checks requested by an officially-licensed FFL on prospective firearm transferees attempting to possess a firearm from a private party seller who is not an officially-licensed FFL

Similar to the population table, this dataset comes in CSV form, and can be transferred into the database schema via the import wizard, from here I will add the primary key *stat_id* column and then use this to select certain attributes to insert into their respective, specialized tables

### Shootings

![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/9657d7da-2915-4e7a-acb4-11f22369ddc8)

Lastly, the shootings data, which has detailed information of mass shootings from 1982-2023 is split up into various tables based on the data. The table 'shooting' contains a unique integer primary key and is related to the name of the shooting as a way to identify the shooting throughout the tables, this key is referred to as 'case_id'. 
Some important things to note throughout this data is:

* There are two tables for perpetrators and weapons. This is because of the fact there might be multiple shooters or multiple weapons involved in the case. Therefore there is a table to outline the perpetrators in a case, and then another table to define details about the multiple perpetrators. The 'perpetrator' table and the 'perpetrator_details' table are connected via a composite key *case_id, perpetrator_number*. This ensures uniqueness and specificity when analyzing the data. The schema is the same for the weapons entity. 

* Mental Health data is split over two tables. There is a 'mental_health' table, which contains whether the perp(s) had mental health concerns reported prior to the incident--this data exists for all cases. And then there is a 'mental_health_details' table, which contains extended details about the perp(s) mental health. This extended data is not available for all cases, which is why it is split into a separate table and connected to the mental health table via *case_id* and a boolean in the 'mental_health' table denoting whether it exists or not.

This dataset comes in CSV form, and can be transferred into the database schema via the import wizard, from here I will add the primary key *case_id* column and then use this to select certain attributes to insert into their respective, specialized tables. 