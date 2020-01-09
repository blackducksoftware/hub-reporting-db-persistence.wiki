## Hub reporting database persistence wiki

### Introduction

From Blackduck version 2019.10.0 there are following changes to the reporting database implementation:

* Reporting database location changed to "reporting" schema in the "bds_hub" database.
* Data in the reporting database is represented by materialized views.
* ReportingDatabaseTransferJob is no longer present.
* Materialized views are re-materialized on customer configurable schedule.

This modification affected implementation of the reporting database persistence implementation.

Location of the persistent reporting data is in bds_hub_report pdata schema.

### Build process

The process of generating an SQL script that will perform database alterations is described [here](https://github.com/blackducksoftware/hub-reporting-db-persistence/wiki/Build-process)

### Deployment and cleanup

Deployment and cleanup process details are [here](https://github.com/blackducksoftware/hub-reporting-db-persistence/wiki/Deployment-and-Cleanup)