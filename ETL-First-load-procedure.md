1. Visit https://us-west-2.console.aws.amazon.com/apigateway/home?region=us-west-2#/api-keys/kid4yhx1s8 to get the API key titled `rialto-development-rialto_sparql_loader_api_key`
1. Visit https://us-west-2.console.aws.amazon.com/apigateway/home?region=us-west-2#/apis/d176x3sh52/dashboard to get the URL for the SPARQL loader API
1. Test the connection by sending:
   ```
   echo 'select ?s ?p ?o where {?s ?p ?o} limit 10' > sparql.txt
   curl --data-urlencode query@sparql.txt -H 'X-API-Key: <API KEY>' https://d176x3sh52.execute-api.us-west-2.amazonaws.com/development/rialto-sparql-loader
   ```
1. Extract, Transform, Load - Organizations from Profiles
   1. `cd ~/workspace/rialto-etl`
   1. Ensure `config/settings.local.yml` has the correct values for `sparql_writer.update_url`, `tokens.rialto`, and `tokens.cap` (from shared configs)
   1. `exe/extract call StanfordOrganizations > organizations.json`
   1. `exe/transform call StanfordOrganizations -i organizations.json > organizations.sparql`
   1. `exe/load call Sparql -i organizations.sparql`
1. Extract, Transform, Load - People from Profiles
   1. `exe/extract call StanfordPeople > researchers.ndj`
   1. `exe/transform call StanfordPeople -i researchers.ndj > researchers.sparql`
   1. `exe/load call Sparql -i researchers.sparql`
1. Transform the extract from Step 2 into data to be used by steps 4 & 5. (URI, First Name, Last Name, SunetID)
   1. `exe/transform call StanfordPeopleList -i researchers.ndj > researchers.csv`
1. Iterate over all the people in the data created in step 3 and for each, Extract, Transform, Load Grant data from SeRA - People who do not have SunetIDs will not have their grants imported.
1. Iterate over all the people in the data created in step 3  and for each, Extract, Transform, Load Publication data from WOS - This will create new coauthors and link the publication to the authors, create new topics and link them, and link the publication to the grant.


Concerns for subsequent loads.

1. Querying the data-store for people will get people who have been historically affiliated, which will be more people than we care to update (due to time to load). We may want to re-query Profiles for "current people" or we could mark "inactive" people?