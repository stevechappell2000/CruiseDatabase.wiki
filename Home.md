[Plugin Basics](https://github.com/stevechappell2000/cruise/wiki/Plugin-Basics)


The CuiseDatabase plugin provides a JDBC connection via Hikari to whatever backend sql database you need to connect with. The Core Service Engine (CSE) acts as the plugins orchestration engine and you can learn more about it [here.](https://github.com/stevechappell2000/cruise/wiki/Cruise-Service-Engine) This document is only going to focus on this specific plugin.

The Cruise Database supports the following actions:
<ul>
<li>Select
<li>Update
<li>insert
<li>delete
<li>cDBCreatePool
<li>cDBGetPoolInfo
<li>cDBGetTableInfo
</ul>
<b>*NOTE: <i>The order of service parameters is not important.</i></b>

Before you can perform any database activities, you must first define the database connection pool using the <b>cDBCreatePool</b> action. Below is a sample set of service parameters for creating a pool.

````
      "parameters": {
        "pluginName": "CruiseDatabase",
        "action": "cDBCreatePool",
        "service": "CreatePoolService",
        "poolName": "MyPool",
        "config_DriverClassName": "org.mariadb.jdbc.Driver",
        "config_jdbcUrl": "jdbc:mysql://my.database.uri/CruiseSample",
        "config_username": "admin",
        "config_password": "xxxxxxxxx",
        "config_maximumPoolSize": "25",
        "config_minimumIdle": "5"
      }
````
The <b>poolName</b> parameter is how you will access the pool for all subsequent database actions. Once created the database pool remains active until the engine is shutdown. Subsequent calls to <b>cDBCreatePool</b> with the same poolName will be ignored and the existing pool will remain. There is no harm in combining this service call with all other calls and is in fact recommended to insure that the pool exists before you take any further actions.

Sample Select
````
    {
      "parameters": {
        "pluginName": "CruiseDatabase",
        "action": "cDBCreatePool",
        "service": "CreatePoolService",
        "poolName": "MyPool",
        "config_DriverClassName": "org.mariadb.jdbc.Driver",
        "config_jdbcUrl": "jdbc:mysql://my.database.uri/CruiseSample",
        "config_username": "admin",
        "config_password": "xxxxxxxxx",
        "config_maximumPoolSize": "25",
        "config_minimumIdle": "5"
      }
    },
    {
      "parameters": {
        "execute": true,
        "pluginName": "CruiseDatabase",
        "action": "select",
        "service": "selectCustomers",
        "poolName": "MyPool",
        "tableName": "customer"
      }
    }
````
In the call above, we again call the <b>cDBCreatePool</b> to insure we have a connection, then we do the select. If the connection pool already exists, this call is ignored. Since the select is then performed on the pool identified by the <b>poolName</b> parameter and executed. In this case, all the records from the table will be returned.

To filter the records returned, you will need to include additional parameters. If, for example, this table contained a column named <b>FIRSTNAME</b> we could filter on names starting with the letter 's' by doing the following;

````
    {
      "parameters": {
        "execute": true,
        "pluginName": "CruiseDatabase",
        "action": "select",
        "service": "selectCustomers",
        "poolName": "MyPool",
        "FIRSTNAME" : "s%"
        "tableName": "customer"
      }
````

