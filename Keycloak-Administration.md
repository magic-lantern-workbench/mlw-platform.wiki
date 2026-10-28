This page provides information on how to administer **Keycloak**.

# CLI Tools

**kc.sh** is the command-line interface (CLI) for managing _Keycloak_ server operations, configuration, and data workflows.

## Overview

_kc.sh_ is the _Keycloak_ server CLI, part of the _Keycloak_ identity and access management platform. It is located in the _$KEYCLOAK_HOME/bin_ directory alongside other helper scripts like _kcadm.sh_ (Admin CLI) and _kcreg.sh_ (Client Registration CLI) and is used to manage the server lifecycle, configuration, and data import/export tasks.

### Key Functions

**start-dev**: Launches Keycloak in development mode with relaxed security checks, suitable for local testing but not production.

**start**: Runs Keycloak in production mode with secure settings, TLS, and hostname configuration.

**build**: Prepares an optimized server distribution for faster startup and efficient configuration.

**show-config**: Displays the effective configuration and the source of each value, useful for debugging.

**export/import**: Transfers realm configurations, including clients, roles, users, and authentication flows, supporting backup, migration, or infrastructure-as-code workflows.

### Configuration Options

_kc.sh_ accepts configuration via:

* Command-line parameters (e.g., --db-url=jdbc:postgresql://localhost/keycloak)
* Environment variables prefixed with KC_ (e.g., KC_DB_URL)
* Configuration files (conf/keycloak.conf)
* Java KeyStore files for sensitive options 

### Use Cases

* Local development and testing
* Production server deployment with optimized builds
* Containerized environments (Docker, Podman, Kubernetes) for automated _Keycloak_ setups 
* Managing authentication protocols like SAML 2.0, OpenID Connect, OAuth 2.0, and LDAP/AD integration 

### Summary

_kc.sh_ is an essential tool for _Keycloak_ administrators and developers, providing a unified CLI to start, configure, optimize, and manage Keycloak servers efficiently across different environments. It simplifies server operations, supports automation, and integrates with modern infrastructure workflows.

## Backup Strategy

### Backing Up a Realm Configuration

The supported way to back up a _Keycloak_ realm configuration is to export the realm as a JSON file using

`````
kc.sh export --realm <name>
`````

#### What Realm Export Does Not Capture

Realm export is not a full backup. It omits:

* User sessions
* Offline tokens
* Event logs
* Persisted sessions
* Workflow state
* Revoked tokens
* Some secrets depending on export method

or the Admin Console’s Partial Export, but this is not a full backup, only the database backup is complete.

#### CLI Export (Recommended for Full Realm Config)

_Keycloak_ provides a command-line export that produces a JSON representation of the realm.

`````
kc.sh export --realm <realm-name> --dir /path/to/export/
`````

or

`````
kc.sh export --realm <realm-name> --file /path/to/realm-export.json
`````

##### Notes

* Must stop all Keycloak nodes before exporting to ensure consistency.
* Export includes clients, roles, authentication flows, identity providers, and optionally users.
* Export does not include sessions, events, or tokens.

#### Admin Console (Partial Export)

Use the Admin Console User Interface

Navigate to:
**Realm Settings → Partial Export**

Options include:

* Export clients
* Export groups and roles
* Produces a downloadable JSON file.

##### Limitations

* Does not include secrets or hashed passwords.
* Not suitable for production backup.

#### Admin REST API

You can export the realm representation via:

`````
GET /admin/realms/{realm}
`````

This returns the full realm configuration JSON.

### The Only Complete Backup: Database Backup

All _Keycloak_ state, including realms, users, credentials, roles, and signing keys, is stored in the database.
A reliable backup = database backup (pg_dump, pg_basebackup, snapshots).

This is the only method that guarantees:

* Full consistency
* Ability to restore a production system
* Preservation of user credentials and sessions

### Recommended Backup Strategy

<html>
<body>
<!--StartFragment--><h2 style="border: 0px; border-collapse: collapse; border-spacing: 0px; list-style: none; margin: 0px; padding: 0px 0px 12px; font: 700 20px / 26px roboto, helvetica, sans-serif; color: rgb(0, 0, 0); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Recommended Backup Strategy</h2><div class="cht_tbl_scroll" data-bm="61" style="--cht-table-sticky-column: 1; position: relative; margin-block-end: 24px; color: rgb(0, 0, 0); font-family: roboto, helvetica, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="cht_tbl_scroller" id="cht_tbl_scroller_1" style="container-type: inline-size; border-start-start-radius: 24px; border-end-start-radius: 24px; overflow-x: auto; scrollbar-width: none;">
Purpose | Recommended Method
-- | --
Full production backup | Database backup (PostgreSQL dump or snapshot)
Configuration-as-code / migration | kc.sh export or Admin Console export
Automated CI/CD config management | keycloak-config-cli (GitOps)
Single realm config snapshot | kc.sh export --realm <name>

</div></div><!--EndFragment-->
</body>
</html>