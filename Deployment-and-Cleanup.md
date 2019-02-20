### Deployment

apply deploy/sql/reporting_database_persistence_setup.psql to the bds_hub_report database

On a system with containerized postgres utilise deloy.sh script to perform the task

```
cd deploy
bash deploy.sh
```

### Cleanup

apply deploy/sql/reporting_database_persistence_cleanup.psql to the bds_hub_report database

On a system with containerized postgres utilise cleanup.sh script to perform this task

```
cd deploy
bash cleanup.sh
```

Note that this operation will clean-up all the data persisted earler.