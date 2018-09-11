1. Extract, Transform, Load - Organizations from Profiles
1. Extract, Transform, Load - People from Profiles -- Can we link organizations to people here.  Are the organizations here matchable to the organizations from step 1?
1. Iterate over all the people in the data downloaded in step 2 and for each, Extract, Transform, Load Grant data from SeRA - People who do not have SunetIDs will not have their grants imported.
1. Iterate over all the people in Neptune who have affiliation Stanford (Should it filter out students?) and for each, Extract, Transform, Load Publication data from WOS - This will create new coauthors and link the publication to the authors, create new topics and link them, and link the publication to the grant.


Concerns for subsequent loads.

1. Querying the data-store for people will get people who have been historically affiliated, which will be more people than we care to update (due to time to load). We may want to re-query Profiles for "current people" or we could mark "inactive" people?