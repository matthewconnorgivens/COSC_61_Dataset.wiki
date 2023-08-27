# Shootings Interactive Map

To enhance the database design and add additional functionality and interactiveness with the data, I aim to create a way to view all of the locations of the shootings on a map, allowing for further understanding of location trends in shootings. 

## Part 1: Environment Setup

To add functionality to my SQL database, I chose to use PHP as my web scripting language due to the ease of SQl-PHP functionality that comes from the mysqlnd library. To run PHP you also need a web server environment, to set this up I chose to download the integrated platform XAMPP, which bundles Apache-the web server, a MySQL server, and PHP. This allows me easy access to the entire suite of software.
![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/2aa5f1f8-d21b-471a-97ba-adf7788c9951)
_A screenshot of XAMPP running Apache and MySQL_

An important thing to note is that due to the fact I already have MySQL Workbench running a server locally in the port _3306_, I set the MySQL server that comes integrated with XAMPP in the port _3307_. A detailed explanation on how to do this can be found [here](https://youtu.be/gxYpitQmais?si=ztsWimadZ_dFsOkS).

Choosing to use the XAMPP SQL server has a big drawback, I will have to transfer all of the data from the local server on port 3306 into the XAMPP server on 3307, this will be detailed in Part 3: Data Transfer.

## Part 2: Map Setup

