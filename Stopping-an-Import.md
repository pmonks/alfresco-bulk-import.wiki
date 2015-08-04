### Stop Web Script
The stop Web Script is an HTTP POST Web Script located at service path ```/bulk/import/stop``` that will stop an in-progress import (or return an error, if one isn't in progress).  The current state of the bulk import tool can be determined via the [status Web Script](https://github.com/pmonks/alfresco-bulk-import/wiki/Initiating-an-Import#status-web-script).

As a convenience for human operators, this Web Script can also be invoked from the [status Web Script](https://github.com/pmonks/alfresco-bulk-import/wiki/Initiating-an-Import#status-web-script), via the red "stop" button visible in the HTML version of the Web Script.

Note: This web script is useful for scripted approaches - it can be used to forcibly terminate an in-progress import.

----
Back to [usage](https://github.com/pmonks/alfresco-bulk-import/wiki/Usage).