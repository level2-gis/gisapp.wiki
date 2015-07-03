_Written using Ubuntu server 14.04 LTS._

### 1. Get the code
Download latest version - [gisapp.zip](https://github.com/uprel/gisapp/archive/master.zip) and move the contents of folder gisapp-master to `/var/www/html/gisapp/` (create necessary folders manually) or use GIT:

```
cd /var/www/html/
git clone https://github.com/uprel/gisapp.git
```

At the end you need such file structure:
```
/var/www/html/gisapp/:
- admin
- client
- _scripts
- index.php
- README.md
```
_If you are using other setup folder make appropriate changes._

### 2. Apache configuration
Add following to your Apache configuration file for site hosting gisapp (look in `/etc/apache2/sites-enabled`). 

Adjust this part with location where you store QGIS projects and configuration files:
`/home/user/GIS/projects/`

```
<Directory /var/www/html/gisapp/_scripts/>
   Order Deny,allow
   Deny from all
</Directory>

RewriteEngine On
RewriteRule ^/wms/(.+)$ /cgi-bin/qgis_mapserv.fcgi?map=/home/user/GIS/projects/$1.qgs [QSA,PT]
RewriteRule ^/gisapp/([^\.]+)$ /gisapp/index.php [PT]
```
This should be inside `<VirtualHost>` tag. You have to reload Apache service to enable this changes.

`sudo service apache2 reload`


### 3. User for accessing database
First it is recommended that you are using different user for working with database instead of default postgres. If you have to create new PGSQL user, open terminal:

```
sudo su - postgres

createuser -d -E -i -l -P -r -s newuser
```

Be sure to change `newuser` to desired username

Enter new password when prompted

Log out as postgres user

`exit`

### 4. Create database
Log in to psql, create new database and run setup script. Database name used in this setup is `gisapp`. Change `newuser` to your PGSQL user.

```
sudo -u postgres psql

CREATE DATABASE gisapp WITH OWNER = newuser ENCODING = 'UTF8';

\connect gisapp

\i /var/www/html/gisapp/_scripts/001_setup.sql
```

Just a simple test to see if everything is OK. Type:

`SELECT name FROM layers;`

You should get this output:

```
gisapp=# SELECT name FROM layers;
     name     
--------------
 google_map
 google_sat
 mapquest_map
(3 rows)
```
### 5. Settings.php

Copy `/var/www/html/gisapp/admin/settings_template.php` to `settings.php`

Open `settings.php` and insert correct values for database, user and project location:

```
//database connection
define('DB_CONN_STRING','pgsql:host=localhost;port=5432;dbname=gisapp');

//db user
define('DB_USER','username');
define('DB_PWD','password');

//project location
define('PROJECT_PATH','/home/user/GIS/projects/');
```
### 6. Test

You have now finished basic setup. If you navigate your browser to [http://localhost/gisapp/test](http://localhost/gisapp/test) and try to login as test, test you will receive **User doesn't exist** error.

Now you can continue with adding new users and projects to complete the setup.