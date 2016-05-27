# Open Traffic App
What is the Open Traffic App?

The Open Traffic App is the interface that allows users to query data, plan routes, and view traffic data that has been collected as part of the Open Traffic project.

**Setup requires configuring 6 main components.**

1. Open Traffic App (The query tool)

2. Traffic Engine (The tool that converts raw GPS data into usable traffic data)

3. OpenStreetMap (The map data)

4. Open Trip Planner (The routing engine)

5. Open Traffic CSV loader (The tool that loads data into the Traffic Engine)

6. PostgreSQL database (to hold user account info and saved routes)

## Configuring the Open Traffic App
### 1. Open Traffic App


1. Checkout the repo: https://github.com/WorldBank-Transport/traffic-engine-app (Last tested with commit: XXX)

2. Configure using the README found in the repo

3.  Edit the following line in target/application.conf (assume you have copied this file from ROOT path to ROOT/target folder)

    `application.vex=http://osm.conveyal.com/vex to application.vex=http://localhost:9002`

### 2. Traffic Engine

1. Checkout the traffic engine repo: https://github.com/WorldBank-Transport/traffic-engine (Last tested with version: 166f0379308d9a5175efb8ef5f9dfb77da59b7cd)

2. Follow the README found in the repo to build and install the traffic engine

### 3. Open Street Map

1. Checkout the VanillaExtract osm-lib from the repo: https://github.com/conveyal/osm-lib (last tested with commit: f88f3c8e387ec902e56406da2d45929cc1d799c2)

2. Follow the README found in the repo to build and install the traffic engine

### 4. Open Trip Planner

1. Checkout OpenTripPlanner from repo: https://github.com/opentripplanner/OpenTripPlanner (NEED TO USE COMMIT: d88ffc09e4274136034acf3e563c7f3dddf451a0)

2. build using `mvn package`

3. install using `mvn install`

### 5. CSV Loader

1. Checkout the CSV loader from repo: https://github.com/WorldBank-Transport/csv-loader (last tested with commit: 0df02db7e16282c0c4e0e995da66ecbb9cbcb1be)

2. Build using `mvn package`

3. Install using `mvn install`

## Loading the Data into the Traffic Engine

### 1. Load the OpenStreetMap PBF (vector tiles) into the OSM server.

a. The pbf for the Philippines can be found here: http://download.geofabrik.de/asia/philippines-latest.osm.pbf

b. create a folder 'testdata' right outside of osm-lib folder (cmds below are based on relative path)

c. in terminal, get to osm-lib directory

d. run cmd below ( this assumes you have a dir called /testdata and the pbf file is in it), it'll create test.db and import the pbf into it

`mvn exec:java -Dexec.mainClass="com.conveyal.osmlib.VanillaExtract" -Dexec.args="../testdata/test.db --load ../testdata/philippines-latest.osm.pbf"`

### 2. Start the traffic-engine.app

From the traffic-engine-app directory, execute the following to start the Vex server

`mvn exec:java -Dexec.mainClass="com.conveyal.osmlib.VanillaExtract" -Dexec.args="../testdata/test.db"`

and the following to start the main application:

`java -jar target/traffic-engine-app.jar`


### 3. Load the GPS Data

Execute the following to load the GPS data via CSV:

`java -jar /var/lib/opentraffic/csv-loader/target/csv-loader.jar -f <PATH TO YOUR DATA as CSV> -u http://localhost/locationUpdate`

The file can either be uncompressed or compressed with gzip, if the filename ends with ".gz". The CSV should have columns for time, vehicle ID, latitude, and longitude, in that order. For example, here is an example row:

`2016-01-15T16:00:00.000Z,100641,14.620206,121.098061`

### 4. Install PostgreSQL 9.3

apt-get install postgresql-9.3

Modify postgresql.conf, set listen_addresses to '*' like so:

`listen_addresses = '*'		`# what IP address(es) to listen on;

Modify pg_hba.conf to match the lines below:

`# "local" is for Unix domain socket connections only
`local   all             all                                     peer
`# IPv4 local connections:
`host    all             all             127.0.0.1/32            md5
`# IPv6 local connections:
`host    all             all             ::1/128                 md5