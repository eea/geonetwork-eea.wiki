* Backup db
* Database SQL migration (see https://github.com/eea/geonetwork-eea/blob/eea-3.4.3/web/src/main/webapp/WEB-INF/classes/setup/sql-eea/db-migrate-201805.sql and for the editor an extra one https://github.com/eea/geonetwork-eea/blob/eea-3.4.3/web/src/main/webapp/WEB-INF/classes/setup/sql-eea/db-migrate-201805-editor.sql)
* WAR update
* Startup the application
    - Thesaurus manual update (new INSPIRE theme thesaurus from the Registry)
    - (if updating an old WAR) Clear JS&CSS cache from the admin http://localhost:8080/geonetwork/srv/eng/admin.console#/tools

* Run records migration (TODO more instruction to add) https://github.com/eea/geonetwork-eea/blob/eea-3.4.3/schemas/iso19139/src/main/plugin/iso19139/process/eea-migrate-201711.xsl