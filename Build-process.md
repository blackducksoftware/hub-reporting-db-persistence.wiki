## Build process

### Retrieve database table information

This process should be executed on the machine that runs Hub with postgres running in the container.

```
cd generator
bash retrieve_table_data.sh
```
This will retrieve table data for bds_hub_report database

### Generate setup PSQL script

```
bash generate_setup.sh 
```
This will generate SQL code that will generate all necessary structures to enable reporting database persistence. 

### Generate cleanup PSQL script

```
bash generate_cleanup.sh
```

This will generate SQL script to remove all database objects created to enable persistence. 