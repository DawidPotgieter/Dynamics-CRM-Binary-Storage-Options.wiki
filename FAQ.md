Here are some common questions and their answers

* Q : Does anyone have this running?
* A : We do. It works great.  But in addition, some feedback from others:  
https://github.com/DawidPotgieter/Dynamics-CRM-Binary-Storage-Options/issues/5  
https://github.com/DawidPotgieter/Dynamics-CRM-Binary-Storage-Options/issues/10

***

* Q : I'm getting a 'kerberos' or some other kind of authentication error when trying to run the migration tool
* A : Upgrade the nuget packages to the latest version.  It's intentionally left as is to build against an older version of the SDK to work with older CRM versions as well.

***

* Q : The migration starts and then stops immediately, but I have lot's of stuff to migrate
* A : Ensure that your storage endpoint doesn't have any temporary files in there.  The plugin stores files using a GUID as the filename, and as such, the only file names it expects in said "folders" are in GUID form.  Don't need to create the folders for blob storage, as they're not real folders and only appear as such.

***

* Q : How do I check whether the binary data is actually no longer in my CRM database?
* A : https://github.com/DawidPotgieter/Dynamics-CRM-Binary-Storage-Options/issues/10.  Basically, use the XRMToolbox (FetchXML Plugin) and check either the 'body' field (for 'activitymimeattachments') or 'documentBody' (for 'annotations').  They will show IA== placeholder data.

***

* Q : What about FetchXML queries?
* A : You will not be able to retrieve the binary part of these records via FetchXML queries, as plugins don't run when these are executed.  However, if you use the "LoadProperty" method of the OrganizationProxy, you will get the record and it's binary data back.
