## Nominatim

### Create user
```
sudo adduser wsgi
sudo usermod -aG sudo wsgi
```
### Installing the Required Software
These instructions expect that you have a freshly installed Ubuntu 18.04.
Make sure all packages are are up-to-date by running:
Log with the new user
```
sudo apt-get update -qq
```
Now you can install all packages needed for Nominatim:
```
sudo apt-get install -y build-essential cmake g++ libboost-dev libboost-system-dev \
                        libboost-filesystem-dev libexpat1-dev zlib1g-dev libxml2-dev\
                        libbz2-dev libpq-dev libproj-dev \
                        postgresql-server-dev-10 postgresql-10-postgis-2.4 \
                        postgresql-contrib-10 \
                        apache2 php php-pgsql libapache2-mod-php php-pear php-db \
                        php-intl git
```
### Creating Dedicated User Accounts
```
sudo useradd -d /srv/nominatim -s /bin/bash -m nominatim
```
To be able to copy and paste instructions from this manual, export user name and home directory now like this:
```
export USERNAME=nominatim
export USERHOME=/srv/nominatim
```
Make sure that system servers can read from the home directory:
```
sudo chmod a+x $USERHOME
```
### PostgreSQL tuning
```
sudo vim /etc/postgresql/10/main/postgresql.conf 
```
Modify for 4 Gb in Memory
```
shared_buffers = 500MB
maintenance_work_mem = 2500MB
work_mem = 12MB
effective_cache_size = 4GB
synchronous_commit = off
checkpoint_timeout = 2min
checkpoint_completion_target = 0.6
```
Modify for 8 Gb in Memory
```
shared_buffers = 1GB
maintenance_work_mem = 5000MB
work_mem = 24MB
effective_cache_size = 8GB
synchronous_commit = off
checkpoint_timeout = 4min
checkpoint_completion_target = 0.7
```
Modify for 16 Gb in Memory. (This one was used)
```
shared_buffers = 1GB
maintenance_work_mem = 5GB
work_mem = 25MB
effective_cache_size = 12GB
synchronous_commit = off
checkpoint_timeout = 5min
checkpoint_completion_target = 0.7
```
Restart the postgresql service after updating this config file.
```
sudo systemctl restart postgresql
```
Check Postgres (if tune was right)

```
sudo -u postgres psql
```

To Exit postgress
```
\q
```
Postgress commands
```
\l
\c nominatim
\dt
```
Finally, we need to add two postgres users: one for the user that does the import and another for the webserver which should access the database for reading only:
```
sudo -u postgres createuser -s $USERNAME
sudo -u postgres createuser www-data
```
Setting up the Apache Webserver
You need to create an alias to the website directory in your apache configuration. Add a separate nominatim configuration to your webserver:
# Warning check if the directory is : /srv/nominatim/Nominatim-3.2.0

```
sudo tee /etc/apache2/sites-available/nominatim.conf << EOFAPACHECONF
<Directory "/srv/nominatim/Nominatim-3.2.0/build/website">
  Options FollowSymLinks MultiViews
  AddType text/html   .php
  DirectoryIndex search.php
  Require all granted
</Directory>

Alias /nominatim /srv/nominatim/Nominatim-3.2.0/build/website
EOFAPACHECONF
```
Restarting Apache
```
sudo a2ensite nominatim
sudo service apache2 reload
```
### Installing Nominatim
Building and Configuration
Get the source code for the release and change into the source directory
**Delete database if already exists.**
Commands to delete nominatim database if already exists
```
export USERNAME=nominatim
export USERHOME=/srv/nominatim
sudo service apache2 stop
sudo service postgresql restart
sudo -u postgres psql
postgres=# drop database nominatim;
/q
```
### Installing Nominatim
Get the source code for the release and change into the source directory
```
cd $USERHOME
sudo wget https://nominatim.org/release/Nominatim-3.2.0.tar.bz2
sudo tar xf Nominatim-3.2.0.tar.bz2
cd Nominatim-3.2.0/
```
The code must be built in a separate directory. Create this directory, then configure and build Nominatim in there:
```
sudo mkdir build
cd build
sudo cmake ..
sudo make
```
You need to create a minimal configuration file that tells nominatim where it is located on the webserver:
```
sudo tee settings/local.php << EOF
<?php
 @define('CONST_Website_BaseURL', '/nominatim/');
EOF
```
At this point Nominatim is installed, but first you need download the databases in order to use it.

