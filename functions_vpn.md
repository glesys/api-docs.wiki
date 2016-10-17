#vpn module

[Back to module list](API-modules)

_Set up and handle VPN-accounts._

##Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

##Functions

<a name='top'></a>

1. [listusers](#vpnlistusers)
1. [createuser](#vpncreateuser)
1. [deleteuser](#vpndeleteuser)
1. [edituser](#vpnedituser)


<a name='vpnlistusers'></a>
###vpn/listusers

Url: `https://api.glesys.com/vpn/listusers`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all vpn-users on this account

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/vpn/listusers/

[Back to table of contents.](#top)

<a name='vpncreateuser'></a>
###vpn/createuser

Url: `https://api.glesys.com/vpn/createuser`

Method: Only Https **POST**

Required arguments: ***username*** , ***password***

Optional arguments: None

Description: Create a new vpn-user. Usernames has to be prefixed with your accountname, ex: clxxxxx_vpnuser.

Example: 

    curl -X PATCH --data-urlencode "username=[data]" --data-urlencode "password=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/vpn/createuser/

[Back to table of contents.](#top)

<a name='vpndeleteuser'></a>
###vpn/deleteuser

Url: `https://api.glesys.com/vpn/deleteuser`

Method: Only Https **POST**

Required arguments: ***username***

Optional arguments: None

Description: Delete a vpn-user from this account.

Example: 

    curl -X PATCH --data-urlencode "username=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/vpn/deleteuser/

[Back to table of contents.](#top)

<a name='vpnedituser'></a>
###vpn/edituser

Url: `https://api.glesys.com/vpn/edituser`

Method: Only Https **POST**

Required arguments: ***username***

Optional arguments: ***password*** , ***enabled***

Description: Enable/disable and change password for an vpn-user.

Example: 

    curl -X PATCH --data-urlencode "username=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/vpn/edituser/

[Back to table of contents.](#top)

