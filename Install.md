# Install Water Network Toolbox
### Prerequesites 
##### Databases
  + PostgreSQL (for technical data) with the following extensions:
    - PostGIS (supporting geographic objects) 
    - PgRouting (providing geospatial routing functionality)
    - mysql_fdw (handling access to remote objects from MySQL database)
  + MySQL (for remote customer data)

##### Python 2.7 and the following modules:
  + SQLAlchemy
  + GeoAlchemy 2

### Preparing the databases
##### PostgreSQL

1. Create core and group roles

    ```
    CREATE ROLE geodb_admin CREATEROLE CREATEDB LOGIN password 'xxxxxxxx';
    CREATE ROLE uwasa_update;
    CREATE ROLE uwasa_view;
    CREATE ROLE uwasa_codelist;
    ```

2. Add user and assign it to group

    ```
    CREATE ROLE a_user LOGIN PASSWORD 'password';
    GRANT uwasa_update, uwasa_codelist TO a_user;
    ```
3. Create database template

    ```
    psql -U postgres -c "create database template_postgis;"
    psql -U postgres -d template_postgis -c "create extension postgis;"
    psql -U postgres -d template_postgis -c "create extension pgrouting;"
    psql -U postgres -d template_postgis -c "create extension mysql_fdw;"
    psql -U postgres -c "UPDATE pg_database SET datistemplate = true WHERE datname = 'template_postgis';"
    psql -U postgres -c "REVOKE CREATE ON SCHEMA public FROM public;"
    psql -U postgres -c "GRANT USAGE ON mysql_fdw TO geodb_admin;"
    ```

4. As role "geodb_admin" create any new database as copy of the template database

    ```
    psql -U geodb_admin -c "CREATE DATABASE wnt_demo TEMPLATE=template_postgis;"
    ```
5. Adjust the script "mysql_fdw.sql". You will have to change the database name in the first line (the one setting the SEARCH_PATH). You will also have to change the settings for the foreign server and the user mapping according to the connection parameters for your MySQL database. After adjustments run the script as role geodb_admin.

    ```
    psql -U geodb_admin -d wnt_demo -f mysql_fdw.sql;
    ```
6. Restore the remaining schemas (codelist, core, settings, topology, useful_views) from the backup file "wnt_demo_schemas.backup".

    ```
    pg_restore -U geodb_admin -d wnt_demo wnt_demo_schemas.backup
    ```

##### MySQL

Restore the MySQL database "watererp" from the SQL script "watererp.sql".

    mysql -u root -p < watererp.sql

#### Connecting to the PostgreSQL database in QGIS

With a user that is member of either group "uwasa_update" or group "uwasa_view (e.g. the user you created under item 2 in PostgreSQL database preparing) you can connect to PostgreSQL in QGIS and load data.

  

