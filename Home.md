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
The <b>poolName</b> parameter is how you will access the pool for all subsequent database actions. Once created the database pool remains active until the engine is shutdown. Subsequent calls to create pool with the same poolName will be ignored and the existing pool will remain.

