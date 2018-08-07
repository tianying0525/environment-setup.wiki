## Basic Command

### Unexpected Shut Down
`psql -p 5433 -h /var/run/postgresql`

`brew services start postgres`

### Build-in Help
`psql --help`

Under connection options, we could find default setting
### Connect
`psql -U <default username>`

### Disconnect from a databases
There's no "disconnect" in PostgreSQL, instead, we go back to other databases by:
1. `\l` to list all the databases we have
2. `\c <databasename>` to **connect/switch** the target database

## Import Data
### From csv file
`COPY <tablename> FROM '/path/to/csv/<filename>.txt' WITH (FORMAT csv);`


## Reference
[How to import CSV file data into a PostgreSQL table?](https://stackoverflow.com/questions/2987433/how-to-import-csv-file-data-into-a-postgresql-table)

[Postgres could not connect to server](https://stackoverflow.com/questions/13410686/postgres-could-not-connect-to-server) Answer by Juno Choo

## Note