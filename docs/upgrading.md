# SDF - packages
  
1.  [Adding the SDF stable repository to your system](adding-the-sdf-stable-repository-to-your-system.md)
2.  [Quickstart](quickstart.md)
3.  [Installing individual packages](installing-individual-packages.md)
4.  [Upgrading](upgrading.md)
5.  [Running Horizon in production](running-horizon-in-production.md)
6.  [Building Packages](building-packages.md)
7.  [Running a Full Validator](running-a-full-validator.md)
8.  [Publishing a History archive](publishing-a-history-archive.md)
9.  [Backfilling a History archive](backfilling-a-history-archive.md)
10. [Monitoring](monitoring.md)
11. [Testnet Reset](testnet-reset.md)

## Upgrading

##### stellar-core

```
# stellar-core version
# stellar-core 10.1.0 (1fe2e8a768ecc4db2d53a4a67fc733bb1e99ecd1)
# sudo apt-get update && sudo apt-get install stellar-core
# ...
# stellar-core version
# stellar-core 10.2.0 (54504c714ab6e696283e0bd0fdf1c3a029b7c88b)
```

###### `/etc/stellar` belongs to root

The `stellar` user can read `/etc/stellar`, but can't create, rename or delete files in it. The config files in it still belong to `stellar`.

If `stellar-core` keeps its database, buckets or logs there, the upgrade stops, lists them, and `stellar-core` stays on the old version. Old files that `stellar-core` no longer uses stop it too. To continue, move them all. `stellar-core` also needs the second database file next to the main one, for example `stellar-misc.db`, so move every `.db` file:

```
# sudo systemctl stop stellar-core
# sudo mv /etc/stellar/*.db* /etc/stellar/buckets /var/lib/stellar/
# sudo mv /etc/stellar/*.log /var/log/stellar/
```

Then set the new absolute paths in `/etc/stellar/stellar-core.cfg`, start the service and upgrade again:

```
DATABASE="sqlite3:///var/lib/stellar/stellar.db"
BUCKET_DIR_PATH="/var/lib/stellar/buckets"
LOG_FILE_PATH="/var/log/stellar/stellar-core.log"
```

The upgrade also stops if you replaced a packaged config file with a symlink that leads to a place `stellar` can change, or through another symlink. Replace the link with a regular file, or point it straight at a file in a directory only root can change.

Paths that aren't absolute are relative to the directory `stellar-core` is started from. Don't start it from `/etc/stellar` with such paths.

##### stellar-horizon

The stellar-horizon package attempts to migrate the db schema after every upgrade. It extracts database connection parameters from `/etc/default/stellar-horizon`, runs db migrations and finally restarts stellar-horizon post migration resulting in minimal downtime.

```
# stellar-horizon version                                                                                                                                              19:24:05
# v0.12.0-testing
# sudo apt-get update && sudo apt-get install stellar-horizon
# stellar-horizon-cmd db reingest # you may need to reingest manually, see changelog for details
# ...
# stellar-horizon version
# 0.12.0
```

