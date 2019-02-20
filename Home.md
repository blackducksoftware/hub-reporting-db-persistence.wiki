## Hub reporting database persistence wiki

### Introduction

Reporting database is synchronized with the bds_hub database. 
That means that the data removed with the goal of keeping the system clean and well performing will no longer be accessible via reporting database.

To allow data persistence bds_hub_report tables are duplicated into PDATA schema and triggers are generated to enable unidirectional data flow. I.e. INSERT and UPDATE operations will be propagated and DELETE and TRUNCATE will not.

### Build process

The process of generating an SQL script that will perform database alterations is described [here](https://github.com/blackducksoftware/hub-reporting-db-persistence/wiki/Build-process)

### Deployment and cleanup

Deployment and cleanup process details are [here](https://github.com/blackducksoftware/hub-reporting-db-persistence/wiki/Deployment-and-Cleanup)