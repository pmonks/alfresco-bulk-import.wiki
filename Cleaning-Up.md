Included in the tool is a "fast delete" Web Script which uses a few tricks and cuts a few corners to delete content as fast as Alfresco itself is able.  This Web Script is located at the service path ```/bulk/import/delete```, so if the tool is installed in a default installation on your local machine it can be accessed via:

[```http://localhost:8080/alfresco/s/bulk/import/delete```](http://localhost:8080/alfresco/s/bulk/import/delete)

**IMPORTANT NOTE: This Web Script uses some low level tricks to bypass auditing and archival of the content it is deleting!  As a result it cannot be undone, and there is no record of what it did!  Please be extra careful when using it!**

----
Back to [usage](https://github.com/pmonks/alfresco-bulk-import/wiki/Usage).