Nominatim will be acessed at http://localhost/nominatim


### Download only mexico
```
cd /srv/nominatim/Nominatim-3.2.0/build 
sudo wget https://download.geofabrik.de/north-america/mexico-latest.osm.pbf
sudo chmod 777 mexico-latest.osm.pbf
```

### Alternative !!! no is necessary if you did the step above
### Download Mexico and USA maps
```
sudo apt-get install osmctools
sudo mkdir /srv/nominatim/Nominatim-3.2.0/merge
cd /srv/nominatim/Nominatim-3.2.0/merge
sudo wget https://download.geofabrik.de/north-america/mexico-latest.osm.pbf
sudo wget https://download.geofabrik.de/north-america/us-west-latest.osm.pbf
sudo wget https://download.geofabrik.de/north-america/us-south-latest.osm.pbf
sudo wget https://download.geofabrik.de/north-america/us-midwest-latest.osm.pbf
sudo wget https://download.geofabrik.de/north-america/us-northeast-latest.osm.pbf

sudo osmconvert mexico-latest.osm.pbf -o=mexico.o5m
sudo osmconvert us-west-latest.osm.pbf -o=west.o5m
sudo osmconvert us-south-latest.osm.pbf -o=south.o5m
sudo osmconvert us-midwest-latest.osm.pbf -o=midwest.o5m
sudo osmconvert us-northeast-latest.osm.pbf -o=northeast.o5m

sudo osmconvert mexico.o5m west.o5m south.o5m midwest.o5m northeast.o5m -o=us-mexico.o5m

sudo osmconvert us-mexico.o5m -o=us-mexico.osm.pbf
sudo chmod 777 us-mexico.osm.pbf 
sudo cp us-mexico.osm.pbf ../build/.
rm *
```


Create root account for import
```
sudo -u postgres createuser -s root
```
Initial import of the data
To execute importing command you must change the directory to the build directory
```
sudo su nominatim
cd /srv/nominatim/Nominatim-3.2.0/build 

Only Mexico
8 Gigs in memory
./utils/setup.php --osm-file ./mexico-latest.osm.pbf --all --osm2pgsql-cache 5000 2>&1 | tee ~/setup.log
16 gigs in memory
./utils/setup.php --osm-file ./mexico-latest.osm.pbf --all --osm2pgsql-cache 14000 2>&1 | tee ~/setup.log


8 Gigs in memory
./utils/setup.php --osm-file ./us-mexico.osm.pbf --all --osm2pgsql-cache 5000 2>&1 | tee ~/setup.log
16 gigs in memory
./utils/setup.php --osm-file ./us-mexico.osm.pbf --all --osm2pgsql-cache 14000 2>&1 | tee ~/setup.log


```

Modify nominatim permisions.
```
sudo -u postgres psql nominatim
GRANT usage ON SCHEMA public TO "www-data";
GRANT SELECT ON ALL TABLES IN SCHEMA public TO "www-data";

```
Enabling service
```
sudo systemctl restart apache2
```

### Installing with NGINX and Removing APACHE
```
sudo service apache2 stop
```
Installing NGINX and php-fpm
```
sudo apt-get install nginx
sudo apt-get install php-fpm
```
edit :

