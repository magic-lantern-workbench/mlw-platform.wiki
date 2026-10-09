The Magic Lantern Workbench is built and executed using Docker Compose. The compose scripts are designed for both local development
and production releases.

# Dependencies

Magic Lantern Workbench platform development has the following dependencies:

* Ubuntu 24.04 LTS 64-bit Linux OS
* git
* Docker version 29.7.2

# Build Details

These instructions are mainly for local development. Please refer to the _MLW_Keycloak.docx_ document for production distributions and deployment configuration.

## Retrieve Source

Retrieve the mlw-platform source code from Github:

`````
git clone https://github.com/magic-lantern-workbench/mlw-platform.git
`````

## Build and Run the Docker Images

Use the following command to build and start the Magic Lantern Workbench platform:

`````
cd mlw-platform
docker compose up -d --build
`````

Upon success you will see the following in the command console:

`````
[+] up 7/7
 ✔ Image mlw-app:latest               Built                                                                                     1.4s
 ✔ Network mlw-platform_default       Created                                                                                   0.1s
 ✔ Volume mlw-platform_keycloak_data  Created                                                                                   0.0s
 ✔ Volume mlw-platform_cassandra_data Created                                                                                   0.0s
 ✔ Container mlw-keycloak             Started                                                                                   0.3s
 ✔ Container mlw-cassandra            Healthy                                                                                  62.8s
 ✔ Container mlw-app                  Started 
`````

### Stop the Docker Containers

To stop and/or restart the Magic Lantern Workbench platform, use:

`````
docker compose stop keycloak      # stop only Keycloak
docker compose up -d keycloak     # start Keycloak again
docker compose down               # stop everything, keep the data
docker compose down -v            # stop everything and delete all data
`````

>[!Warning]
> Using the -v option will delete all data volumes. User Beware.

# Using Magic Lantern Workbench

Please refer to _MLW_Keycloak.docx_ for details on logging into the platform application. The document also provides information for User Management administration.

