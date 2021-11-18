## Create a GUS working environment

* create `gus_home/config` & `project_home` directories
* checkout GUS dependencies into the project_home directory (e.g., `GusAppFramework` as `GUS`, `install`, `GusSchema`) into `project_home` (use `niagads` branch when present)
* create and source a `setup.bash` or `env.bash` file in the base working directory (one directory above `gus_home` / `project_home`) that at a minimum does the following: `source project_home/install/bin/gusEnv.bash`

## Copy database drivers to `$GUS_HOME/lib/java/db_driver`
* obtain the JDBC PostgreSQL driver from the [web](https://jdbc.postgresql.org/download.html) or from within the [GenomicsDBData/Load/lib/java/db_driver](https://github.com/NIAGADS/GenomicsDBData/tree/master/Load/lib/java/db_driver) directory. Mmaking sure you are fetching from the correct branch of the `GenomicsDBData` project for your website version.

Copy to $GUS_HOME/lib/java/db_drivers; you will need to create the lib/java/db_drivers sub-directories.
Create database in psql

CREATE DATABASE <dbname>;

or in its own tablespace

CREATE DATABASE <dbname> TABLESPACE <tablespace>;

Customize gus.config

% mkdir $GUS_HOME/config
% cp $PROJECT_HOME/install/gus.config.sample $GUS_HOME/config/gus.config

And the edit gus.config with db connection and project/group info.

TODO: fill in details if needed.
Create GUS clean build

% build GUS install -append -installDBSchemaSkipRoles

Register Users and new groups, for example:

% insertUserProjectGroup --verbose --projectRelease 3.0 --firstName Emily --lastName Greenfest-Allen --userName allenem --commit
% insertUserProjectGroup --verbose --projectRelease 3.0 --firstName Emily --lastName Greenfest-Allen --userName allenem --group ADSP --commit

    project info comes from the gus.config; to override use the --project option

Create gus_r, gus_w roles:

Using psql, execute the following script: $PROJECT_HOME/CBILDataCommon/Load/lib/sql/gus/createGusRoles.sql.
Create NIAGADS Schema

% bld NiagadsData
% installNiagadsSchema --createSchema

Create CBIL Schema

% bld CBILDataCommon
% installCBILSchema --createSchema