sudo vim /etc/php/7.2/fpm/pool.d/www.conf
```
; Comment out the tcp listener and add the unix socket
;listen = 127.0.0.1:9000
listen = /run/php/php7.2-fpm.sock

; Ensure that the daemon runs as the correct user
listen.owner = www-data
listen.group = www-data
listen.mode = 0666

user = www-data
group = www-data

listen = /run/php/php7.2-fpm.sock

pm = dynamic

pm.max_children = 1764

pm.start_servers = 32

pm.min_spare_servers = 16 

pm.max_spare_servers = 32

pm.max_requests = 500
```
Edit
```
sudo vim /etc/nginx/sites-available/default
```
Replace with:
```
server {
    listen 80;
    listen [::]:80;
    root  /srv/nominatim/Nominatim-3.2.0/build/website;
    index  search.php index.php index.html index.htm;
    server_name  dwim.mx geo.dwim.mx;

     client_max_body_size 100M;

     location ~ /config/ {
       deny all;
     }

    location / {
        try_files $uri $uri/ /index.php?$args;
    }
    location ~ [^/]\.php(/|$) {
        fastcgi_split_path_info ^(.+?\.php)(/.*)$;
        if (!-f $document_root$fastcgi_script_name) {
            return 404;
        }
       fastcgi_pass unix:/run/php/php7.2-fpm.sock;
       fastcgi_index search.php;
       include fastcgi.conf;
    }
}
```
Activate site for NGINX
```
sudo ln -s /etc/nginx/sites-available/default /etc/nginx/sites-enabled/
```
Edit /etc/php/7.2/fpm/php.ini
Replace with 
```
file_uploads = On
allow_url_fopen = On
memory_limit = 256M
upload_max_filesize = 100M
cgi.fix_pathinfo = 0
max_execution_time = 360
```
Restart Services
```
sudo service php7.2-fpm restart
sudo service nginx restart
```
the website should now be available at  http://localhost/.

### Install Monit (to monitor service)
```
sudo apt update
sudo apt install monit
```
### Create nginx monitor
```
sudo vim /etc/monit/conf.d/nginx
```
### Insert the following:
```
check process nginx with pidfile /run/nginx.pid
    start program = "/usr/sbin/service start nginx" with timeout 30 seconds
    stop program  = "/usr/sbin/service stop nginx"
    if cpu usage > 80% for 5 cycles then alert
    if memory usage > 70% for 5 cycles then alert
    if failed port 80 protocol http then restart
    if failed port 80 protocol http then alert
    if 5 restarts within 10 cycles then timeout                                                
```
### Create php7.2 Monitor
```
sudo vim /etc/monit/conf.d/php7-fpm
```
### Insert the following:
```
check process php7-fpm with pidfile /run/php/php7.2-fpm.pid
    start program = "/usr/sbin/service php7.2-fpm start" with timeout 30 seconds
    stop program  = "/usr/sbin/service php7.2-fpm stop"
    if cpu usage > 80% for 5 cycles then alert
    if memory usage > 70% for 5 cycles then alert
    if failed unixsocket /run/php/php7.2-fpm.sock then restart
    if failed unixsocket /run/php/php7.2-fpm.sock then alert
```
### Check Syntax
```
sudo monit -t
```
### Enable Monit monitoring at http://<ip>:2812
```
sudo vim /etc/monitrc
```
### Insert The following
```
set httpd port 2812 address 0.0.0.0
allow 0.0.0.0/0.0.0.0
allow admin:"GPS"

set mailserver smtp.gmail.com port 587
     username "ncargo3@gmail.com" password "GPS"
     using tlsv1
     with timeout 30 seconds

set alert test@dwim.mx
```
### Reload Monit and Restart
```
sudo service monit reload
sudo service monit restart
```
### Editing content of main page
```
sudo vim ./Nominatim-3.2.0/lib/template/includes/introduction.php
sudo vim ./Nominatim-3.2.0/lib/template/includes/html-top-navigation.php
```
### Editing nginx:

