#account module

<a name='top'></a>
[Back to module list](API-modules)

1. [changepassword](#accountchangepassword)
1. [info](#accountinfo)


<a name='accountchangepassword'></a>
##account/changepassword

Url: `https://api.glesys.com/account/changepassword`

Method: Only Https **POST**

Required arguments: ***password***

Optional arguments: None

Description: Change the password for this account.

Example: 

    curl -X POST -d "password=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/account/changepassword/

[Back to table of contents.](#top)

<a name='accountinfo'></a>
##account/info

Url: `https://api.glesys.com/account/info`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Provides information about the currently logged in account.

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/account/info/

[Back to table of contents.](#top)

