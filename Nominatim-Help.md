### Welcome to the Nominatim wiki!


Missing Nominatim setup commands:

The creation of root user in Postgres:

```
sudo -u postgres createuser -s root
```

Accessing Postgres

```
psql
```

Creating Database
```
create database nominatim;
```

Dropping Database:
```
drop database nominatim;
```

Exit postgress
```
\q
```

Update maps:
```

export USERNAME=nominatim
export USERHOME=/srv/nominatim
sudo service apache2 stop
sudo service postgresql restart
sudo -u postgres psql
postgres=# drop database nominatin;
postgres=# create database nominatim;```


```
Modify nominatim permisions.
```
sudo -u postgres psql nominatim
GRANT usage ON SCHEMA public TO "www-data";
GRANT SELECT ON ALL TABLES IN SCHEMA public TO "www-data";
```



Initial import of the data
To execute importing command you must change the directory to the build directory
```
cd /srv/nominatim/Nominatim-3.2.0/build
sudo ./utils/setup.php --osm-file mexico-latest.osm.pbf --all --osm2pgsql-cache 512
```