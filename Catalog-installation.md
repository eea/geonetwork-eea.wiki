* Catalog are created on every commit by http://ci.titellus.net/job/GeoNetwork-eea/
* Download WAR files from http://files.titellus.net/geonetwork/eea/

```
export CATALOG_DIR=/home/paul/deliveries
cd $CATALOG_DIR

TODAY_DATE=$(date +%Y%m%d)
mkdir $TODAY_DATE
cd $TODAY_DATE

wget http://files.titellus.net/geonetwork/eea/eea-catalogues.tar.gz
tar xvfz eea-catalogues.tar.gz

# Backup database

# Migrate database if needed

# Backup webapps

# Stop tomcat

# Update WAR

# Start tomcat


```