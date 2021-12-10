
# Introduction
Inboxes act as a holding folder for documents that have not been indexed yet. Inboxes are not database dependent, but they also contain no index information.

# Methods
## GetInboxes
	InboxList inboxes = Connection.GetInboxes();
### Description
Requests a list of inboxes from the server
### Parameters
This method takes no parameters
### Returns
A [InboxList](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#inboxlist-class) object 
## GetInbox
	Inbox inbox = Connection.GetInbox(inbox.Id);
### Description
 Requests a single inbox from the server
### Parameters
> **inboxId** | *integer* - ID of the inbox to return
### Returns
A [Inbox](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#inbox-class) object 
## GetAdminInboxes
	List<AdminInbox> inboxes = Connection.GetAdminInboxes();
### Description
 Requests a list of admin inboxes from the admin api endpoint
### Parameters
This method takes no parameters
### Returns
A List\<[AdminInbox](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#admininbox-class)\> objects
## GetAdminInboxSecurity
	List<Security> security = Connection.GetAdminInboxSecurity(1);
### Description
 Returns a specified inboxes security level/object for the authenticated user
### Parameters
> **inboxId** | *integer* - ID of the inbox to return security for
### Returns
A List\<[Security](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#security-class)\> objects
## GetGlobalInboxOptions
	GlobalInboxOptions options = Connection.GetGlobalInboxOptions();
### Description
 Requests the GlobalInboxOptions from the server
### Parameters
This method takes no parameters
### Returns
A [GlobalInboxOptions](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#globalinboxoptions-class) object 
## UpdateGlobalInboxOptions
	options.ShowAll = false;
	GlobalInboxOptions updatedOptions = Connection.UpdateGlobalInboxOptions(options);
### Description
 Updates the global inbox options on the server
### Parameters
> **option** | *[GlobalInboxOptions](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#globalinboxoptions-class)* - The updated global inbox options 
### Returns
A [GlobalInboxOptions](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#globalinboxoptions-class) object 
## CreateInbox
	NewAdminInbox newInbox = new NewAdminInbox("InboxName");
	AdminInbox inbox = Connection.CreateInbox(newInbox);
### Description
Creates a new inbox on the server
### Parameters
> **inbox** | *[NewAdminInbox](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#newadmininbox-class)* - The new inbox to be created
### Returns
A [AdminInbox](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#admininbox-class) object 
## DeleteInbox
	Connection.DeleteInbox(inbox.Id);
### Description
Deletes a specified inbox from the server
### Parameters
> **inboxId** | *integer* - ID of the inbox to be deleted 
### Returns
This method returns no data
# Classes
## InboxList Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **InboxOptions** | *integer* - The global inbox options
 - **Inboxes** | *List\<[Inbox](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#inbox-class)\>* - A list of all inboxes on the server
### Methods
This class contains no methods
## Inbox Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **Count** | *integer* - The document count in the specified inbox
 - **Files** | *List\<[File](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#file-class)\>* - A list of all files in the inbox
 - **Id** | *integer* - ID of the inbox
 - **Name** | *string* - Name of the inbox
 - **Path** | *string* - Local file path of the inbox
 - **Permissions** | *integer* - Inbox permission level for the authenticated user
### Methods
This class contains no methods
## AdminInbox Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **BasePath** | *[BasePath](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#basepath-class)* - The base path of the archive
 - **Id** | *integer* - ID of the inbox
 - **Name** | *string* - Name of the inbox
 - **UniqueName** | *boolean* - When true, server will generate a unique local folder name rather than use the inbox name
### Methods
This class contains no methods
## GlobalInboxOptions Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **ShowAll** | *boolean* - Global inbox option for show all
### Methods
This class contains no methods
## NewAdminInbox Class
*This class inherits from [AdminInbox](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#admininbox-class)*
### Constructor
The constructor for this class takes in one string parameter for name and sets the new inboxes name to the passed in value.

    public NewAdminInbox(string name) 
    { 
    	Name = name;
    }
### Attributes
This class contains no attributes
### Methods
This class contains no methods
## File Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **DateCreated** | *string* - Date/time string file was created
 - **DateModified** | *string* - Date/time string file was last modified
 - **Fields** | *List\<[FieldItem](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#fielditem-class)\>* - List of fields pertaining to the file
 - **FileName** | *string* - The files name 
 - **FileType** | *string* - The files type
 - **NewName** | *boolean* - When true, indicates to the server that the file name has changed
 - **Permissions** | *integer* - File permission level for the authenticated user
### Methods
This class contains no methods
## FieldItem Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **Id** | *integer* - The field ID
 - **Mval** | *List\<string\>* - List of field values (only pertains to multi value fields)
 - **Val** | *string* - The value of the field
### Methods
This class contains no methods
## Security Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **ArchiveId** | *integer* - ID of inbox or archive 
 - **Permissions** | *integer* - The permission level for the authenticated user
 - **Type** | *integer* - Security type
 - **User** | *string* - The authenticated users username
### Methods
This class contains no methods


