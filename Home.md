
# Welcome to the Square9APIHelperLibrary wiki

This wiki is still a work in progress, please feel free to come back to this page to see new content as it is added. 

To start using this library add the [.dll](https://github.com/chrisstoll1/Square9APIHelperLibrary/releases) as a reference in your project along with the dependencies, or install the [NuGet](https://www.nuget.org/packages/Square9APIHelperLibrary/) package. 
## Quickstart

1. Add the following using statements to the top of your application

	    using Square9APIHelperLibrary;
	    using Square9APIHelperLibrary.DataTypes;

2. Create a new Square9API object, it will take three parameters for the **Endpoint**, **Username**, and **Password**

	   Square9API Connection = new Square9API(Endpoint, Username, Password);

3. Before you can start interfacing with the API, you must first get a new license from the server by calling the method below

	    Connection.CreateLicense();
4. Once you've obtained a license, you can call other methods in the library as needed. Below is an example of some code that will loop through and print the ID of each database on the server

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

