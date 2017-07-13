# Using the Uploader

This is a tool designed to do two major tasks - add tags to your resources and upload them to FHIR servers.
To use it, you will first have to have some resources to work with. Those can be JSON resources or bundles.
Typically, you will need to use transaction bundles. Those are JSON structures containing arrays of FHIR resources that the FHIR servers will execute in the order specified.

You can write those bundles manually or use different patient generator tools to do that for you but eventually you will have directory with FHIR bundles that need to be inserted into some FHIR server.

### Tags
Before uploading you might want to assign a tag to your resources. This is a way to "mark" them so that later there is an easy way to filter queries and make them see that batch only. Note that adding a tag is completely optional.

There are two ways to add a tag to your data:
1. Do it on the fly, before uploading and without modifying the input files. This will be done in memory. The modified bundles will be uploaded to the server but not written to the disk.
2. Update the files. In this mode the tool will loop (recursively) through the input directory, find all the bundles, then find any resource in that bundle, add the tag to it and it will save those changes to the files. 

Here are some examples:
```sh
# upload only
node . -d my/input/directory -S http://my.fhir/server

# write tags only
node . -d my/input/directory -t my-tag -w

# write tags and upload
node . -d my/input/directory -t my-tag -w -S http://my.fhir/server

# write tags and upload after that
node . -d my/input/directory -t my-tag -w
node . -d my/input/directory -S http://my.fhir/server

# tag and upload but don't save changes to files
node . -d my/input/directory -t my-tag -S http://my.fhir/server

```



