# Docker-cgwire

![badge](https://shieldcn.dev/badge/Crafted%20by%20humans-green.svg?mode=light&logo=ri%3AFaHeart&logoColor=ffffff&labelTextColor=ffffff)

[![](https://img.shields.io/badge/Python-3.13-blue?logo=python&logoColor=FFF&color=3776AB)](https://www.python.org/downloads/release/python-3130/)
[![](https://img.shields.io/badge/SQL-18-blue?logo=postgresql&logoColor=FFF&color=4169E1)](https://www.postgresql.org/docs/18/)
[![](https://img.shields.io/badge/Meilisearch-1.31-blue?logo=meilisearch&logoColor=FFF&color=FF5CAA)](https://www.meilisearch.com/)
[![](https://img.shields.io/badge/License-Apache%202.0-brightgreen.svg)](http://apache.org/licenses/LICENSE-2.0)

Docker compose for [Kitsu](https://kitsu.cg-wire.com/) and [Zou](https://zou.cg-wire.com/)

[TOC]

## 🥰 Support My Work 

If you appreciate my work, consider ⭐ starring this repository or 💰 making a donation to support
future updates and maintenance.

[![](https://img.shields.io/badge/GITHUB%20SPONSOR-30363d?style=for-the-badge&logo=GitHub-Sponsors&logoColor=EA4AAA)](https://github.com/sponsors/mathbou)
[![Static Badge](https://img.shields.io/badge/STRIPE-f6f9fc?style=for-the-badge&logo=stripe)
](https://donate.stripe.com/5kQ3cn9vd0PB5EB75583C00)

## 👨‍💻 Usage

```shell
    build.sh [subcommand] [options]
```

#### Sub-Commands

```shell
    local                   Use local build of Kitsu and Zou containers
    down                    Compose Down the stack
```

#### Options

```shell
    -e, --env=ENV_FILE     # Set custom env file. If not set ./env is used

        --develop          # [local, down] Gives access to running code on the host. Clean DB every time it's rebuild.
        --keep-db          # [local]Keep develop DB data. Should be combined with `--develop`.
        
    -h, --help             # Show this help
```

#### Compose-up the stack

```shell
bash build.sh
```
This will use prebuilt Kitsu and Zou containers, and use the `env` file as settings.
The setting list for the `env` file can be found [here](https://zou.cg-wire.com/configuration/).

#### Default credentials

* login: admin@example.com
* password: mysecretpassword


## 👨‍👩‍👧‍👦 LDAP

Add your [LDAP variables](https://zou.cg-wire.com/configuration/#ldap) to the env file.

```shell
bash sync_ldap.sh
```

#### LDAP options

```shell
    -e, --env=ENV_FILE     # Set custom env file, must be the same as the env used with build.sh
    -h, --help             # Show this help
```

## ⬆️ DB Upgrade

> [!caution]
> Be sure to backup your data before upgrading.

```shell
# bash db_upgrade [options] oldDbVersion newDbVersion

# PostgreSql 10 to 12

bash db_upgrade.sh 10 12
```

> [!important]
> Don't forget to update the `DB_VERSION` key in your `env` file **after** the upgrade. 

#### DB Upgrade options

```shell
    -e, --env=ENV_FILE     # Set custom env file, must be the same as the env used with build.sh
    -d, --dry-run           
    -h, --help             # Show this help
```

## ⬆️ Indexer Upgrade

> [!caution]
> It won't work for Meilisearch < 1.12, see below.

```shell
# bash indexer_upgrade [options] oldIdxVersion newIdxVersion

# Meilisearch v1.12.0 to v1.31

bash indexer_upgrade.sh 1.12.0 1.31
```

> [!important]
> Don't forget to update the `INDEXER_VERSION` key in your `env` file **after** the upgrade. 

#### Indexer Upgrade options

```shell
    -e, --env=ENV_FILE     # Set custom env file, must be the same as the env used with build.sh
    -d, --dry-run           
    -h, --help             # Show this help
```

### Meilisearch 1.12 or below

The indexer upgrade relies on the dump-less upgrade feature introduced in v1.12. 

For indexer version below 1.12, the official [process](https://www.meilisearch.com/docs/learn/update_and_migration/updating#updating-a-self-hosted-meilisearch-instance) is quite cumbersome. 
An easier (and probably faster) way is simply to update the indexer and recreate the index data from scratch:

- Update the `INDEXER_VERSION` of your `env` file
- relaunch the stack with the `build.sh` script
- When the stack is up, use `docker exec cgwire-zou-app zou reset-search-index`
  - If you changed the `COMPOSE_PROJECT_NAME`, replace `cgwire-zou-app` with your zou-app container name

## 🔧 Build your own images

### Get dependencies:
#### local builds

```shell
bash get_dependencies.sh  # Clone Kitsu and Zou Dockerfiles into sub-folders
```
local build also need those (not required for development stack):

- [jq](https://stedolan.github.io/jq/download/)
- [curl](https://www.tecmint.com/install-curl-in-linux/)

#### Development builds

```shell
bash get_dependencies.sh  # Development stack needs standard build dependencies
bash get_dependencies.sh develop # Clone the official Kitsu and Zou repos from CGwire's Github
```

#### Update dependencies

The `get_dependencies` script provides flag to update them:

```shell
get_dependencies --update # Pull the dependencies
get_dependencies develop --update # Pull the development dependencies
```
```shell
get_dependencies --update --force # Do a `reset --hard` before the pull
get_dependencies develop --update # Do the same for the development dependencies  
```

**Even if those flags works with the `develop` sub-command, 
it's safer to manage the kitsu-dev and zou-dev folders yourself.**

### Build:
#### Local images

In case you want to modify the images, you'll need the [dependencies](#local-builds), and then build them:

```shell
bash build.sh local
```

#### Development images

To actively develop on Kitsu or Zou, you'll need the [dependencies](#development-builds) and a special stack:

```shell
bash build.sh local --develop
```

Kitsu and Zou workspaces are then accessible and can be modified from the host while the stack is running. 
You can found them in the `kitsu-dev` and `zou-dev` folders.
Depending on the modifications, you may need to restart the containers or relaunch the last command to rebuild them.

To prevent conflict with production stacks, a `-dev` suffix is automatically added to the `COMPOSE_PROJECT_NAME` variable.
Also, the default exposed port is `8080`, it can be changed by adding `DEV_PORT` variable to you `env` file.

> [!caution]
> The development DB is wiped out each time you launch the 'build.sh local --develop' command', unless you specify the '--keep-db' option

# About authors

Those Dockerfiles are based on CG Wire work, a company based in France. They help small
to midsize CG studios to manage their production and build a pipeline
efficiently.

They apply software craftsmanship principles as much as possible. They love
coding and consider that strong quality and good developer experience matter a lot.
Through their diverse experiences, they allow studios to get better at doing
software and focus more on  artistic work.

Visit [cg-wire.com](https://cg-wire.com) for more information.

[![CGWire Logo](https://zou.cg-wire.com/cgwire.png)](https://cgwire.com)
