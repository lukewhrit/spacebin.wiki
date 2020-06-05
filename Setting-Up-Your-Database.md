> **Spacebin will default to [SQLite](https://sqlite.org) if no other database is specified.**

First off, make sure you have a supported database. Spacebin uses TypeORM so you'll (most likely) have one.

### Spacebin supports:
  * **MySQL**
  * **MariaDB**
  * **PostgreSQL** (Recommended for larger instances)
  * **CockroachDB**
  * **SQLite** (Default)
  * **Microsoft SQL Server**
  * **Oracle Database**
  * **SAP Hana**
  * **sql.js**
  * **MongoDB**

We recommend reading [TypeORM's documentation](https://typeorm.io/#/) on how to setup your particular database.

Generally though, setting up your database is as easy as installing the proper driver:

* for **MySQL** or **MariaDB**: `yarn add mysql`
* for **PostgreSQL** or **CockroachDB**: `yarn add pg`
* for **SQLite**: `yarn add sqlite3`
* for **Microsoft SQL Server**: `yarn add mssql`
* for **sql.js**: `yarn add sql.js`
* for **OracleDB**: `yarn add oracledb` (To get the oracle driver working, follow the [install instructions](https://oracle.github.io/node-oracledb/INSTALL.html) from Oracle's site)
* for **SAP Hana**, check the [TypeORM documentation](https://typeorm.io/#/).
* for **MongoDB**: `yarn add mongodb`

After installing the appropriate driver, you'll need to configure your database with TypeORM.

This is currently done via the `src/controllers/database.controller.ts` file. Eventually it will move into the config but for now, you'll need to use that file.

Go to [this (`Connection/Connection Options`)](https://typeorm.io/#/connection-options) page of the TypeORM docs and find the appropriate section for your database.

After getting your database properly configured in TypeORM, we'll handle all the other configuration like setting up tables, etc.
