The PostgreSQL database is backup up nightly from a cronjob.

The script that makes a backup is located:

_/xnat-data/xnat/scripts/cronjobs/pg_backup.sh_

The configuration file is 


_/xnat-data/xnat/scripts/cronjobs/pg_backup.config_

The default configuration create a directory-format backup to:

_/xnat-data/xnat/scripts/pg_backup_




If you need to restore your database from a backup (to upgrade PostgreSQL or database failure), you need to run the script:

./Linux/restore_from_pg_backup.sh

This will make a backup if the postgresql database directory:

/xnat-data/postgresql/postgres-data

to 

/xnat-data/postgresql_backup/postgres-data

and prompts you to copy the backup directory from _/xnat-data/xnat/scripts/pg_backup_ to _/xnat-data/pg_backup_

When copied, XNAT will restart, detect the directory and restore the database.



 










