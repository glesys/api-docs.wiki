#testaccount module

[Back to module list](API-modules)

_Manage testaccounts that can be used to test the api, for free._

##Authentication

* apikey: no
* user login
    * username: yes
    * cloudaccount: no
    * customernumber: no
* anonymous: no

##Functions

<a name='top'></a>

1. [show](#testaccountshow)
1. [create](#testaccountcreate)


<a name='testaccountshow'></a>
###testaccount/show

Url: `https://api.glesys.com/testaccount/show`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get information about the current users testaccount. Username is null if no testaccount has been created for this user.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/testaccount/show/

[Back to table of contents.](#top)

<a name='testaccountcreate'></a>
###testaccount/create

Url: `https://api.glesys.com/testaccount/create`

Method: Only Https **POST**

Required arguments: None

Optional arguments: None

Description: Create a new testaccount for the currently logged in user.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/testaccount/create/

[Back to table of contents.](#top)

