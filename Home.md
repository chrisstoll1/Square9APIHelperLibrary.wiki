
# Welcome to the Square9APIHelperLibrary wiki

This wiki is still a work in progress, please feel free to come back to this page to see new content as it is added. 

To start using this library add the [.dll](https://github.com/chrisstoll1/Square9APIHelperLibrary/releases) as a reference in your project along with the dependencies, or install the [NuGet](https://www.nuget.org/packages/Square9APIHelperLibrary/) package. 
# Quickstart

1. Add the following using statements to the top of your application

	    using Square9APIHelperLibrary;
	    using Square9APIHelperLibrary.DataTypes;

2. Create a new [Square9API](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki#square9api-class) object, it will take three [parameters](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki#parameters) for the **Endpoint**, **Username**, and **Password**

	   Square9API Connection = new Square9API(Endpoint, Username, Password);

3. Before you can start interfacing with the API, you must first get a license from the server by calling the [CreateLicense](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Licenses#createlicense) method

	    Connection.CreateLicense();
4. In this example, we will loop through and print the ID of each database on the server

	    DatabaseList databases = Connection.GetDatabases();
    
	    foreach (Database database in databases.Databases)
	    {
	        Console.WriteLine(database.Id);
	    }
5. Once you are done with your connection, it is best practice to delete the license on the server to free it up for anyone who may need it 

	    Connection.DeleteLicense();

# Square9API Class

    Square9API Connection = new Square9API(Endpoint, Username, Password);

## Constructor
The constructor for this class sets the ApiClient attribute to a new RestSharp.RestClient, based on the passed in **endpoint**, **username**, and **password**
### Parameters
> **endpoint** | *string* - The path to Square9API, must be formatted as the following "*http://{mywebsite}/Square9API*"

> **username** | *string* - The username of the account to authenticate with

> **password** | *string* - The password of the account to authenticate with
## Attributes
 - **ApiClient** | *RestClient* - Rest API Connection, used to make requests to the server
 - **Default** | *string* - The default SQL instance returned by the server (loaded everytime a new license is created)
 - **License** | *License* - Cached license, contains connection information
## Methods
A list of all methods in the Square9API Class 
 - IsAdmin()
 - GetDefault()
 - GetUsername()
 - UpdateEmailOptions(int, EmailServer)
 - GetEmailOptions(int)
 - CreateStamp(Stamp)
 - GetStamps()
 - DeleteStamp(Stamp)
 - GetRegistration()
 - RequestWebRegistration(string, string)
 - ManualRegistration(string, string, string)
 - [CreateLicense](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Licenses#createlicense)()
 - [DeleteLicense](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Licenses#deletelicense)([\[License\]](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Licenses#license-class))
 - [GetLicenses](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Licenses#getlicenses)()
 - [ReleaseLicense](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Licenses#releaselicense)([License](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Licenses#license-class), [bool])
 - [ReleaseAllLicenses](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Licenses#releasealllicenses)([bool])
 - [GetDatabases](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Databases#getdatabases)([int])
 - [GetAdminDatabases](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Databases#getadmindatabases)([int])
 - [CreateDatabase](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Databases#createdatabase)([AdminDatabase](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Databases#admindatabase-class))
 - [UpdateDatabase](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Databases#updatedatabase)([AdminDatabase](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Databases#admindatabase-class))
 - [DeleteDatabase](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Databases#deletedatabase)(int, [bool])
 - [RebuildDatabaseIndex](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Databases#rebuilddatabaseindex)(int)
 - [GetArchives](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#getarchives)(int, [int])
 - [GetAdminArchives](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#getadminarchives)(int, [int])
 - [GetArchiveFields](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#getarchivefields)(int, int)
 - [CreateArchive](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#createarchive)(int, [NewAdminArchive](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#newadminarchive-class))
 - [DeleteArchive](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#deletearchive)(int, int)
 - [UpdateArchive](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#updatearchive)(int, [AdminArchive](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#adminarchive-class))
 - [GetGlobalArchiveOptions](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#getglobalarchiveoptions)(int)
 - [UpdateGlobalArchiveOptions](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#updateglobalarchiveoptions)(int, [GlobalArchiveOptions](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#globalarchiveoptions-class))
 - [RebuildArchiveContentIndex](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#rebuildarchivecontentindex)(int, int, [int])
 - [GetSearches](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#getsearches)(int, [int], [int])
 - [GetSearchResults](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#getsearchresults)(int, [Search](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#search-class), [int], [int], [int], [int], [int])
 - [GetSearchCount](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#getsearchcount)(int, [Search](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#search-class), [int], [int], [int], [int], [int])
 - [CreateSearch](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#createsearch)(int, [NewAdminSearch](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#newadminsearch-class))
 - [DeleteSearch](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#deletesearch)(int, int)
 - [UpdateSearch](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#updatesearch)(int, [AdminSearch](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#adminsearch-class))
 - [GetAdminSearches](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#getadminsearches)(int, [int])
 - [GetInboxes](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#getinboxes)()
 - [GetInbox](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#getinbox)(int)
 - [GetAdminInboxes](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#getadmininboxes)()
 - [GetAdminInboxSecurity](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#getadmininboxsecurity)(int)
 - [GetGlobalInboxOptions](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#getglobalinboxoptions)()
 - [UpdateGlobalInboxOptions](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#updateglobalinboxoptions)([GlobalInboxOptions](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#globalinboxoptions-class))
 - [CreateInbox](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#createinbox)([NewAdminInbox](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#newadmininbox-class))
 - [DeleteInbox](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Inboxes#deleteinbox)(int)
 - GetFields(int, [int])
 - CreatField(int, NewAdminField)
 - UpdateField(int, AdminField)
 - DeleteField(int, int)
 - GetTableField(int, int)
 - GetTableFields(int)
 - CreateTableField(int, NewAdminTableField)
 - UpdateTableField(int, AdminTableField)
 - DeleteTableField(int, int)
 - GetList(int, int)
 - GetLists(int)
 - CreateList(int, NewAdminList)
 - UpdateList(int, AdminList)
 - DeleteList(int, int)
 - LoadAssemblyList(int, AdminList)
 - GetArchiveDocumentMetadata(int, int, Doc)
 - GetInboxDocumentDetails(int, File)
 - GetArchiveDocumentFile(int, int, Doc, [string])
 - GetInboxDocumentFile(int, File, [string])
 - GetArchiveDocumentThumbnail(int, int, Doc, [string], [int], [int])
 - UpdateDocumentIndexData(int, int, Doc)
 - UploadDocument(string)
 - ImportArchiveDocument(int, int, NewFile, [bool])
 - ImportInboxDocument(int, FileDetails)
 - IndexInboxDocument(int, int, int, File, [List<FileField\>])
 - ExportDocument(int, int, List<FileExport\>, [string])
 - DeleteArchiveDocument(int, int, Doc)
 - DeleteInboxDocument(int, File)
 - TransferArchiveDocument(int, int, int, Doc, [bool])
 - TransferInboxDocument(int, int, int, File, [bool])
 - GetDocumentRevisions(int, int, Doc)
 - GetDocumentQueue(int, int, Doc)
 - FireDocumentQueueAction(int, int, Doc, Action)
 - GetSecuredUsersAndGroups()
 - GetUnsecuredUsersAndGroups()
 - GetTreeStructure()
 - GetUserArchivePermissions(int, int, string)
 - GetUserSearchProperties(int, string)
 - SetArchiveSecurity(ArchiveSecurity)
 - SetDatabaseSecurity(DatabaseSecurity)
 - SetSearchSecurity(SearchSecurity)
 - SetSearchProperties(SearchSecurity)
 - CreateUser(User)
 - DeleteUser(User)
 - UpdateUser(User)
 - CreateGroup(Group)
 - DeleteGroup(Group)
 - UpdateGroup(Group)
 - GetGroups()

