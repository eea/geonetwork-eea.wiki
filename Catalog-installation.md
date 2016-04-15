* Catalog are created on every commit by http://ci.titellus.net/job/GeoNetwork-eea/
* Download WAR files from http://files.titellus.net/geonetwork/eea/

```
export CATALOG_DIR=/home/paul/deliveries
cd $CATALOG_DIR

TODAY_DATE=$(date +%Y%m%d)
mkdir $TODAY_DATE
cd $TODAY_DATE

wget http://files.titellus.net/geonetwork/eea/eea-catalogues.tar.gz
tar zxf eea-catalogues.tar.gz


# Backup databases

dblist="sdi_internal sdi_public"
for db in dblist; do
  pg_dump -h localhost -p 5432 -U catalogue -f $db -F t -v --inserts  $db
done;


# Migrate database if needed

wget https://github.com/eea/geonetwork-eea/blob/eea-develop/web/src/main/webapp/WEB-INF/classes/setup/sql-eea/db-migrate-201604.sql
for db in dblist; do
  psql -h localhost -p 5432 -U catalogue -f db-migrate-201604.sql $db
done;


# Stop tomcat

service tomcat

# Update WAR

# Start tomcat


```