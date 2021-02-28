## Setup
 * Get a free account on [mongoDB](https://www.mongodb.com/cloud/atlas/register)
 * Create an organization and a project
 * You can see your current projects [here](https://cloud.mongodb.com/v2#/org/)
 * Click on the project and add a new Cluster
 * Go to `Security` > `Network Access` and click on `Add IP Address`
 * Click `Allow Access from anywhere` and confirm
 * Wait until your cluster is ready
 * Click `connect` and add the __admin user__
 * Select `Connect your application` and copy the string and enhance it based on the suggestions
 * This string is used in the sample via the ENV var `DB_URL`

### Access Management
In case you plan to use this cluster for multiple applications and want to avoid side effects, you can add additional users and grant them more specific and granular access.
 * Go to `Security` > `Database Access` and click on `Add New Database User`

## Limitations
 * You can only have one free cluster (sandbox)
 * You can find general limitations [here](https://docs.atlas.mongodb.com/reference/free-shared-limitations/)