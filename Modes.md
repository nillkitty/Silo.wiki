## Modes
### Read-Only Mode
When a Silo is read-only,
* Silo cannot be Saved
* *Save As* becomes *Make a Copy*
* No instances can be modified, created, ore deleted.
* Data movement is disabled
* Tasks are disabled
* Event Handlers are (mostly) disabled

Reasons a Silo is read-only:
* It was explictly opened read-only
* It is on write-protected media
* The user only has read access to the file/filesystem
* The Silo was created by a different user and Sharing is not enabled (but it's not encrypted)
* A Solo Silo was force-opened with other Silos open

### Edit Mode
Edit mode allows non-owner users to contribute, update, and "use" the Silo without being able to modify its structure or logic.  Edit mode is the default when the current user has Edit access to the Silo but not Author access.
### Author Mode
Author mode is the default for Silos you create or now own.  It allows you to add, edit, remove, and do most things,  with these exceptions:
* Developer and Debug related options are not displayed
* Actions which are not undoable are not permitted
* Actions which modify the schema, delete data, or write changes to external systems require a per-instance confirmation, sometimes more.
* You can switch down to Edit or Read-Only mode to test the Silo in the context of someone you're considering sharing it to.  See [Sharing](Sharing)

### Developer Mode
Developer mode is not the default because it displays too many things and is either only useful to people highly famliar with everything in Author mode, or to be used sparingly for troubleshooting.

Developer mode extends Author Mode by adding:
* Panes
    
* Menus
* Context Menu Items
* Status Bar Sections


### Debug Mode
