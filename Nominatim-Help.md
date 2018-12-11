### Welcome to the Nominatim wiki!

Install Maps tools
```
apt-get install osmctools
```

Missing Nominatim setup commands:

The creation of root user in Postgres:

```
sudo -u postgres createuser -s root
```

Accessing Postgres

```
psql
```

Exit postgress
```
\q
```

Delete database if already exists.
```

export USERNAME=nominatim
export USERHOME=/srv/nominatim
sudo service apache2 stop
sudo service postgresql restart
sudo -u postgres psql
postgres=# drop database nominatim;
/q
```
Create maps
```
cd /srv/nominatim/Nominatim-3.2.0/data
sudo wget https://download.geofabrik.de/north-america/us-west-latest.osm.pbf
sudo wget https://download.geofabrik.de/north-america/us-south-latest.osm.pbf
sudo wget https://download.geofabrik.de/north-america/us-midwest-latest.osm.pbf
sudo wget https://download.geofabrik.de/north-america/us-northeast-latest.osm.pbf
```
Initial import of the data
To execute importing command you must change the directory to the build directory
```
cd /srv/nominatim/Nominatim-3.2.0/build
sudo ./utils/setup.php --osm-file mexico-latest.osm.pbf --all 
```

Modify nominatim permisions.
```
sudo -u postgres psql nominatim
GRANT usage ON SCHEMA public TO "www-data";
GRANT SELECT ON ALL TABLES IN SCHEMA public TO "www-data";
```