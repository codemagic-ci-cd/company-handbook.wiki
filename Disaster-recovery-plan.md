# Disaster recover objectives

### RTO (Recovery Time Objective)

- 8h (based on the largest SLA)

### RPO (Recovery Point Objective)

- 4 hours for users and teams data, application configurations.
- 7 days for build history.

**[Major goals of a disaster recovery plan](https://www.notion.so/Major-goals-of-a-disaster-recovery-plan-c69edef02e81473b9d07274c51339a77?pvs=21)**

[Hardware and Software Inventory](https://www.notion.so/Hardware-and-Software-Inventory-4420ba88a74148778ce5a04a3e0df200?pvs=21)

[information services backup overview](https://www.notion.so/information-services-backup-overview-cd1c9e3cd2594613898cd52504f68151?pvs=21)

[Storage: disaster recovery](https://www.notion.so/Storage-disaster-recovery-025e8c416eeb4654b959486fae2055fe?pvs=21)

**[Database: Backup and Restore policy](https://www.notion.so/Database-Backup-and-Restore-policy-90c3faaf6f204d348a14b41b20fa7113?pvs=21)**

[International escalations procedure](https://www.notion.so/International-escalations-procedure-f744ee0d5a2d498e982ae5a7bcdca612?pvs=21)

# DRP steps

This plan assumes all MongoDB nodes are unavailable and describes replacing the cluster with restoring data from backup files.

1. Checklist before start
    - [ ]  GCP `us-east1-b` zone operational as expected
    - [ ]  Granted access to download latest backup files
2. Start new instances for the new cluster using the same instance type and MongoDB version as existing cluster.
3. Provisioning new nodes to setup monitoring (see https://github.com/codemagic-dev/ansible/blob/main/setup_grafana_monitoring.yml)
4. Ensure MongoDB connected to the new cluster.
5. Download latest backup files to the master host.
6. Restore the files in the following order:
    1. backup file with `all` prefix
    2. `applications` file
    3. `teams` file
    4. `users` file
    5. `audit_log` file
7. Run the cluster and ensure data is available in `app` and `vmm` databases.
8. Update DNS settings to point to new IP-addresses.
9. Restart backend and worker services and monitor logs that MongoDB connection established successfully.

# DRP test

- The test should be conducted using standalone MongoDB configuration.
- The test should be conducted using temporary VPC with default firewall settings prohibited any outside connection using MongoDB ports.
- The test doesn’t include steps related to production environment, like: configure monitoring (step 3), DNS update (step 8), and restart production services (step 9).
- The hosts and VPC should be deleted after the test results are recorded in this document.
    - Disk requirements: ~100GB available disk space