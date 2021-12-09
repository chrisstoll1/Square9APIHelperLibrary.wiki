
# Introduction
Licenses are used to authenticate with the Square9API. Each license contains a token, which is passed into each request. By default, the Square9API class will cache any new license that is created and use that for requests.

# Methods
## CreateLicense

    Connection.CreateLicense();

### Description
Requests a new license from the server. Caches the returned license as a public variable named License. Also requests the default SQL instance from the server and caches this value under a variable named Default. 
### Parameters
This method takes no parameters
### Returns
A [License](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Licenses#license-class) object 
## DeleteLicense

    Connection.DeleteLicense();

### Description
Requests for a license to be deleted from the server. Also deletes the locally cached license.
### Parameters

> **license** | *[License](https://github.com/chrisstoll1/Square9APIHelperLibrary/wiki/Licenses#license-class)* - Optional, a specific license to delete.

### Returns
This method returns no data
# Classes
## License Class
### Constructor
The constructor for this class takes no special action
### Attributes

 - **AuthServer** | *string* - Your Domain
 - **DateAccessed** | *DateTime* - The day and time the server was accessed
 - **DateCreated** | *DateTime* - The day and time the license was created
 - **Domain** | *string* - Your Domain 
 - **IPAddress** | *string* - Your IP Address 
 - **Reg** | *integer* - Registration status (0 for unregistered, 1 for registered)
 - **Token** | *string* - Token used for authentication
 - **Type** | *integer* - Permission type (1 for full access, 2 for web only full license, and 4 for web only read only)
 - **Username** | *string* - Username of the authenticated account
### Methods
This class contains no methods
 



