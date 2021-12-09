
# Introduction
Archives are contained within databases. Each archive has its own index fields and searches. All documents in GlobalSearch with the exception of those contained in inboxes, are contained within archives. 

# Methods
## GetArchives
    ArchiveList archives = Connection.GetArchives(database.Id);
    ArchiveList subArchives = Connection.GetArchives(database.Id, archives.Archives[0].Id);
### Description
 Requests a list of root archives in a database or sub-archives in a parent archive
### Parameters
> **databaseId** | *integer* - The ID of the database to return data from

> **archiveId** | *integer* - Optional: The ID of the parent archive
### Returns
A [ArchiveList](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#archivelist-class) object 
## GetAdminArchives
    List<AdminArchive> archives = Connection.GetAdminArchives(database.Id);
    List<AdminArchive> subArchives = Connection.GetAdminArchives(database.Id, archives[0].Id);
### Description
 Requests a list of AdminArchives in a database or AdminArchives in a parent archive using the admin api endpoint
### Parameters
> **databaseId** | *integer* - The ID of the database to return data from

> **archiveId** | *integer* - Optional: The ID of the parent archive
### Returns
A List\<[AdminArchive](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#adminarchive-class)\> objects 
## GetArchiveFields
    List<Field> fields = Connection.GetArchiveFields(database.Id, archive.Id);
### Description
 Requests a list of fields in a archive
### Parameters
> **databaseId** | *integer* - The ID of the database to return data from

> **archiveId** | *integer* - Optional: The ID of the parent archive
### Returns
A List\<[Field](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#field-class)\> objects 
## CreateArchive
    NewAdminArchive archive = new NewAdminArchive("TestArchiveName"); 
    archive.Fields = new List<int>() { Field1.Id, Field2.Id };
    archive.Parent = parentArchive.Id;
    AdminArchive newArchive = Connection.CreateArchive(database.Id, archive);
### Description
Creates a new archive under a specified database and archive
### Parameters
> **databaseId** | *integer* - The ID of the database to create the archive under

> **archive** | *[NewAdminArchive](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#newadminarchive-class)* - The new archive to be created
### Returns
A [AdminArchive](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#adminarchive-class) object 
## DeleteArchive
    Connection.DeleteArchive(database.Id, archive.Id);
### Description
 Deletes an archive from a database
### Parameters
> **databaseId** | *integer* - The ID of the database to delete the archive from

> **archiveId** | *integer* - The ID of the archive to delete
### Returns
This method returns no data
## UpdateArchive
    archive.Name = "UpdatedArchiveName";
    AdminArchive updatedArchive = Connection.UpdateArchive(database.Id, archive);
### Description
Edits the properties of an archive
### Parameters
> **databaseId** | *integer* - The ID of the database where the archive resides

> **archive** | *[AdminArchive](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#adminarchive-class)* - The updated archive
### Returns
A [AdminArchive](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#adminarchive-class) object 
## GetGlobalArchiveOptions
    GlobalArchiveOptions options = Connection.GetGlobalArchiveOptions(database.Id);
### Description
Requests the global archive options from the specified database on the server
### Parameters
> **databaseId** | *integer* - ID of the database to request options from
### Returns
A [GlobalArchiveOptions](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#globalarchiveoptions-class) object 
## UpdateGlobalArchiveOptions
    options.ShowAll = false;
    GlobalArchiveOptions updatedOptions = Connection.UpdateGlobalArchiveOptions(database.Id, options);
### Description
Updates the GlobalArchive Options for the specified database on the server
### Parameters
> **databaseId** | *integer* - ID of the database to update options on

> **globalArchiveOptions** | *[GlobalArchiveOptions](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#globalarchiveoptions-class)* - The updated global archive options
### Returns
A [GlobalArchiveOptions](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#globalarchiveoptions-class) object 
## RebuildArchiveContentIndex
    Connection.RebuildArchiveContentIndex(database.Id, archive.Id, 1000)
### Description
Sends a number of documents to the queue to be run through content indexing
### Parameters
> **databaseId** | *integer* - ID of the database where the archive resides

> **archiveId** | *integer* - ID of the archive to rebuild documents from

> **count** | *integer* - Number of most recent documents to re-index
### Returns
A bool value
# Classes
## ArchiveList Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **Archives** | *List\<[Archive](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#archive-class)\>* - List of archives
### Methods
This class contains no methods
## Archive Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **Id** | *integer* - The archives ID
 - **Name** | *string* - The Name of the archive
 - **Parent** | *integer* - The parent archives ID
 - **Permissions** | *integer* - The permission level the authenticated user has for the archive (Can be use in conjunction with ArchivePermission)
 - **Properties** | *integer* - Property setting (0 for null, 2 for PDF conversion)
### Methods
This class contains no methods
## AdminArchive Class
*This class inherits from [Archive](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#archive-class)*
### Constructor
The constructor for this class takes no special action
### Attributes
 - **BasePath** | *[BasePath](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#basepath-class)* - The local base path of the archive
 - **CreateBrowse** | *bool* - When true, server will create browse search upon archive creation
 - **Fields** | *List\<integer\>* - List of Field ID's
 - **View** | *[Views](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#views-class)* - The archive view, if required
 - **ContentSearch** | *bool* - When true, server will index archive documents for content search
 - **RevisionControl** | *integer* - Revision control setting (0 for null, 1 for Versioning, 2 for Check-in/Check-out)
 - **ConvertPdf** | *bool* - When true, server will convert all added files to PDF
 - **Notifications** | *[Notification](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#notification-class)* - Archive notification
### Methods
This class contains no methods
## NewAdminArchive Class
*This class inherits from [AdminArchive](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#adminarchive-class)*
### Constructor
The constructor for this class takes in one *string* parameter for name. It sets the Name of the AdminArchive along with the default base path and browse search settings.  
    public NewAdminArchive(string name)
    {
        Name = name;
        BasePath = new BasePath();
        CreateBrowse = true;
    }
### Attributes
This class contains no attributes
### Methods
This class contains no methods
## Field Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **Id** | *integer* - The Field ID
 - **List** | *integer* - List ID if required
 - **ListF1** | *integer* - Dynamic Pick list field dependency 1
 - **ListF2** | *integer* - Dynamic Pick list field dependency 2
 - **Mask** | *string* - Input Mask
 - **Name** | *string* - Field Name
 - **Parent** | *integer* - Depreciated
 - **Prop** | *integer* - Fields have various properties associated with them which can be understood by interpreting the Prop value of a field in the returned data.  
	 - Prop is bitwise value of the following: 
	 - Required - 2 
	 - System Field: Date Entered - 4 
	 - System Field: Indexed By - 8 
	 - System Field: Page Count - 16 
	 - Multi-Value Field - 32 
	 - Field contains Dropdown List - 64
	 - Field contains Dynamic List - 128 
	 - System Field: Last modified By - 256 
	 - Table Field - 512 
	 - System Field: File Type - 1024 
	 - System Field: Read Only - 2048
 - **RegEx** | *string* - Regex input validation
 - **Size** | *integer* - Size of field in Characters
 - **Type** | *integer* - Fields are always one of 4 types:
	 - Character - 1
	 - Integer - 2
	 - Date/Time - 3
	 - Decimal - 4
### Methods
This class contains no methods
## GlobalArchiveOptions Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **ShowAll** | *bool* - ShowAll global archive option
### Methods
This class contains no methods
## BasePath Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **Default** | *bool* - When true, server will use the default archive path instead of the Path parameter (Set to true by default)
 - **Path** | *string* - Path to store archive data
 - **UniqueName** | *bool* - When true, server will use a uniquely generated name for the folder structure, rather than the archive name
### Methods
This class contains no methods
## Views Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **Enabled** | *bool* - Indicates whether views are enabled on a given archive
 - **StatusField** | *integer* - Field ID to use as status field
 - **Values** | *List\<[ViewValues](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#viewvalue-class)\>* - List of values to use in view
### Methods
This class contains no methods
## ViewValue Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **Label** | *string* - Label for view value to use
 - **Value** | *string* - Value the status field must equal to show in view value
 - **Color** | *string* - Hex color code for color the view value should appear as
### Methods
This class contains no methods
## Notification Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **To** | *string* - Email address for notification to be sent to
 - **From** | *string* - Email address for notification to be sent from
 - **Subject** | *string* - Subject the notification email should contain
 - **Message** | *string* - Message the notification email should contain
### Methods
This class contains no methods
## ArchivePermission Class
This class is intended to make dealing with archive permissions simple. You can convert a permission level returned by an archive into a set of boolean variables or vice versa
### Constructor
The constructor for this class takes in one parameter a *integer* value for the permission level. It will take said value and sets the class bool variables according to the permission level. It also stores the permission level under the Level attribute
### Attributes
 - **Level** | *integer* - Permission level
 - **View** | *bool* - View permission
 - **Add** | *bool* - Add permission
 - **ModifyDocument** | *bool* - ModifyDocument permission
 - **Delete** | *bool* - Delete permission
 - **Print** | *bool* - Print permission
 - **Email** | *bool* - Email permission
 - **ExportData** | *bool* - ExportData permission
 - **ExportDocs** | *bool* - ExportDocs permission
 - **ViewInAcrobat** | *bool* - ViewInAcrobat permission
 - **ViewDocHistory** | *bool* - ViewDocHistory permission
 - **ModifyData** | *bool* - ModifyData permission
 - **ModifyAnnotations** | *bool* - ModifyAnnotations permission
 - **LaunchDoc** | *bool* - LaunchDoc permission
 - **LaunchDocCopy** | *bool* - LaunchDocCopy permission
 - **ViewDocRevision** | *bool* - ViewDocRevision permission
 - **PublishRevisions** | *bool* - PublishRevisions permission
 - **ModifyPages** | *bool* - ModifyPages permission
 - **MoveDoc** | *bool* - MoveDoc permission
 - **DeleteBatches** | *bool* - DeleteBatches permission
 - **FullAPIAccess** | *bool* - FullAPIAccess permission
### Methods
 - CalculatePermissionLevel()
	 - This method will calculate the permission level integer based on the boolean variables in the class. It returns nothing, it sets the public int Level to the calculated value.
 - SelectAll()
	 - Sets all permissions to true
 - ClearAll()
	 - Sets all permissions to false
