#sshkey module

[Back to module list](API-modules)

_Module for managing SSH keys that can be used for GleSYS servers._

##Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

##Functions

<a name='top'></a>

1. [add](#sshkeyadd)
1. [list](#sshkeylist)
1. [remove](#sshkeyremove)


<a name='sshkeyadd'></a>
###sshkey/add

Url: `https://api.glesys.com/sshkey/add`

Method: Only Https **POST**

Required arguments: ***sshkey*** , ***description***

Optional arguments: None

Description: Add public sshkey to your account which can be used when deploying new servers.

Example: 

    curl -X PATCH --data-urlencode "sshkey=[data]" --data-urlencode "description=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/sshkey/add/

[Back to table of contents.](#top)

<a name='sshkeylist'></a>
###sshkey/list

Url: `https://api.glesys.com/sshkey/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List your saved sshkeys.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/sshkey/list/

[Back to table of contents.](#top)

<a name='sshkeyremove'></a>
###sshkey/remove

Url: `https://api.glesys.com/sshkey/remove`

Method: Only Https **POST**

Required arguments: ***sshkeyids***

Optional arguments: None

Description: Remove specified sshkey.

Example: 

    curl -X PATCH --data-urlencode "sshkeyids=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/sshkey/remove/

[Back to table of contents.](#top)

