#network module

[Back to module list](API-modules)

_Set up and manage Networks._

##Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

##Functions

<a name='top'></a>

1. [list](#networklist)
1. [details](#networkdetails)
1. [create](#networkcreate)
1. [delete](#networkdelete)
1. [edit](#networkedit)


<a name='networklist'></a>
###network/list

Url: `https://api.glesys.com/network/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List your networks.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/network/list/

[Back to table of contents.](#top)

<a name='networkdetails'></a>
###network/details

Url: `https://api.glesys.com/network/details`

Method: Both Https **POST** and **GET**

Required arguments: ***networkid***

Optional arguments: None

Description: Details for a specific network

Example: 

    curl -X PATCH --data-urlencode "networkid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/network/details/

[Back to table of contents.](#top)

<a name='networkcreate'></a>
###network/create

Url: `https://api.glesys.com/network/create`

Method: Only Https **POST**

Required arguments: ***datacenter*** , ***description***

Optional arguments: None

Description: Create a network

Example: 

    curl -X PATCH --data-urlencode "datacenter=[data]" --data-urlencode "description=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/network/create/

[Back to table of contents.](#top)

<a name='networkdelete'></a>
###network/delete

Url: `https://api.glesys.com/network/delete`

Method: Only Https **POST**

Required arguments: ***networkid***

Optional arguments: None

Description: Delete a network

Example: 

    curl -X PATCH --data-urlencode "networkid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/network/delete/

[Back to table of contents.](#top)

<a name='networkedit'></a>
###network/edit

Url: `https://api.glesys.com/network/edit`

Method: Only Https **POST**

Required arguments: ***networkid***

Optional arguments: ***description***

Description: Edit a network

Example: 

    curl -X PATCH --data-urlencode "networkid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/network/edit/

[Back to table of contents.](#top)

