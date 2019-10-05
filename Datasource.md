Datasource commands are used to configure and alter WSO2 packs to work with other supported databases. The Datasource command has the following child commands to perform configuration changes based on WSO2 products ...

- [datasource:is](#datasourceis)

<br />

Use one of the below-stated commands to list all commands and flags

* `hydrogen datasource`
* `hydrogen datasource --help`

<br />

```shell
Alter datasources of WSO2 products (fresh-pack) with supported datasource vendors

USAGE
  $ hydrogen [COMMAND]

DESCRIPTION
  ...
  Alter datasource configurations of WSO2 products based on your preference.

  List all available datasource commands using
  $ hydrogen datasource --help

EXAMPLE
  $ hydrogen datasource:is [FLAGS] [ARGS]

COMMANDS
  datasource:is  Alter datasources of WSO2 IS products (fresh-pack) with supported datasource models
```

### datasource:is

<br />

```shell
Alter datasources of WSO2 IS products (fresh-pack) with supported datasource models

USAGE
  $ hydrogen datasource:is [FLAGS] [ARGS]

OPTIONS
  -r, --replace                           replace h2 datasource
  -c, --container                         create docker container for datasource
  -d, --datasource=postgres|mysql|oracle  (required) datasource type
  -g, --generate                          generate databases and tables in the container
  -v, --version=5.7                       (required) [default: 5.7] wso2is product version

DESCRIPTION
  ...
  Alter datasource configurations of WSO2 IS products based on your preference.

  As of now, Hydrogen only supports replacing the default H2 datasource with a variety
  of available supported datasource models. To replace the default shipped H2 datasource,
  use --replace (-r) and pass supported datasource with --datasource flag (--datasource mysql).

EXAMPLES
  Replace H2 with Postgres
  $ hydrogen datasource:is --replace -v 5.7 -d postgres
  Replace H2 with Postgres and generate a container for database
  $ hydrogen datasource:is --replace -v 5.7 -d postgres --container --generate
```

<br/>

The child command `datasource:is` is used to perform datasource related configurations and alteration on WSO2 Identity Server products. The latest release supports the following versions of WSO2 Identity Servers ...

* v5.7.0

And the following databases ...

* Postgres : _with Docker support to create and generate databases_ **`v9.6.14`**
* MySQL : **`v8.0.0`**
* Oracle

<br />

[ ✏️ Under Progress ]