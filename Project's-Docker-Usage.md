# Prerequisite 
## Docker Installation

Follow the official documentation on the Docker website: https://docs.docker.com/install/

# Setup
## Create PetHome Database

Installing the Database in your docker instance:

~~~ bash    
docker run -e 'ACCEPT_EULA=Y' -e 'SA_PASSWORD=<YourNewStrong!Passw0rd>' --name global_sql_server -p 1433:1433 -d microsoft/mssql-server-linux:latest
~~~

## Setup PetHome Database

Connect the Application to the Docker deployed container.

~~~ json
{
    ...
    "ConnectionStrings": {
        "DefaultConnection": "Server=127.0.0.1;Database=<Database Name>;User Id=sa;Password=<YourNewStrong!Passw0rd>;"
    },
    ...
}
~~~

From the view folder, that contains the application wit the ConnectionString configuration

~~~ bash
dotnet ef database update
~~~

# Working with a Container
Updates the SA Password:

~~~ bash
docker exec -it global_sql_server /opt/mssql-tools/bin/sqlcmd \
   -S localhost -U SA -P '<YourStrong!Passw0rd>' \
   -Q 'ALTER LOGIN SA WITH PASSWORD="<YourNewStrong!Passw0rd>"'
~~~

Run bash in context of Container:

~~~ bash
sudo docker exec -it global_sql_server "bash"
~~~

In the container use this command to run SQL commands against it:

~~~ bash
# In the context of the container
/opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P '<YourNewStrong!Passw0rd>'
~~~

# References

Microsoft Documentation: https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker?view=sql-server-2017&pivots=cs1-bash