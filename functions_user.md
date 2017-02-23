#user module

[Back to module list](API-modules)

_Log in/out and manage the currently logged in user._

##Authentication

* apikey: no
* user login
    * username: yes
    * cloudaccount: no
    * customernumber: no
* anonymous: no

##Functions

<a name='top'></a>

1. [register](#userregister)
1. [details](#userdetails)
1. [edit](#useredit)
1. [addphonenumber](#useraddphonenumber)
1. [removephonenumber](#userremovephonenumber)
1. [login](#userlogin)
1. [logout](#userlogout)
1. [enabletwofactor](#userenabletwofactor)
1. [disabletwofactor](#userdisabletwofactor)
1. [changepassword](#userchangepassword)
1. [searchdata](#usersearchdata)


<a name='userregister'></a>
###user/register

Url: `https://api.glesys.com/user/register`

Method: Both Https **POST** and **GET**

Required arguments: ***name*** , ***username*** , ***password***

Optional arguments: ***personalid***

Description: Register a new user.

Example: 

    curl -X POST --data-urlencode "name=[data]" --data-urlencode "username=[data]" --data-urlencode "password=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/user/register/

[Back to table of contents.](#top)

<a name='userdetails'></a>
###user/details

Url: `https://api.glesys.com/user/details`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get information about the currently logged in user. Username, name, twofactor method and more.

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/user/details/

[Back to table of contents.](#top)

<a name='useredit'></a>
###user/edit

Url: `https://api.glesys.com/user/edit`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***name***

Description: Update information about the current user.

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/user/edit/

[Back to table of contents.](#top)

<a name='useraddphonenumber'></a>
###user/addphonenumber

Url: `https://api.glesys.com/user/addphonenumber`

Method: Only Https **POST**

Required arguments: ***phonenumber***

Optional arguments: ***description***

Description: Add a phonenumber to the user.

Example: 

    curl -X POST --data-urlencode "phonenumber=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/user/addphonenumber/

[Back to table of contents.](#top)

<a name='userremovephonenumber'></a>
###user/removephonenumber

Url: `https://api.glesys.com/user/removephonenumber`

Method: Only Https **POST**

Required arguments: ***id***

Optional arguments: None

Description: Remove a phonenumber from the user.

Example: 

    curl -X POST --data-urlencode "id=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/user/removephonenumber/

[Back to table of contents.](#top)

<a name='userlogin'></a>
###user/login

Url: `https://api.glesys.com/user/login`

Method: Only Https **POST**

Required arguments: ***username*** , ***password***

Optional arguments: ***otp*** , ***ip***

Description: This function is used to login with an username and password.
If twofactor authentication is enabled, an authentication token is required.
You will be provided with an temporary api-key that can be used together with any of the accounts that is listed in the account.
One of these accounts and the api-key can be used as authentication for subsequent api requests.
Script that needs to use the api should generally not use this. Using non-temporary api-keys created through the Control Panel
is far better for that usecase as they don't require you to share your password and OTP-devices and can be limited to accept
connections from just a few ip adresses and can limit which functions they can be used with.

Example: 

    curl -X POST --data-urlencode "username=[data]" --data-urlencode "password=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/user/login/

[Back to table of contents.](#top)

<a name='userlogout'></a>
###user/logout

Url: `https://api.glesys.com/user/logout`

Method: Only Https **POST**

Required arguments: None

Optional arguments: None

Description: Destroy the current user session.

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/user/logout/

[Back to table of contents.](#top)

<a name='userenabletwofactor'></a>
###user/enabletwofactor

Url: `https://api.glesys.com/user/enabletwofactor`

Method: Only Https **POST**

Required arguments: ***method*** , ***secret*** , ***verification***

Optional arguments: None

Description: Enable twofactor authentication for the currently logged in user.

Example: 

    curl -X POST --data-urlencode "method=[data]" --data-urlencode "secret=[data]" --data-urlencode "verification=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/user/enabletwofactor/

[Back to table of contents.](#top)

<a name='userdisabletwofactor'></a>
###user/disabletwofactor

Url: `https://api.glesys.com/user/disabletwofactor`

Method: Only Https **POST**

Required arguments: ***password*** , ***otp***

Optional arguments: None

Description: Disable twofactor authentication for the currently logged in user.

Example: 

    curl -X POST --data-urlencode "password=[data]" --data-urlencode "otp=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/user/disabletwofactor/

[Back to table of contents.](#top)

<a name='userchangepassword'></a>
###user/changepassword

Url: `https://api.glesys.com/user/changepassword`

Method: Only Https **POST**

Required arguments: ***currentpassword*** , ***newpassword***

Optional arguments: ***otp***

Description: Change password for the currently logged in user. This require otp-authentication if it is enabled for the user.

Example: 

    curl -X POST --data-urlencode "currentpassword=[data]" --data-urlencode "newpassword=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/user/changepassword/

[Back to table of contents.](#top)

<a name='usersearchdata'></a>
###user/searchdata

Url: `https://api.glesys.com/user/searchdata`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a dataset for service entites on the projects and organizations this user has access to. This dataset can be used for searches.

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/user/searchdata/

[Back to table of contents.](#top)

