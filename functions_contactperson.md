#contactperson module

[Back to module list](API-modules)

_List contact persons. This module is deprecated._

##Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

##Functions

<a name='top'></a>

1. [list](#contactpersonlist)


<a name='contactpersonlist'></a>
###contactperson/list

Url: `https://api.glesys.com/contactperson/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all the contact persons for this customer.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/contactperson/list/

[Back to table of contents.](#top)

