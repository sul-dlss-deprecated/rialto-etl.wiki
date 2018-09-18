1. Get the Public DNS entry for the bastion host from: https://us-west-2.console.aws.amazon.com/ec2/v2/home?region=us-west-2#Instances:sort=instanceId
1. Set up a tunnel to neptune: `ssh -i ~/.ssh/rialto.pem -L 9999:rialto-dev.clqwjadk8neo.us-west-2.neptune.amazonaws.com:8182 -N ec2-user@<bastion hostname>`
1. Extract, Transform, Load - Organizations from Profiles
1. Extract, Transform, Load - People from Profiles -- Can we link organizations to people here.  Are the organizations here matchable to the organizations from step 1?
1. Transform the extract from Step 2 into data to be used by steps 4 & 5. (URI, First Name, Last Name, SunetID)
1. Iterate over all the people in the data created in step 3 and for each, Extract, Transform, Load Grant data from SeRA - People who do not have SunetIDs will not have their grants imported.
1. Iterate over all the people in the data created in step 3  and for each, Extract, Transform, Load Publication data from WOS - This will create new coauthors and link the publication to the authors, create new topics and link them, and link the publication to the grant.


Concerns for subsequent loads.

1. Querying the data-store for people will get people who have been historically affiliated, which will be more people than we care to update (due to time to load). We may want to re-query Profiles for "current people" or we could mark "inactive" people?