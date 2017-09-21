# Install
## Water Network Toolbox 

1. add user groups to postgres

    ```
    -- Create group roles
    CREATE ROLE uwasa_update;
    CREATE ROLE uwasa_view;
    CREATE ROLE uwasa_codelist;
    ```

2. add user and assign it to group

    ```
    CREATE ROLE a_user LOGIN PASSWORD 'password';
    GRANT uwasa_update, uwasa_codelist TO a_user;
    ```
3. run this to setup the DB

    ```
    psql -U postgres -c "create database template_postgis;"
    psql -U postgres -d template_postgis -c "create extension postgis;"
    psql -U postgres -d template_postgis -c "create extension pgrouting;"
    psql -U postgres -c UPDATE pg_database SET datistemplate = true WHERE datname = 'template_postgis';
    psql -U postgres -c REVOKE CREATE ON SCHEMA public FROM public;
    psql -U postgres -c CREATE ROLE geodb_admin LOGIN ENCRYPTED PASSWORD 'md5f52a831a5bca02dda0bba3fca1c3e5f7' NOSUPERUSER INHERIT NOCREATEDB NOCREATEROLE NOREPLICATION; # password is 'wnt'
    psql -U postgres -c ALTER USER geodb_admin CREATEDB;
    psql -U geodb_admin -d agricon -c "CREATE DATABASE wnt_demo TEMPLATE=template_postgis;"
    ```