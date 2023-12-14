## 2. Getting Started

### 2.1 Building from Source

To build RUOK Scheduler from source, use the following command:

```bash
make build
```

This will compile and output a single binary named `ruok` in the root directory of this project.

As the cli is implemented using [cobra](https://github.com/spf13/cobra) you can explore the available commands just by running `./ruok help`, which will output something like the following message:

```sh
./ruok help

# Turn your postgres database into a backend service monitor.
# Receive notifications via http, slack, sqs/sns, and much more!
#
# Usage:
#   ruok [flags]
#   ruok [command]
#
# Available Commands:
#   completion  Generate the autocompletion script for the specified shell
#   help        Help about any command
#   setupdb     Runs all migrations needed to setup postgres to work with ruok
#   start       Starts the scheduler main process
#   version     Print the version of ruok
#
# Flags:
#   -h, --help   help for ruok
#
# Use "ruok [command] --help" for more information about a command.
```

### 2.1 Preparing the Database

Before running the scheduler you will need to setup a database. This database will store information about the jobs (which endpoints to monitor, what to do in case of failure...) and also a registry of the execution results.

To migrate the database you will need to run:

```bash
./ruok setupdb
```

This command will do the following:

1. Create a new schema named `ruok`.
2. Create a function to get a timestamp in microseconds.
3. Create a function to check TLS status and version.
4. Create jobs and job_results tables.
5. Set [Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) for tables mentioned above.
6. Create two roles one for the scheduler and one to handle crud operations when using multiple instances of the scheduler.

To see what resources will be created, please check sql files for the [migrations command](./cmd/migrate/migrations/)

As this command needs to create and manage several resources, the postgres user/role provided to the cli must the correct permissions.

You can set those by exporting/using the following envs:

```bash
export DB_PASS=correct_pass # Database password (default: password)
export DB_USER=correct_user # Database user (default: user)
export DB_HOST=your_host    # Database host (default: localhost)
export DB_PORT=your_port    # Database port (default: 5432)
export DB_NAME=your_db      # Database name (default: db1)

./ruok setupdb
```

### 2.3 Starting RUOK Scheduler

Again, make sure you are using a user with correct privileges for this db client.

Our recommendation is to use ruok provided roles. To do it, you must execute the following SQL commands:

```sql
-- create a new user for ruok
CREATE ROLE new_ruok_user WITH LOGIN PASSWORD 'ruok_user_pass';

--- set the role created with './ruok migrate'
GRANT RUOK_SCHEDULER_ROLE TO new_ruok_user;
```

After setting the user, you can run the following commands to start the `ruok`:

```bash
# use the user created above
export DB_USER=ruok_user_pass

# use the pass for the user created above
export DB_PASS=new_ruok_user

# use a name to identify this instance
export APP_NAME=some_name
export DB_HOST=your_host
export DB_PORT=your_port
export DB_NAME=your_db

./ruok start
```