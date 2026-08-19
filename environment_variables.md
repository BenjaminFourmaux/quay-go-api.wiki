# Environment Variables

List of all available environment variables

## `DATABASE_SECRET_KEY`
**Required for some endpoints**

Encryption key from the [Quay configuration](https://docs.projectquay.io/config_quay.html#config-file-minimal). 
Used to encrypt/decrypt sensitive fields like OAuth token from the database

## `DB_DSN`
**Required**

Database connection string. 
In format : `postgres://<user_name>:<password>@<host>:<port>/<db>`
PostgreSQL or MySQL connection are accepted

## `DB_TYPE`
**Required**

Type of the used Quay database `postgres` or `mysql`

## `PORT`

Port number on which the server is listening.
By default :  `8080`

## `QUAY_URL`

**Required for some endpoints**

URL of the Quay instance.
Some endpoints need to call the official Quay API to getting information that require not implemented service (ex: s3 storage).
