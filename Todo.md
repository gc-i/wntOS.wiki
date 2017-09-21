# Todo / Errors
### issues which occur when using the plugin without prior knowledge (on Ubuntu 16.04) and too little time

* User Login help page needs to be updated: [User login/logout](Userlogin)
* Views page needs to be updated: [Views](Views)

* when restoring from schema_backup `suwasa_schemas.backup`

	```
	pg_restore -U geodb_admin -d wnt_demo ~/Documents/0_git/wntOS/sql/backup/suwasa_schemas.backup 
	Password: 
	LOG:  duration: 0.484 ms  statement: SELECT pg_catalog.pg_is_in_recovery()
	pg_restore: LOG:  duration: 0.071 ms  statement: --
	-- PostgreSQL database dump
	--

	pg_restore: LOG:  duration: 0.022 ms  statement: -- Dumped from database version 9.5.4

	pg_restore: LOG:  duration: 0.014 ms  statement: -- Dumped by pg_dump version 9.5.4

	pg_restore: LOG:  duration: 0.016 ms  statement: 

	pg_restore: LOG:  duration: 0.082 ms  statement: SET statement_timeout = 0;

	pg_restore: LOG:  duration: 0.045 ms  statement: SET lock_timeout = 0;

	pg_restore: LOG:  duration: 0.049 ms  statement: SET client_encoding = 'UTF8';

	pg_restore: LOG:  duration: 0.055 ms  statement: SET standard_conforming_strings = on;

	pg_restore: LOG:  duration: 0.042 ms  statement: SET check_function_bodies = false;

	pg_restore: [archiver (db)] Error while PROCESSING TOC:
	pg_restore: [archiver (db)] Error from TOC entry 309; 1259 81454 VIEW uv_flatrate_connections_and_customers geodb_admin
	pg_restore: [archiver (db)] could not execute query: ERROR:  relation "maxcom.mx_customer" does not exist
	LINE 33:      JOIN maxcom.mx_customer b ON ((a.maxcom_customer = b.id...
	                   ^
	    Command was: CREATE VIEW uv_flatrate_connections_and_customers AS
	 SELECT a.id,
	    a.connection_number,
	    a.control_no,
	    a.plot_no,...
	pg_restore: [archiver (db)] could not execute query: ERROR:  relation "uv_flatrate_connections_and_customers" does not exist
	    Command was: ALTER TABLE uv_flatrate_connections_and_customers OWNER TO geodb_admin;


	pg_restore: [archiver (db)] Error from TOC entry 308; 1259 81449 VIEW uv_meters_and_customers geodb_admin
	pg_restore: [archiver (db)] could not execute query: ERROR:  relation "maxcom.mx_customer" does not exist
	LINE 35:      JOIN maxcom.mx_customer b ON ((a.maxcom_customer = b.id...
	                   ^
	    Command was: CREATE VIEW uv_meters_and_customers AS
	 SELECT a.id,
	    a.meter_number,
	    a.control_no,
	    a.installation_date,
	    a.me...
	pg_restore: [archiver (db)] could not execute query: ERROR:  relation "uv_meters_and_customers" does not exist
	    Command was: ALTER TABLE uv_meters_and_customers OWNER TO geodb_admin;


	pg_restore: [archiver (db)] Error from TOC entry 4537; 0 0 ACL uv_flatrate_connections_and_customers geodb_admin
	pg_restore: [archiver (db)] could not execute query: ERROR:  relation "uv_flatrate_connections_and_customers" does not exist
	    Command was: REVOKE ALL ON TABLE uv_flatrate_connections_and_customers FROM PUBLIC;
	REVOKE ALL ON TABLE uv_flatrate_connections_and_custo...
	pg_restore: [archiver (db)] Error from TOC entry 4546; 0 0 ACL uv_meters_and_customers geodb_admin
	pg_restore: [archiver (db)] could not execute query: ERROR:  relation "uv_meters_and_customers" does not exist
	    Command was: REVOKE ALL ON TABLE uv_meters_and_customers FROM PUBLIC;
	REVOKE ALL ON TABLE uv_meters_and_customers FROM geodb_admin;
	GRANT...
	WARNING: errors ignored on restore: 6
	```

* there is a missing understanding about the key concepts of the plugin. no documentation about what is actually going on.
	* what real-life model is used? 
	* what does NP10 in pressure mean? 
	* why should I load a layer first to enable the plugin? 
	* how do I get started with creating a	new network? 
	* why does a schema restore put data in my DB already?

* when building/updating topology

	```
	(psycopg2.ProgrammingError) function build_topology(numeric) does not exist
	LINE 1: SELECT build_topology(0.01)
	               ^
	HINT:  No function matches the given name and argument types. You might need to add explicit type casts.
	```

* when reversing the flow direction of a pipeline

	```
	(psycopg2.ProgrammingError) relation "co_pipeline_segment" does not exist
	LINE 1: UPDATE co_pipeline_segment SET geometry = ST_Reverse(geometr...
	               ^
	```

* order of networks seems to be strange

[[https://i.imgur.com/kvfqLeL.png|alt="order of networks"]]

* adding maintenance does not work

	```
	(psycopg2.ProgrammingError) relation "co_maintenance_id_seq" does not exist
	LINE 1: ...d_by, asset_type, asset_id, note) VALUES (nextval('co_mainte...
	                                                             ^
	```

	```
	This Session's transaction has been rolled back due to a previous exception during flush. To begin a new transaction with this Session, first issue Session.rollback(). Original exception was: (psycopg2.ProgrammingError) relation "co_maintenance_id_seq" does not exist
	LINE 1: ...d_by, asset_type, asset_id, note) VALUES (nextval('co_mainte...
	                                                             ^
	 [SQL: "INSERT INTO core.co_maintenance (id, maintenance_task, maintenance_timestamp, maintained_by, asset_type, asset_id, note) VALUES (nextval('co_maintenance_id_seq'), %(maintenance_task)s, %(maintenance_timestamp)s, %(maintained_by)s, %(asset_type)s, %(asset_id)s, %(note)s) RETURNING core.co_maintenance.id"] [parameters: {'asset_id': None, 'maintained_by': 'XXX', 'asset_type': None, 'note': None, 'maintenance_task': 'XXX', 'maintenance_timestamp': '1992-01-01'}]
	```

* adding documents does not work
	
	```
	No connection to database server.
	```	

* editing of pipeline segments is not possible (OK button disabled)	
