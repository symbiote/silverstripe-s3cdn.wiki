Use dev/tasks/MigrateAssetsToS3! 

The way the file records are referenced is to use a pointer in the File record that can be interpreted by the S3 reader to locate the item in S3. In short

* Upload your files to s3 using the same folder structure as they are in /assets/. It's okay to move them to a sub-folder if desired
* Run dev/tasks/MigrateAssetsToS3 passing the following parameters
  * cdn = the name of the store configured in the ContentService for the assets to go up to
  * prefix = the subfolder path (if you used one in the first step)
  * FolderID (optional) = the ID of a single folder to remap. If not set, all folders marked as going to the provided cdn store will be remapped

The script will go through all matched folders and do

* Take the Filename field, strip the 'assets' part, prefix with {cdn}:||{prefix}{Filename} and store in the CDNFile field. 
* Change the class to CdnImage if the item is an image
* Write the file

Now, when looked up, the file will be retrieved based on its new S3 path