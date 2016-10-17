#networkadapter module

[Back to module list](API-modules)

_Set up and handle network adapters._

##Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

##Functions

<a name='top'></a>

1. [details](#networkadapterdetails)
1. [create](#networkadaptercreate)
1. [edit](#networkadapteredit)
1. [delete](#networkadapterdelete)


<a name='networkadapterdetails'></a>
###networkadapter/details

Url: `https://api.glesys.com/networkadapter/details`

Method: Both Https **POST** and **GET**

Required arguments: ***networkadapterid***

Optional arguments: None

Description: Details for a network adapter.

Example: 

    curl -X PATCH --data-urlencode "networkadapterid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/networkadapter/details/

[Back to table of contents.](#top)

<a name='networkadaptercreate'></a>
###networkadapter/create

Url: `https://api.glesys.com/networkadapter/create`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***bandwidth*** , ***adaptertype*** , ***networkid***

Description: Create a network adapter.

Example: 

    curl -X PATCH --data-urlencode "serverid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/networkadapter/create/

[Back to table of contents.](#top)

<a name='networkadapteredit'></a>
###networkadapter/edit

Url: `https://api.glesys.com/networkadapter/edit`

Method: Only Https **POST**

Required arguments: ***networkadapterid***

Optional arguments: ***bandwidth*** , ***networkid***

Description: Edit a network adapter.

Example: 

    curl -X PATCH --data-urlencode "networkadapterid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/networkadapter/edit/

[Back to table of contents.](#top)

<a name='networkadapterdelete'></a>
###networkadapter/delete

Url: `https://api.glesys.com/networkadapter/delete`

Method: Only Https **POST**

Required arguments: ***networkadapterid***

Optional arguments: None

Description: Delete a network adapter.

Example: 

    curl -X PATCH --data-urlencode "networkadapterid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/networkadapter/delete/

[Back to table of contents.](#top)

