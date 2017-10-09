## Before setup
1. Rename/Copy the `docker-compose.yml.example` to `docker-compose.yml` (you can change the setting accordingly)
2. Rename/Copy the `config/settings.yml.example` to `config/settings.yml` (you can change the setting accordingly)

## Setup the docker
1. Create the database
   - `docker-compose run web rails db:create`
2. Migrate the database
   - `docker-compose run web rails db:migrate`

## Start the server in daemon
- `docker-compose up -d`

## Shutdown the server
- `docker-compose down`

