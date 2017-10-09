## Setup the docker
1. Create the database
   - `docker-compose run web rails db:create`
2. Migrate the database
   - `docker-compose run web rails db:migrate`

## Start the server in daemon
- `docker-compose up -d`

## Shutdown the server
- `docker-compose down`

