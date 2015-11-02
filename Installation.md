### Prerequisites
Please make sure you are running a version of Alfresco that the Bulk Import Tool has been developed for.  As of the time of writing, this means Alfresco v5.0.  For earlier versions of Alfresco, please use a [v1.x release of the tool](https://github.com/pmonks/alfresco-bulk-filesystem-import).

You also need to be running at least JDK 1.7, and JDK 1.8 is preferred - the tool uses Java features that were added in version 1.7 and it will not function on earlier versions.  Also, [Oracle no longer provides public updates for JDK 1.7 or earlier](http://www.oracle.com/technetwork/java/eol-135779.html), so unless you have a commercial support contract with Oracle you're at risk of serious security exposures if you're still using JDK 1.7 (or earlier).  Finally, [Alfresco no longer supports older versions of Java](https://www.alfresco.com/services/subscription/supported-platforms) anyway.

### Installation Steps
To install the Alfresco Bulk Import Tool:

1. Download the latest AMP file from [the project's release page](https://github.com/pmonks/alfresco-bulk-import/releases)
2. Shutdown your Alfresco instance
3. Make a backup of the original ```alfresco.war``` file.  For a default Tomcat installation, this is located in ```${ALFRESCO_HOME}/tomcat/webapps```
4. Use the [Alfresco Module Management Tool](http://docs.alfresco.com/5.0/concepts/dev-extensions-modules-management-tool.html) to install the AMP file downloaded in step 1
5. Restart Alfresco, watching the log carefully for errors

Note: the embedded fork is unaffected by this operation - the two editions of the tool co-exist side-by-side.

### Validating the Install
If the AMP file has been installed successfully, you will be able to browse to ```http://<alfrescohost>:<alfrescoport>/alfresco/s/bulk/import``` and see the tool's initiation UI.

If you have default local install of Alfresco this would be:
[```http://localhost:8080/alfresco/s/bulk/import```](http://localhost:8080/alfresco/s/bulk/import)

----
Back to [wiki home](https://github.com/pmonks/alfresco-bulk-import/wiki/Home).