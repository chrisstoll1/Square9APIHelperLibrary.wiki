
# Introduction
Each database in GlobalSearch has an ID and is self-contained. Access to all documents begins with targeting the correct database.

# Methods
## GetDatabases

    DatabaseList databases = Connection.GetDatabases();

### Description
Requests a list of databases or a specific database from the server
### Parameters
> **databaseId** | *integer* - Optional: a specific ID of a database to return
### Returns
A [DatabaseList](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Databases#databaselist-class) object
## GetAdminDatabases

    List<AdminDatabase> Databases = Connection.GetAdminDatabases();

### Description
Requests a list of AdminDatabase from the server using the admin api endpoint.
### Parameters
> **databaseId** | *integer* - Optional: a specific ID of a database to return
### Returns
A List\<[AdminDatabase](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Databases#admindatabase-class)\> objects
## CreateDatabase
	AdminDatabase NewDatabase = new NewAdminDatabase("NewTestDatabase");
	AdminDatabase Database = Connection.CreateDatabase(NewDatabase);
### Description
Creates a new database on the server
### Parameters
> **database** | *[AdminDatabase](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Databases#admindatabase-class)* - The new database to be created on the server
### Returns
A [AdminDatabase](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Databases#admindatabase-class) object
## DeleteDatabase

    Connection.DeleteDatabase(Database.Id, true);

### Description
Deletes an existing database from the server
### Parameters
> **databaseId** | *integer* - The ID of the database to be deleted

> **drop** | *boolean* - Optional: Determines if the database should be dropped from SQL (false by default)
### Returns
This method returns no data
## UpdateDatabase

    Database.Name = "DatabaseModified";
    Database = Connection.UpdateDatabase(Database);

### Description
Updates the properties of an existing database on the server
### Parameters
> **database** | *[AdminDatabase](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Databases#admindatabase-class)* - The updated database
### Returns
A [AdminDatabase](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Databases#admindatabase-class) object
## RebuildDatabaseIndex

    Connection.RebuildDatabaseIndex(Database.Id);

### Description
Requests a SQL index rebuild on a specific database
### Parameters
> **databaseId** | *integer* - The ID of the database to rebuild
### Returns
This method returns no data
# Classes
## DatabaseList Class
### Constructor
The constructor for this class takes no special action
### Attributes
- **Databases** | *List\<[Database](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Databases#database-class)\>* - List of databases
### Methods
This class contains no methods
## Database Class
### Constructor
The constructor for this class takes no special action
### Attributes
- **Id** | *integer* - The ID of a database
- **Name** | *string* - The Name of a database
### Methods
This class contains no methods
## AdminDatabase Class
*This class inherits from [Database](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Databases#database-class)*
### Constructor
The constructor for this class take no special action
### Attributes
- **Auth** | *[DBAuth](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Databases#dbauth-class)* - The authentication settings for the database
- **Server** | *string* - The SQL instance the database resides in
### Methods
This class contains no methods
## NewAdminDatabase Class
*This class inherits from [AdminDatabase](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Databases#admindatabase-class)*
### Constructor
The constructor for this class takes in a single parameter for Name, it then sets the Name of the object to the passed in value. It's used to make database creation easier.

    public NewAdminDatabase(string name)
    {
        Name = name;
    }

### Attributes
This class contains no attributes
### Methods
This class contains no methods
## DBAuth Class
### Constructor
The constructor for this class takes no special action
### Attributes
- **Type** | *string* - The type of authentication the database is configured for (default is windows)
- **User** | *string* - The user used for authentication with the database
- **Pass** | *string* - The password used for authentication with the database
### Methods
This class contains no methods


