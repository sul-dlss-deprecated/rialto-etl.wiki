# Initial Load

Use these steps when writing to an empty store.

1. `cd ~/workspace/rialto-etl`
1. Make sure you have the latest ETL code
1. Get the SPARQL Proxy URL and API key from [shared_configs](https://github.com/sul-dlss/shared_configs/blob/rialto-etl-prod/config/settings/production.yml). Put these values into `config/settings.local.yml` or the corresponding environment variables.
1. Connect to the Stanford VPN using full-tunnel mode
1. Test the connection by sending a simple [count query to the SPARQL Proxy](https://github.com/sul-dlss/rialto/wiki/SPARQL-Recipes#get-a-count-for-a-particular-type)
1. Extract, Transform, Load - Organizations from Profiles
   1. Ensure you have the CAP/Profiles API key in either `config/settings.local.yml` or an environment variable. See [shared_configs](https://github.com/sul-dlss/shared_configs/blob/rialto-etl-prod/config/settings/production.yml).
   1. [Run the organization ETL steps](https://github.com/sul-dlss-labs/rialto-etl#pipeline-to-ingest-organizations-into-rialto-core)
1. Extract, Transform, Load - Researchers from Profiles
   1. [Run the researcher ETL steps](https://github.com/sul-dlss-labs/rialto-etl#pipeline-to-harvest-researchers-from-stanford-profiles-api)
1. Extract, Transform, Load - Grants from SeRA
   1. Using the `researchers.ndj` file from the researchers extract step above, [run the grant ETL steps](https://github.com/sul-dlss-labs/rialto-etl#pipeline-to-harvest-grants-from-stanford-sera-api). Note that researchers without SUNet IDs will not have their grants imported.
1. Extract, Transform, Load - Publications from Web of Science
   1. Using the `researchers.ndj` file from the researchers extract step above, [run the publications ETL steps](https://github.com/sul-dlss-labs/rialto-etl#pipeline-to-harvest-publications-from-web-of-science). This process will create new co-authors, link publications to authors, create new topics, link topics to publications, and link publications to grants.

# Subsequent Loads

Use these steps when loading data into a store that already has data.

1. Querying the data-store for people will get people who have been historically affiliated, which will be more people than we care to update (due to time to load). We may want to re-query Profiles for "current people" or we could mark "inactive" people?