Open your nginx.conf file located in /etc/nginx directory.
Add this below piece of code under http { section:
```
client_header_timeout 3000;
client_body_timeout 3000;
fastcgi_read_timeout 3000;
client_max_body_size 32m;
fastcgi_buffers 8 128k;
fastcgi_buffer_size 128k;
```

### Setting up pool [www] parameters
go to:
```
sudo vim /etc/php/7.2/fpm/pool.d/www.conf
```
Original Values:
```
pm.max_children = 5
pm.start_servers = 2
pm.min_spare_servers = 1
pm.max_spare_servers = 3
```
Change to:
```
pm.max_children = 200
pm.start_servers = 10
pm.min_spare_servers = 5
pm.max_spare_servers = 32
```
With a 8 core server:
```
pm.max_children = 1764
pm.start_servers = 32
pm.min_spare_servers = 16
pm.max_spare_servers = 32
```
Remove AWS SSM Agent
```
sudo snap remove amazon-ssm-agent
```
CPU Usage
```
top -bn 1 |grep "Cpu(s)" | awk '{print "user: " $2+$6 "% syst: " $4+$12+$14+$16 "% wait: " $10 "% idle: "$8"%   Total: " $2+$4+$6+$8+$10+$12+$14+$16 "%"}'
```

### Updates
There are many different possibilities to update your Nominatim database. The following section describes how to keep it up-to-date with Pyosmium
```
cd /srv/nominatim/Nominatim-3.2.0/build
pip install --user osmium
```
Nominatim needs a tool called pyosmium-get-updates, which comes with Pyosmium. You need to tell Nominatim where to find it. Add the following line to your settings/local.php:
```
sudo vim settings/local.php
```
Add the following
```
@define('CONST_Pyosmium_Binary', '/home/wsgi/.local/bin/pyosmium-get-changes');
// base URL of the replication service
@define('CONST_Replication_Url', 'http://download.geofabrik.de/north-america/mexico-updates');
// How often upstream publishes diffs
@define('CONST_Replication_Update_Interval', '86400');
// How long to sleep if no update found yet
@define('CONST_Replication_Recheck_Interval', '900');
```
To set up the update process now run the following command:
```
sudo ./utils/update.php --init-updates
```

The following command will keep your database constantly up to date:
```
sudo ./utils/update.php --import-osmosis-all
```


### Install go lang server to request private key

Edit the file:
```
sudo vim /etc/nginx/sites-available/default
```
Change to port 8080 instead 80 in every instance

And exectute
```
sudo service php7.2-fpm restart
sudo service nginx restart
```

Install go version go1.12 linux/amd64
```
sudo apt-get update
sudo apt-get -y upgrade

cd /tmp
wget https://dl.google.com/go/go1.12.linux-amd64.tar.gz
sudo tar -xvf go1.12.linux-amd64.tar.gz
sudo mv go /usr/local
```
Edit .basrc
```
export GOROOT=/usr/local/go
export GOPATH=$HOME/Developer/GoglandProjects
export PATH=$PATH:/usr/local/go/bin
```
Install webserver in go
```
cd 
mkdir Developer
cd Developer
mkdir GoglandProjects
cd GoglandProjects
git clone https://Jordua33@bitbucket.org/dudewhereismycode/geocoder.go.git
sudo mv geocoder.go.git webserver
cd webserver
go build
sudo ./webserver

```
Install new webserver
```
cd /srv/nominatim/Nominatim-3.2.0/build
sudo mv website/ oldwebsite
sudo git clone https://Jordua33@bitbucket.org/dudewhereismycode/geocoder.html.git
sudo mv geocoder.html/ website
```
Disable Apache
```
sudo update-rc.d apache2 disable
```
The new webserver will be available at:
```
http://localhost:8080/
```

Install Supervisor
install
```
sudo apt-get install supervisor
supervisorctl start
```
Config /etc/supervisor/conf.d
vim webserver.conf
```
[supervisord]
logfile=webserver.log
loglevel=debug
nodaemon=true

[program:webserver]
command=/home/wsgi/Developer/GoglandProjects/webserver/webserver
directory=/home/wsgi/Developer/GoglandProjects/webserver
autostart=true
autorestart=true
startretries=130
```
