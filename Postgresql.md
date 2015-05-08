Find the revised second part on PostGIS here https://github.com/glass-bead-labs/sensor-group/wiki/PostGIS

**Installation**

Let's get through this very patiently and get anyone up and running (please help your neighbour if already done).

You will find the documentation for Postgresql here http://www.postgresql.org/. We will work with version 9.3 
which is usually the one included in the packaging systems of various OS.

The installation examples below already include PostGis (if not mentioned otherwise, it will not hurt to include it from the start).

If you already have PostgreSQL on your system you could test with

```sh
psql -c "SELECT version();"

# or (Ubuntu)

sudo -u postgres psql -c "SELECT version();"
```

*Ubuntu*

```sh
sudo apt-add-repository ppa:ubuntugis/ubuntugis-unstable
sudo apt-get update
sudo apt-get install postgresql-9.3-postgis-2
```

*MacOS*

Using home brew:

```
brew install postgis
```

Home brew may not create the database by default, but this command will create the DB in the standard location:

```
initdb /usr/local/var/postgres
```

If that database already exists, you can launch postgres like this:

```
postgres -D /usr/local/var/postgres
```

If there is a problem, and you're not worried about your data, there is no problem with `rm -rf /usr/local/var/postgres`, and then proceed to `initdb`. There's also a method to register postgres with launchctl, but that's out of scope for this wiki.

VERIFY: The initial user on MacOS is the user you are currently using while setting up using peer authentication. Password authentication seems to work out of the box (unlike Ubuntu).

You could also use ```http://postgresapp.com/```

*Windows*

Install following packages:

From http://www.enterprisedb.com/products-services-training/pgdownload#windows
I picked the InstallerVersion 9.3.6 for Win x86-64.
When asked, create superuser postgres with password postgres (for now), leave the port (5432) alone.

To add Postgis, use the stack builder offered at the end of installation or install: 
http://download.osgeo.org/postgis/windows/pg93/postgis-bundle-pg93x64-setup-2.1.5-2.exe

To apply the command examples in window use the SQL shell: It will ask for command line parameters on start.
For using the defaults push enter (4 times).

There is also a nice online resource www.sqlfiddle.com to test basic SQL.


**Command line basics**

Use postgres user with peer authentication (peer authentication means that database user and system user have the same name) on Ubuntu (create a different superuser asap, see below), on MacOS the initial user is the user who created the database while logged on (VERIFY!):

```sh
psql 

#or

sudo -u postgres psql # Ubuntu for now
```

should give you a prompt. Create a new user:

```sql
CREATE ROLE dbuser CREATEDB LOGIN;
ALTER ROLE dbuser PASSWORD "unsicher";
```

exit with

```
\q
```

Use SQL from command line:

```sh
sudo -u postgres psql -c "CREATE DATABASE addresses;" 
sudo -u postgres psql -c "ALTER DATABASE addresses OWNER TO dbuser;"
```

Connect to the new database using the new user:

```sh 
psql addresses -U dbuser
```

* Now it is all the sudden a capital -U flag, well psql is a different command than sudo
Did it work?
* Whoopsie, this will probably fail (on Ubuntu), since we need to allow password authentication first

**Setting up password authentication**

Edit /etc/postgresql/9.3/main/pg_hba.conf as root user, e.g.

```sudo gedit /etc/postgresql/9.3/main/pg_hba.conf```

(Windows you will find the file at C:/Program Files/PostgreSQL/9.3/data/pg_hba.conf)

and add 

```
TYPE      DATABASE   USER    ADDRESS   METHOD

local     all        all               md5
```

... where the permissions are set (in this case, all local users can access all local databases via password authentication). *However* the user still has to be allowed to access the particular database and table.

Restart the PostgreSQL service in order to make changes available:

```
sudo service postgresql restart
```

***Create the first database***


(never forget the ';' which concludes a SQL COMMAND)

Connect to specific database using specific user:

```sh
psql addresses -U dbuser -c "CREATE SEQUENCE serial START 1;"
psql addresses -U dbuser -c "CREATE TABLE people ( \
    id integer PRIMARY KEY DEFAULT nextval('serial'), \
    first_name varchar(30),  \
    last_name varchar(30), \
    street varchar(30), \
    city varchar(30), \
    state varchar(2), \
    zip_code varchar(30));"
```

**Making life easier: pgadmin***

Yes, there is a graphic interface you can use to access your databases. It uses password authentication and the user postgres. At this point postgres (using peer authentication) does not have a password. So let's create one ...

```
sudo -u postgres psql
```

At the prompt 

```
\password
```

Change the password to postgres (or anything) and quit with.

```
\q
```

Now you can under *Ubuntu/Debian*

```
sudo apt-get install pgadmin3
```

