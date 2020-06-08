# Spacebin Instance Configuration & Setup

This is a quick guide on how to setup a basic spacebin API instance.

## **Prerequisites**

* A system with at least the following hardware:
	* **Memory:** ~40MB for a starter instance.
	* **Storage:** ~280MB. This figure includes the size of `node_modules`, `.git`, the source of Spacebin, and a bit of extra space for documents.
	* **CPU:** Almost any modern (and maybe some older ones as well) CPU will work.
* Git
* Node.js 10, 12, or 14
* Yarn
* A database supported by TypeORM

## Database Setup

Check out the [Database Setup Guide](https://github.com/spacebin-for-astronauts/spacebin/wiki/Setting-Up-Your-Database) section of this wiki for instructions on how to setup your database. 

## Alright, let's get going

Now that you've configured your database and have everything else ready, let's setup your instance.

##### 1. First off, you'll need to clone the repository to your machine.

> ```bash
> $ git clone https://github.com/spacebin-for-astronauts/spacebin.git spacebin
> $ cd spacebin
> ```

##### 2. Explore `src/config.ts` and fill in the appropriate values.

> The defaults will probably be mostly fine but it's never a bad idea to double check.

##### 3. Install the baseline packages

> ```bash
> $ yarn
> ```

##### 4. Install your database packages

> Most of these should be pretty self-explanatory and easy to follow. But if you're unsure about something it's always a good idea to read [TypeORM's documentation](https://typeorm.io/#/undefined/installation).

> ```bash
> $ yarn add (mongodb | mysql | pg | sqlite3 | mssql | sql.js | oracledb)
> ```

##### 5. Off to the moon!

> Just one last step.

> ```bash
> $ yarn start
> ```

> Run that and you'll now be able to see the server running on the host and port you configured in step 3 (barring any issues that may arise). By default these values are host `0.0.0.0` and port `7777`.