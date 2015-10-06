#changelog module

[Back to module list](API-modules)

_Changelogs for services related to the API._

##Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: yes

##Functions

<a name='top'></a>

1. [api](#changelogapi)
1. [controlpanel](#changelogcontrolpanel)


<a name='changelogapi'></a>
###changelog/api

Url: `https://api.glesys.com/changelog/api`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Returns the changelog for api (https://api.glesys.com)

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/changelog/api/

[Back to table of contents.](#top)

<a name='changelogcontrolpanel'></a>
###changelog/controlpanel

Url: `https://api.glesys.com/changelog/controlpanel`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Returns the changelog for glesys controlpanel (https://customer.glesys.com)

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/changelog/controlpanel/

[Back to table of contents.](#top)

