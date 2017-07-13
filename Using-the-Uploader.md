
 
The SMART tag-uploader tool serves two major functions:
 
1. Adding tags to your JSON bundles and resources
2. Uploading JSON bundles and resources to a specified FHIR server
 
Typically, this tool is used with transaction bundles, or JSON structures containing arrays of FHIR resources that a FHIR server will execute in the specified order. The bundles can be written manually or by patient generator tools, resulting in a directory of FHIR bundles intended for upload to a FHIR server.
 
## Tags
Before uploading bundles and resources to a FHIR server, you may want to assign tags allowing for easier filtering and querying of the data. This step is completely optional.
 
There are two ways to add a tag to your data:
Do it on the fly, before uploading and without modifying the input files. This will be done in memory. The modified bundles will be uploaded to the server but not written to the disk.
Update the files. Using this method, the tool will loop (recursively) through the input directory, find all the bundles, find all resources in each bundle, add the specified tag to the resource, and save changes directly to the file.
 
## Examples:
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



