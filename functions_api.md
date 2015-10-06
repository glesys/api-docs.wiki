#api module

[Back to module list](API-modules)

_Information about the GleSYS API, such as service information._

##Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

##Functions

<a name='top'></a>

1. [maintenance](#apimaintenance)
1. [serviceinfo](#apiserviceinfo)
1. [listfunctions](#apilistfunctions)


<a name='apimaintenance'></a>
###api/maintenance

Url: `https://api.glesys.com/api/maintenance`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of GleSYS services that are in maintenance mode.

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/api/maintenance/

[Back to table of contents.](#top)

<a name='apiserviceinfo'></a>
###api/serviceinfo

Url: `https://api.glesys.com/api/serviceinfo`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Service information. This is also available on drift.glesys.se.

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/api/serviceinfo/

[Back to table of contents.](#top)

<a name='apilistfunctions'></a>
###api/listfunctions

Url: `https://api.glesys.com/api/listfunctions`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all functions in the api

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/api/listfunctions/

[Back to table of contents.](#top)

