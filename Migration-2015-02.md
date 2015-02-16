## Changes

* New user interface
* Db configuration using JPA & Hibernate
* Not using API service for better HTTPS support (could be activated)


## Db migration

Run the migration script manually before starting the application (See db-migrate-201502.sql).


## Data dir migration

The data directory content changed:
* Add jdbc.properties (loaded from WEB-INF/config-db/eea-jdbc-config.xml)
* Update config.xml (removed db and gui configuration)
* Remove old catalogue-props.xml


## After application startup

### Harvesting

* Recreate harvester configuration from admin interface.
 * Internal harvester
 * filter to apply: anonymizer?protocol=EEA&amp;email=eea.enquiries@eea.europa.eu&amp;thesaurus=EEA


### Virtual CSW

* Create virtual CSW from admin page

```
   <service name="csw-inspire">
        <class name=".services.main.CswDiscoveryDispatcher">
          <param name="filter" value="+inspirerelated:on"/>
        </class>
      </service>
      
      <service name="csw-geoss">
        <class name=".services.main.CswDiscoveryDispatcher">
          <param name="filter" value="+_cat:geodatacore"/>
        </class>
      </service>

```


