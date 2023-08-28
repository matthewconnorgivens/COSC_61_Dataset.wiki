# Shootings Interactive Map

To enhance the database design and add additional functionality and interactiveness with the data, I aim to create a way to view all of the locations of the shootings on a map, allowing for further understanding of location trends in shootings. 

## Part 1: Environment Setup

To add functionality to my SQL database, I chose to use PHP as my web scripting language due to the ease of SQl-PHP functionality that comes from the mysqlnd library. To run PHP you also need a web server environment, to set this up I chose to download the integrated platform XAMPP, which bundles Apache-the web server, a MySQL server, and PHP. This allows me easy access to the entire suite of software.
![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/2aa5f1f8-d21b-471a-97ba-adf7788c9951)
_A screenshot of XAMPP running Apache and MySQL_

An important thing to note is that due to the fact I already have MySQL Workbench running a server locally in the port _3306_, I set the MySQL server that comes integrated with XAMPP in the port _3307_. A detailed explanation on how to do this can be found [here](https://youtu.be/gxYpitQmais?si=ztsWimadZ_dFsOkS).

Choosing to use the XAMPP SQL server has a big drawback, I will have to transfer all of the data from the local server on port 3306 into the XAMPP server on 3307, this will be detailed in Part 3: Data Transfer.

Issues Encountered: Initially when I tried to set up Xampp, I did not realize it installed its own version of MySQL, which caused a lot of issues and I didn't know how to fix them or what the cause was. After consulting the professor and understanding what was going on, I was able to readjust my approach to the environment set up and opted to set up a new server with Xampp and transfer the data instead. 

Time for this part: 4 Hrs

## Part 2: Map Setup

To add functionality of the map, I will use a Google Maps API key, which can be accessed for free at low use rates [here](https://developers.google.com/maps/documentation/geocoding). This specific API, the geocoding API allows data in Longitude and Latitude form to be displayed on the map, perfect for how the shootings data is stored. 

Before writing any of my own code, I wanted to start with scripts which I know to work so that I could test my environment's functionality as well as have some code to go off to guide my own scripts. For this, I used this [tutorial](https://youtu.be/09E9T1-4O4Q?si=XBeXL0j7vFujMkYQ), which uses a google maps API to plot two points on a map and draw a route between them. 

Because of the use of an irregular port for the SQL server, the provided code needs a minor change to correctly execute: in line 7 of 'index.php' the following code is provided to connect to the MySQL database:
```PHP
$mysqli = new mysqli($host, $user, $pass, $db) or die($mysqli->error);
```
This code will not connect and will give an error statement, the port must be specified as an extra parameter:
```PHP
$mysqli = new mysqli($host, $user, $pass, $db, 3307) or die($mysqli->error);
```
After this, the PHP script can execute the webpage and show the coordinate values we created in the database on the map:

![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/ec2b3744-8f4a-4547-8d84-46c87d1b6b98)
_The map showing the path between NYC and Hanover, NH_

Issues Encountered: For this part of the process, I only had one really big issue and that was with the mentioned new _mysqli()_ bug which I fixed by adding a port number in the parameters, however, this solution took a while to find

Time for this part: 2.5 Hrs

## Part 3: Data Transfer

For ease of data usage, a new table was created which contains all of the attributes we will be using. The table can be created with the enahncement_table_script.sql in the repository code.

Next, the database must be transported to a _.sql_ file. The Screenshot below details the export configuration settings used:
![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/21c725b3-d806-4bae-b637-99f6a452ced8)
_MySQL Database export page_

This spits out a .SQL file containing all the information needed to recreate the database on our PHPmyAdmin Server. To do this, we just need to go to the import page and select our file as shown below:
![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/65212aeb-c1e9-4407-9096-c987b43f2908)
_the PHPmyAdmin import screen_

After that, we have full access to our shootings_db database. A copy of our .SQL file can be found in the code repository. 
![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/13809c26-ad35-4623-a3c0-0e1c954aa16f)
_The shootings database in the PHPmyAdmin server_

Issues Encountered: This part was by far the most smooth, a minor issue was because of the options for data transfer, I had to do some research figuring out which are necessary or not. 

Time for this part: 30 minutes

## Part 4: Script Writing

After confirming my environment worked and could run PHP, SQL, and Javascript by using the source code found in the aforementioned tutorial, I was able to start working on the script that would show the data. The goal was to have markers placed on the map at the Lat/Long values where the shootings happened and details about the shootings would pop up if the user double clicked on the marker. 

Because PHP and JavaScript were unfamiliar to me, a considerable amount of time was spent understanding the logic and syntax of the source code and consulting forums on the Google Maps API library. 

The Structure of the script is outlined in parts below:

### Database Connection Setup:

Establishes a connection to the database using host, username, password, database name, and port.

### Data Retrieval:

Executes a PHP mysqli query to retrieve shooting incident data (latitude, longitude, case name, and summary) from the SQL database.
Iterates through the result rows and populates arrays with the results.

### HTML Structure:

Defines overall HTML structure with meta tags, styles, and the script.

### Map Initialization:

Calls a JavaScript function initMap() for initializing the Google Map.
Specifies map options, including default zoom level and center coordinates.

### Marker Creation and Interaction:

Iterates through the arrays containing latitude, longitude, case name, and summary data.
For each incident:
Creates a Google Maps marker with the provided latitude, longitude, and case name.
Attaches a "click" event listener to the marker to handle zooming and centering the map when clicked.
Attaches a "double-click" event listener to the marker to show detailed information in an info window when double-clicked.

### Info Window Creation and Content:

The "double-click" event listener creates an info window when a marker is double-clicked.
The content of the info window is generated dynamically using the case name and summary of the incident.
The info window is anchored to the marker and displayed on the map.

### Google Maps API Loading:

A script tag loads the Google Maps API with a provided API key and specifies initMap as the callback function.
The API loads asynchronously and initializes the map when it's ready.

### Instructions for Use:

A set of instructions for interacting with the map markers is described in HTML.

The full file is comprehensively commented for ease of understanding and can be found in the repository code under _index.php_.

There were a lot of hiccups and issues when writing the code, I will document three significant issues and how I solved them

### LatLng Dynamic Object Creation 

the _latlng_ object is how Google Maps stores latitude and longitude values. In the source code I used, the objects were created using hardcoded list indexes, like this

```javascript
coordinate = {<?php echo'lat:'. $latitudes[0] .', lng:'. $longitudes[0] ;?>};
```

Notice the PHP inside to show the spot of the PHP latitude/longitude array to use. The latlng object had to be made in javascript, and the php script would fit inside of the initialization. If I were to do a loop with an incrementing index, I would need to somehow access the javascript variable index inside of the PHP echo call to get something like this:

```javascript
for i < coordinate_list(
     coordinate = {<?php echo'lat:'. $latitudes[i] .', lng:'. $longitudes[i] ;?>};
```

This is unfortunately not possible, so instead, I had to convert the PHP SQL data into javascript objects, like this:

```javascript
var Latitudes_js =
	<?php echo json_encode($latitudes); ?>;
var Longitudes_js =
	<?php echo json_encode($longitudes); ?>;
```

This allowed me to use the new indexes of the javascript arrays to loop through and create the coordinates, removing the PHP from the equation:

```javascript
for (let index = 0; index < Latitudes_js.length; index++) {
	const myLatLng = { lat: parseFloat(Latitudes_js[index]), lng: parseFloat(Longitudes_js[index]) };
```

### Dynamic Name Creation

To add the event listeners to allow for user-marker interaction, I needed to add an event listener onto each individual marker, which I learned how to do via the google maps API library. Here's an example:

```javascript
marker.addListener("click", () => {
     Do_something()
});
```

This listener will run the function _do_something_ when the marker is clicked. Once it was implemented, every marker was clicked and every marker ran the function. However, in place of the do something, I had the map zoom in on the marker that was clicked, however, no matter which marker was clicked, the map would zoom in on the same marker only. I suspected it would be the last marker and I checked the database and confirmed my thoughts. This issue occurred because every marker had the same name and only the most recent would have its information stored as the variable _marker_.

To fix this, I looked into using the _case_name_ value gotten from SQL, however, variable data being used as a variable name was too confusing to implement and not optimal. Instead, I stored each marker in an array, to allow for easy retrieval. This solution required very little code and was very simple, all that needed to be done was to declare and array and push each marker to it during every for-loop iteration.  

### Click/Double-Click interference

After I implemented the click and double click listeners and got their functions working, I tested it and found that while it worked as intended, the interactions were not smooth because, during a double click, a single click was also registered, leading to choppy movement. I went online and found a solution to this using booleans and the timeout() feature. 

When the single click listener was called, a timeout would start, and if the double click was also called a boolean would be set to true. Then the timeout would be cleared and check the boolean, if it is true it would not run anything. At the end of the double click function, the boolean is set back to true. The full code is below:

```javascript
        var doubleClicked;
	var update_timeout = null;
	marker_array[index].addListener("click", () => {
	update_timeout = setTimeout(function () {
	    if (!doubleClicked) {
               Do_something();
	     }
           }, 400);
        });

	marker_array[index].addListener("dblclick", () => {
						
		clearTimeout(update_timeout);
		doubleClicked = true;
		
                Do_something();
	
		doubleClicked = false;
	});
```

Time for this part: 8 hrs

## Pictures of Working Product

In addition to the video in the README, here are some pictures of the working map:

![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/3710c152-29bf-4969-bea2-dbfaa861c6db)

![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/ef531421-552f-43e5-b041-b45b8176e8d4)

![image](https://github.com/matthewconnorgivens/COSC_61_Dataset/assets/121989218/4c6cd37c-48c5-4335-b83e-6b02dec18425)
























