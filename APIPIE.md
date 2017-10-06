# Run APIPIE
1. Generate the APIPIE examples according to the rspec test
   - `APIPIE_RECORD=examples rspec`
2. Check the API of the project
   1. Start the rails local server by `rails s`
   2. Open the url [http://localhost:3000/api_doc](http://localhost:3000/api_doc)

# Config APIPIE
- Add credential to APIPIE
  - line 13 - 19 in file `./config/initializers/apipie.rb`