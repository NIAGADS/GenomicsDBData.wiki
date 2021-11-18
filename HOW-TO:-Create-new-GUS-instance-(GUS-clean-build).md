## Create a GUS working environment

* create `gus_home/config` & `project_home` directories
* checkout GUS dependencies into the `project_home` directory (e.g., `GusAppFramework` as `GUS`, `install`, `GusSchema`, `CBIL`) into `project_home` **(use NIAGADS fork & `niagads` branch when present)**
* checkout `GenomicsDBData` into the `project_home` directory, making sure to switch to the appropriate branch for your website
* create and source a `setup.bash` or `env.bash` file in the base working directory (one directory above `gus_home` / `project_home`) that at a minimum does the following: `source project_home/install/bin/gusEnv.bash`

## Get database driver
* obtain the JDBC PostgreSQL driver from the [web](https://jdbc.postgresql.org/download.html) or from within the [GenomicsDBData/Load/lib/java/db_driver](https://github.com/NIAGADS/GenomicsDBData/tree/master/Load/lib/java/db_driver) directory. Make sure you are fetching from the correct branch of the `GenomicsDBData` project for your website version.
* save the driver to `$GUS_HOME/lib/java/db_driver`; you will need to create the `lib/java/db_driver` sub-directories.
* get an [Oracle JDBC driver](https://www.oracle.com/database/technologies/appdev/jdbc-ucp-21-3-downloads.html) and place in same directory **REQUIRED BY INSTALL SCHEMA**

## Create database in psql

```
CREATE DATABASE <dbname>;
```

or in its own tablespace

```
CREATE DATABASE <dbname> TABLESPACE <tablespace>;
```

## Customize gus.config
```
cp $PROJECT_HOME/install/gus.config.sample $GUS_HOME/config/gus.config
```

And the edit `gus.config` with db connection and project/group info.

## Create GUS clean build

```
build GUS install -append -installDBSchemaSkipRoles
```

## Register Users and new groups, for example:

```
insertUserProjectGroup --verbose --projectRelease 3.0 --firstName <name>--lastName <last_name> --userName <user_name>--commit
insertUserProjectGroup --verbose --projectRelease 3.0 --firstName <first_name>--lastName <last_name> --userName <user_name> --group <group>--commit
```

> NOTE: project info comes from the `gus.config`; to override use the `--project` option

## Create `gus_r`, `gus_w` roles:

Using psql, execute the following script: `$PROJECT_HOME/GenomicsDBData/Load/lib/sql/gus/createGusRoles.sql`

## Create NIAGADS Schema

```
bld GenomicsDBData
installNiagadsSchema --createSchema
```

## Create CBIL Schema

```
installCBILSchema --createSchema
```

## Alter GUS schema 
