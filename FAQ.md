Here are some common questions and their answers

* Q : I'm getting a 'kerberos' or some other kind of authentication error when trying to run the migration tool
* A : Upgrade the nuget packages to the latest version.  It's intentionally left as is to build against an older version of the SDK to work with older CRM versions as well.

***

* Q : The migration starts and then stops immediately, but I have lot's of stuff to migrate
* A : Ensure that your storage endpoint doesn't have any temporary files in there.  The plugin stores files using a GUID as the filename, and as such, the only file names it expects in said "folders" are in GUID form.  Don't need to create the folders for blob storage, as they're not real folders and only appear as such.
