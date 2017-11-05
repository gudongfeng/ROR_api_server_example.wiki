## Setup for the first time
1. Rename/Copy the `docker-compose.yml.example` to `docker-compose.yml` (you can change the setting accordingly)
2. Rename/Copy the `config/settings.yml.example` to `config/settings.yml` (you can change the setting accordingly)
3. Inside the project root folder, create the database
   - `docker-compose run web rails db:create`
4. Inside the project root folder, migrate the database
   - `docker-compose run web rails db:migrate`

## Start the server in daemon
1. `cd` inside your project folder `./ROR_api_server_example`
2. Start the server `docker-compose up -d`

## Shutdown the server
1. `cd` inside your project folder `./ROR_api_server_example`
2. Stop the server `docker-compose down`

## Restart the server
1. `cd` inside your project folder `./ROR_api_server_example`
2. `docker-compose restart` (This will apply all the changes you have make to the project)