*Mac* see here http://www.pgadmin.org/download/macosx.php
*Windows* see here http://www.pgadmin.org/download/windows.php

Run ```pgadmin``` and see whether it a opens and whether you can connect to local host.

**Loading some data**

Get example files:

```
git clone https://gist.github.com/f26f70996679504c61a3.git sqlintro
```

If you do not have git installed you can also download as zip file from
here https://gist.github.com/postfalk/f26f70996679504c61a3. (find download GIst)

*Loading .csv file*

```sql
COPY people(last_name, first_name, street, city, state, zip_code) 
    FROM '/home/falk/projects/sqlintro/people.csv' 
    DELIMITER ',' CSV HEADER;
```

**Transactions**

Sequence of SQL commands that are executed while one connection is open and that will be rolled back if the entire transaction fails.


```sql
BEGIN;
   DROP TABLE IF EXISTS people;
   DROP SEQUENCE IF EXISTS serial;
   CREATE SEQUENCE serial START 1;
   CREATE TABLE people ( 
      id integer PRIMARY KEY DEFAULT nextval('serial'),
      first_name varchar(30), 
      last_name varchar(30), 
      street varchar(30),
      city varchar(30),
      state varchar(2),
      zip_code varchar(30));
   COPY people(last_name, first_name, street, city, state, zip_code) 
      FROM '/home/falk/projects/sqlintro/people.csv' 
      DELIMITER ',' CSV HEADER;
COMMIT;
```

***CREATE, retrieve, UPDATE, DELETE (CRUD) operations***

**SELECTING DATA**

*Most basic*

```sql
SELECT * FROM people;
```

*Only specified fields in specific order*

```sql
SELECT first_name, last_name FROM people;
```

*Rename return fields*

```sql
SELECT first_name AS name, last_name AS family FROM people;
```

*The returns from selections are tables itself:*

```sql
SELECT * FROM (SELECT first_name FROM people) AS new_table;
```

**Querying and Subsetting**

```sql
SELECT * FROM people WHERE city='Berlin';
SELECT * FROM people WHERE first_name like 'U%';
SELECT * FROM people WHERE zip_code > 30000::str;
SELECT * FROM people WHERE zip_code > CAST(30000 AS VARCHAR);
SELECT * FROM people ORDER BY zip_code, first_name;
SELECT * FROM people ORDER BY zip_code DESC, first_name ASC;
SELECT DISTINCT city FROM people;
SELECT * FROM people LIMIT 2;
SELECT * FROM people LIMIT 2 OFFSET 2;
```

**Aggregating**

```sql
SELECT COUNT(*) FROM people;
SELECT city, count(*) AS count FROM people GROUP BY city;
SELECT MIN(first_name) FROM people;
```


**"Atomic" change to the database INSERT, DELETE**

```sql
DELETE FROM people;
```

Whoopsie, everything gone!

```sql
DELETE FROM people WHERE first_name like 'Erika';
```

```sql
INSERT INTO people (first_name, last_name, street, city, state, zip_code) 
    VALUES ('Erika', 'Mustermann', '2030 Main Street', 'Berlin', 'OH', '45000');
```

or (careful)

```sql
INSERT INTO people 
    VALUES (20, 'Erika', 'Mustermann', '2030 Main Street', 'Berlin', 'OH', '45000');
```

and

In the last case it must exactly match the schema, but you can actually insert entire tables. 
Guess what this hellish command will do?

```sql
INSERT INTO people SELECT id + 30, last_name, first_name, street, city, state, zip_code FROM people;
```

And last but not least update:

```sql
UPDATE people SET last_name='Musterfrau' WHERE first_name='Erika';
```

To remove all records from a table (without affecting the schema):

```sql
TRUNCATE people;
```

**Now the real thing: Relations, constraints, joins**

**Constraints**

We already created a primary key constraint in the example above which is a combination of a UNIQUE and a NOT NULL constraint. And of course you can create a custom constraint. In the following I will demonstrate one of the most important constraints, FOREIGN KEY constraints. 

A foreign key constraints basically says that a value will not be accepted in a column unless it is represented in another table. 

Let's just create a table of states, I already prepared an sql file called states.sql. 

Load with 

```sh
sudo -u postgres psql addresses -f states.sql
```

Now we can add a constraint to the state field of peoples that allows only for abbreviations that appear in the states table:

```sql
ALTER TABLE people 
    ADD FOREIGN KEY(state) REFERENCES states(abbr); 
```

Consecutively 

```sql
INSERT INTO people 
   VALUES (66, 'Hiller', 'Frank', '2030 Main Street', 'Hannover', 'XT', '55555');
``` 

will fail with 

