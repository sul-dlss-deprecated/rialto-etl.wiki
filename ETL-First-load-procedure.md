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
1. Transform the extract from Step 2 into CSV data to be used by the publication and grant steps coming next. (with headers for `URI`, `First Name`, `Last Name`, and `SunetID`)
   1. `exe/transform call StanfordPeopleList -i researchers.ndj > researchers.csv`
1. Iterate over all the people in the data created in the CSV step and for each, Extract, Transform, Load Grant data from SeRA - People who do not have SunetIDs will not have their grants imported. (TODO: use grants CLI)
1. Iterate over all the people in the data created in the CSV step and for each, Extract, Transform, Load Publication data from WOS - This will create new coauthors and link the publication to the authors, create new topics and link them, and link the publication to the grant. (TODO: use publications CLI)

# Concerns for subsequent loads.

1. Querying the data-store for people will get people who have been historically affiliated, which will be more people than we care to update (due to time to load). We may want to re-query Profiles for "current people" or we could mark "inactive" people?