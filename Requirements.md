### 1. QGIS Server

Assuming that you are running on Apache with mod_fastcgi enabled. If you need, here is a [tutorial about installing QGIS Server](http://hub.qgis.org/projects/quantum-gis/wiki/qgis_server_tutorial).

### 2. PostgreSQL

Database part, with some modifications possible to use also SQLite, but this setup is for PostgreSQL. You will have to work directly with database. You can use pgAdmin3, or phpPgAdmin for that purpose, if either is not possible you will be stuck with SQL queries runnning from pgsql.

### 3. PHP (>5.3.7)

You alse need to have enabled PDO driver pdo_pgsql for PostgreSQL. In your phpinfo output you should have something like this

![](http://level2.si/wordpress/wp-content/uploads/2015/06/Zaslonska-slika-2015-06-29-201552-e1435601820535.png)

If not, you can install it using

`sudo apt-get install php5-pgsql`
