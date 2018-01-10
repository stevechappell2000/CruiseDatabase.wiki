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