```
ERROR: insert or update on table "people" violates foreign key constraint "people_state_fkey"
SQL state: 23503
Detail: Key (state)=(XT) is not present in table "states".
```

If you try to truncate a table that provides foreign keys it will fail too. Try:

```sql
   TRUNCATE states;
   --- BUT
   TRUNCATE states CASCADE;
```

Later will truncate all related tables too.



**Joins**

```sql
SELECT first_name, last_name, street, city, nam AS state 
    FROM people JOIN states ON state=abbr;
```

or more verbose (might be necessary if both tables have columns with the same name:

```sql
SELECT a.first_name, a.last_name, a.street, a.city, b.nam AS state 
     FROM people AS a 
     JOIN states AS b ON state=abbr;
```

The example shows a one-to-one relationship, for one-to-many see INNER JOIN, OUTER JOIN, LEFT JOIN and RIGHT JOIN;


**Normalization**

Run normalize.sql

```sql 
BEGIN;
	ALTER TABLE people DROP COLUMN IF EXISTS state_id;
	ALTER TABLE people ADD COLUMN state_id integer; 
	UPDATE people AS b SET state_id = a.id 
		FROM states AS a
		WHERE b.state = a.abbr;
	ALTER TABLE people ADD FOREIGN KEY(state_id) REFERENCES states;
	ALTER TABLE people DROP state;
COMMIT;
```

**Create Views for query simplification**

```sql
DROP VIEW IF EXISTS people2;
CREATE VIEW people2 AS 
    SELECT first_name, last_name, city, nam AS state 
        FROM people AS a JOIN states AS b ON     
        a.state_id=b.id;
SELECT * FROM people2;
```

Talk about INDEXING, VACUUMING, ANALYZING, QUERY ANALYSIS

***How to access from scripting languages***

Example python

```python
import psycopg2

con = None

try:
    con = psycopg2.connect(database='addresses', user='dbuser', password='unsicher')
    cur = con.cursor()
    cur.execute('SELECT * FROM people2')
    print cur.fetchall()
except psycopg2.DatabaseError, e:
    print 'Error %s' % e
```

Beware of SQL injection, http://hackaday.com/2014/04/04/sql-injection-fools-speed-traps-and-clears-your-record/, of course this is somewhat a joke. Clean at least semicolons out of your data, use functions and SQL templates that make your data safe, consider ORMs (Object Relational Mappers, like Django ORM or SQL Alchemy).

**Optimization**

* Give postgresql more resources:
See https://wiki.postgresql.org/wiki/Tuning_Your_PostgreSQL_Server
Restart database server after changing pg_hba.conf and postgresql.conf. 
On the command line:
```
sudo service postgresql restart
```

* Maintain database regularly:
```sql
VACUUM people;
ANALYZE people;
```

* Indexing (it should not be such a small footnote!!!)
```sql
CREATE INDEX states_index ON people (state_id);
```
Please read up on indexing!!!

* Query analyzer
```sql
EXPLAIN ANALYZE VERBOSE (
   SELECT first_name, nam AS state 
       FROM people AS a 
       JOIN states as b on a.state_id=b.id
);
```

***The modern way - ORMs***

***Schemas***

Create Schema

```sql
DROP SCHEMA IF EXISTS geostuff;
CREATE SCHEMA geostuff AUTHORIZATION dbuser;
```

**Getting Geodata**

* States http://www2.census.gov/geo/tiger/GENZ2013/cb_2013_us_state_500k.zip

* Please unzip the file in your working directory.

**Preparing the database for geospatial data - Installing the PostGIS extension**

Postgis needs to be installed on the system (above we choose packages that were already bundled with Postgis).

```sql
CREATE EXTENSION postgis;
```

**Import some geo data (ESRI shapefile)**

* http://www.bostongis.com/pgsql2shp_shp2pgsql_quickguide.bqg
* First check coordinate system we are having unprojected NAD83
* Find EPSG code here http://spatialreference.org/ref/epsg/4269/


FROM COMMAND LINE:

```
shp2pgsql -s 4269 cb_2013_us_state_500k.shp geostuff.states | psql -U dbuser -d addresses
```

* A good way to look at and evaluate the result is [QGIS] (http://www.qgis.org/en/site/). It allows direct connections to your Postgresql installation.

Creating geometries see http://postgis.net/docs/using_postgis_dbmanagement.html

```sql
BEGIN;
   -- CREATE SOME POINT LOCATIONS
   DROP TABLE IF EXISTS geostuff.locations;
   DROP SEQUENCE IF EXISTS geostuff.locations_id;
   CREATE SEQUENCE geostuff.locations_id START 1; 
   CREATE TABLE geostuff.locations (
    id integer PRIMARY KEY DEFAULT nextval('geostuff.locations_id'),
    name varchar(30),
    geom geometry(POINT, 4326));
   ALTER TABLE geostuff.locations OWNER TO dbuser;
   INSERT INTO geostuff.locations(name, geom) VALUES ('Sacramento',  ST_PointFromText('POINT(-121.468889 38.555555)', 4326));
   -- it is x y which is lon lat (and not the other way around)
   INSERT INTO geostuff.locations(name, geom) VALUES ('Berlin',  ST_PointFromText('POINT(-81.794444 40.561111)', 4326)); 
   INSERT INTO geostuff.locations(name, geom) VALUES ('Dresden',  ST_PointFromText('POINT(-82.0131 40.1214)', 4326)); 
   INSERT INTO geostuff.locations(name, geom) VALUES ('Berlin',  ST_PointFromText('POINT(-72.7725 41.613889)', 4326)); 
COMMIT;
SELECT name FROM geostuff.states WHERE ST_INTERSECTS(geom, ST_TRANSFORM((SELECT geom FROM geostuff.locations WHERE name like 'Sacramento'), 4269));

```

**Spatial Joins**

```sql
SELECT a.name, b.name FROM geostuff.locations AS a 
    JOIN geostuff.states AS b 
	ON ST_Intersects(b.geom, ST_Transform(a.geom, 4269));
```

Now we are adding a city outside the US (which does not have a state associated with it). Plus, demonstrating a few things on the side (GeoJSON import and SRID assignment which is different from transform).

```sql
DELETE FROM geostuff.locations WHERE name like 'Canberr%';
INSERT INTO geostuff.locations (name, geom) 
    VALUES ('Canberra', 
            ST_SetSRID(ST_GeomFromGeoJSON(
		'{"type": "Point", "coordinates": [149.124417, -35.3075]}'),
		4326));
SELECT name, ST_AsGeoJSON(geom) as geojson FROM geostuff.locations;
```

Now we run the example above again. Compare the effect of the following queries:

```sql
-- this one is identical with just JOIN
SELECT a.name, b.name FROM geostuff.locations AS a 
    INNER JOIN geostuff.states AS b 
	ON ST_Intersects(b.geom, ST_Transform(a.geom, 4269));
```

```sql 
-- this one is identical with LEFT OUTER JOIN
SELECT a.name, b.name FROM geostuff.locations AS a 
    LEFT JOIN geostuff.states AS b 
	ON ST_Intersects(b.geom, ST_Transform(a.geom, 4269));
```

```sql 
-- this one is identical with RIGHT OUTER JOIN
SELECT a.name, b.name FROM geostuff.locations AS a 
    RIGHT JOIN geostuff.states AS b 
	ON ST_Intersects(b.geom, ST_Transform(a.geom, 4269));
```

**Taking it up a notch: Triple Join**

```sql
SELECT a.first_name, a.last_name, a.city, c.state FROM people AS a LEFT JOIN (SELECT aa.name AS city, bb.name AS state 
	FROM geostuff.locations AS aa
	JOIN geostuff.states AS bb
	ON ST_INTERSECTS(aa.geom, ST_TRANSFORM(bb.geom, 4326))) as c
	    ON a.city = c.city;
```

* Be aware of the problem that occurs from ambiguous joins (by name) here: records with all combinations get created.

**Some geospatial analysis**

* The number of geospatial analysis and type conversion functions is extreme. PostGIS has also raster support. Well Create extension created about 1000 functions. You have to consult the documentation. But we start with some simple tasks.

*1. Distance between Sacramento and Berlin, OH:*

* Reproject in a equidistant coordinate system, well the one I picked actually isn't.

```sql
SELECT ST_Distance(
   ST_Transform((SELECT geom FROM geostuff.locations WHERE name like 'Sacramento'), 2163),
   ST_Transform((SELECT geom FROM geostuff.locations WHERE name like 'Berlin' LIMIT 1), 2163))/1609 
   AS distance_in_miles;
```

*2. Uniting California and Nevada*

```sql
BEGIN;
    DROP TABLE IF EXISTS geostuff.regions;
    DROP SEQUENCE IF EXISTS geostuff.regions_id;
    CREATE SEQUENCE geostuff.regions_id START 1;
    CREATE TABLE geostuff.regions (
	id integer PRIMARY KEY DEFAULT nextval('geostuff.regions_id'),
	name varchar(30),
	geom geometry('Multipolygon', 4326)
    );
    ALTER TABLE geostuff.regions OWNER TO dbuser;
    INSERT INTO geostuff.regions (name, geom) VALUES (
	'CALIVADA',
	(SELECT ST_UNION(ST_TRANSFORM(geom, 4326)) FROM geostuff.states WHERE name IN ('Nevada', 'California'))
    );
COMMIT;
```
