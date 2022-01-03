
# Introduction
Searches are used to retrieve documents from archives

# Methods
## GetSearches

	List<Search> searches = Connection.GetSearches(databaseId, archiveId, searchId);

### Description
Requests a list of searches from the server for either a specific database, archive, or individual search
### Parameters
> **databaseId** | *integer* - The database ID to return searches from

> **archiveId** | *integer* - Optional: The archive ID to return searches from

> **searchId** | *integer* - Optional: The search ID of the search to return
### Returns
A List\<[Search](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#search-class)\> objects
## GetSearchResults
	Search search = Connection.GetSearches(databaseId, searchId: 20)[0];
	search.Detail[0].Val = "test";
	search.Detail[1].Val = "10/29/2020";
	Result results = Connection.GetSearchResults(databaseId, search);
### Description
Returns results from a search
### Parameters
> **databaseId** | *integer* - The database ID to run the search on

> **search** | *[Search](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#search-class)* - The search to run against the server

> **page** | *integer* - The page of results to return

> **recordsPerPage** | *integer* - How many records should be returned per page
### Returns
A [Result](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#result-class) object 
## GetSearchCount

	ArchiveCount results = Connection.GetSearchCount(databaseId, search);

### Description
Returns document count from a search
### Parameters
> **databaseId** | *integer* - The database ID to run the search on

> **search** | *[Search](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#search-class)* - The search to run against the server

> **page** | *integer* - The page of results to return

> **recordsPerPage** | *integer* - How many records should be returned per page
### Returns
A [ArchiveCount](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#archivecount-class) object 
## CreateSearch
	NewAdminSearch newSearch = new NewAdminSearch("Test Search");
	newSearch.AddParameter(fieldId, "contains", "Date:");
	newSearch.Parent = archiveId;
	newSearch.Archives.Add(archiveId);
	AdminSearch search = Connection.CreateSearch(databaseId, newSearch);
### Description
Creates a new search on the server
### Parameters
> **databaseId** | *integer* - The ID of the database to create the search under

> **search** | *[NewAdminSearch](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#newadminsearch-class)* - The new search to create on the server
### Returns
A [AdminSearch](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#adminsearch-class) object 
## DeleteSearch
	Connection.DeleteSearch(databaseId, search.Id);
### Description
Deletes a search from the server
### Parameters
> **databaseId** | *integer* - The ID of the database to delete the search from

> **searchId** | *integer* - The ID of the search to delete
### Returns
This method returns no data 
## UpdateSearch
	AdminSearch updatedSearch = Connection.UpdateSearch(databaseId, search);
### Description
Updates the parameters of a search on the server
### Parameters
> **databaseId** | *integer* - The ID of the database to create the search under

> **search** | *[AdminSearch](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#adminsearch-class)* - The search to update on the server
### Returns
A [AdminSearch](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#adminsearch-class) object 
## GetAdminSearches
	List<AdminSearch> searches = Connection.GetAdminSearches(databaseId, searchId);
### Description
Returns a list of admin searches from the server
### Parameters
> **databaseId** | *integer* - The database ID to return searches from

> **searchId** | *integer* - Optional: The ID of the search to return
### Returns
A List\<[AdminSearch](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#adminsearch-class)\> object 

# Classes
## Search Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **Id** | *integer* - Search ID
 - **Parent** | *integer* - Search Parent Archive
 - **Name** | *string* - Name of the search
 - **Hash** | *string* - Search Hash 
 - **Props** | *integer* - Search properties
 - **Fuzzy** | *integer* - Indicates whether fuzzy is enabled
 - **Settings** | *integer* - Search settings
 - **Grouping** | *string* - Search Grouping settings
 - **Archives** | *List\<[Archive](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#archive-class)\>* - List of archives the search applies to 
 - **Detail** | *List\<[SearchDetail](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#searchdetail-class)\>* - List of search details 
### Methods
This class contains no methods

## AdminSearch Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **Id** | *integer* - Search ID
 - **Name** | *string* - Search Name
 - **Parent** | *integer* - Search parent archive ID
 - **AdvancedGrouping** | *string* - Search grouping settings
 - **GrantAll** | *boolean* - Determins if everyone should have access to this search by default
 - **ImageXChange** | *boolean* - Determins if this search should be used by ImageXChange
 - **MultiValue** | *boolean* - Determins if this search is a multi value search
 - **DisplayViewTabs** | *boolean* - Determins if this search should display view tabs
 - **UseTime** | *boolean* - depreciated
 - **Archives** | *List\<integer\>* - List of archive ID's the search should include
 - **ContentSearch** | *[ContentSearch](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#contentsearch-class)* - Content search settings
 - **Parameters** | *List\<[SearchParameter](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#searchparameter-class)\>* - List of search parameters 
### Methods
This class contains no methods

## NewAdminSearch Class
*This class inherits from [AdminSearch](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Searches#adminsearch-class)*
### Constructor
The constructor for this class takes a parameter for name and sets the name of the search based on the value passed in 
### Attributes
This class contains no attributes
### Methods
 - AddParameter(int fieldId, string condition, string prompt) 

## ArchiveCount Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **ArchiveId** | *integer* - Archive ID 
 - **Count** | *integer* - Document count returned from search
### Methods
This class contains no methods

## Result Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **Count** | *integer* - Document Count returned by search
 - **Docs** | *List\<Doc\>* - List of documents returned by search
 - **Fields** | *List\<[Field](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Archives#field-class)\>* - List of fields included in search
 - **FolderOptions** | *string* - search folder options
 - **PdfConvertStatus** | *boolean* - PDF convert status for search
 - **Terms** | *boolean* - search terms
 - **WokflowStatus** | *integer* - Workflow status
### Methods
This class contains no methods

## SearchDetail Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **Id** | *integer* - Search Detail ID
 - **Fid** | *integer* - Field ID
 - **ListId** | *integer* - List ID
 - **Parent** | *integer* - Parent Archive
 - **Operator** | *integer* - Indicates which operator the detail uses
 - **Prompt** | *string* - Indicates the prompt the detail uses
 - **Val** | *string* - Prompt Value
 - **Prop** | *integer* - Search properties value
### Methods
This class contains no methods

## ContentSearch Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **Enabled** | *boolean* - Indicates whether Content Search is enabled
 - **Phonics** | *boolean* - Indicates whether Phonics is enabled
 - **Stemming** | *boolean* - Indicates whether Stemming is enabled
 - **Fuzziness** | *boolean* - Indicates whether Fuzziness is enabled
 - **FuzzinessValue** | *integer* - Indicates the Fuzziness value
### Methods
This class contains no methods

## SearchParameter Class
### Constructor
The constructor for this class takes no special action
### Attributes
 - **Id** | *integer* - Parameter ID
 - **Field** | *integer* - Field ID
 - **Condition** | *string* - Search condition (contains, equals) 
 - **Prompt** | *string* - Search prompt
### Methods
This class contains no methods

