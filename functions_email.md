#email module

[Back to module list](API-modules)

_Functions for managing email account and email aliases on domains._

##Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

##Functions

<a name='top'></a>

1. [overview](#emailoverview)
1. [globalquota](#emailglobalquota)
1. [list](#emaillist)
1. [editaccount](#emaileditaccount)
1. [delete](#emaildelete)
1. [createaccount](#emailcreateaccount)
1. [quota](#emailquota)
1. [createalias](#emailcreatealias)
1. [editalias](#emaileditalias)
1. [costs](#emailcosts)


<a name='emailoverview'></a>
###email/overview

Url: `https://api.glesys.com/email/overview`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Returns a overview of all domains and count of emailaccounts and alias.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/email/overview/

[Back to table of contents.](#top)

<a name='emailglobalquota'></a>
###email/globalquota

Url: `https://api.glesys.com/email/globalquota`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***globalquota***

Description: Enables the user to set and get the global quota. The global quota is the total amount of space that is allowed to be allocated to email accounts. The globalquota argument should be in MB.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/email/globalquota/

[Back to table of contents.](#top)

<a name='emaillist'></a>
###email/list

Url: `https://api.glesys.com/email/list`

Method: Both Https **POST** and **GET**

Required arguments: ***domainname***

Optional arguments: ***filter***

Description: Gets a list of all accounts and aliases of a domain with full details. It is also
        possible to filter the results by setting the optional filter parameter to an existing alias or account. Example:
        user@example.com.
        Please note that if you are getting the list using HTTP GET, you need to escape the @ in the filter (@ == %40).

Example: 

    curl -X PATCH --data-urlencode "domainname=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/email/list/

[Back to table of contents.](#top)

<a name='emaileditaccount'></a>
###email/editaccount

Url: `https://api.glesys.com/email/editaccount`

Method: Only Https **POST**

Required arguments: ***emailaccount***

Optional arguments: ***antispamlevel*** , ***antivirus*** , ***password*** , ***autorespond*** , ***autorespondsaveemail*** , ***autorespondmessage*** , ***quota*** , ***rejectspam***

Description: Edit an email account and change things like quota, password, autoresponse and antispam level.
    Allowed values for antispam is 0-5. Quota is in MB. Set rejectspam to completely reject spam instead of just marking it as spam(defaults to false).

Example: 

    curl -X PATCH --data-urlencode "emailaccount=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/email/editaccount/

[Back to table of contents.](#top)

<a name='emaildelete'></a>
###email/delete

Url: `https://api.glesys.com/email/delete`

Method: Only Https **POST**

Required arguments: ***email***

Optional arguments: None

Description: Delete an email-account or alias.

Example: 

    curl -X PATCH --data-urlencode "email=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/email/delete/

[Back to table of contents.](#top)

<a name='emailcreateaccount'></a>
###email/createaccount

Url: `https://api.glesys.com/email/createaccount`

Method: Only Https **POST**

Required arguments: ***emailaccount*** , ***password***

Optional arguments: ***antispamlevel*** , ***antivirus*** , ***autorespond*** , ***autorespondsaveemail*** , ***autorespondmessage*** , ***quota*** , ***rejectspam***

Description: Create an email account. Allowed values for antispam is 0-5. Set rejectspam to completely reject spam instead of just marking it as spam (defaults to false).

Example: 

    curl -X PATCH --data-urlencode "emailaccount=[data]" --data-urlencode "password=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/email/createaccount/

[Back to table of contents.](#top)

<a name='emailquota'></a>
###email/quota

Url: `https://api.glesys.com/email/quota`

Method: Both Https **POST** and **GET**

Required arguments: ***emailaccount***

Optional arguments: None

Description: Gets quota information about an account. How much is being used and how much is available.

Example: 

    curl -X PATCH --data-urlencode "emailaccount=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/email/quota/

[Back to table of contents.](#top)

<a name='emailcreatealias'></a>
###email/createalias

Url: `https://api.glesys.com/email/createalias`

Method: Only Https **POST**

Required arguments: ***emailalias*** , ***goto***

Optional arguments: None

Description: Create an email alias.

Example: 

    curl -X PATCH --data-urlencode "emailalias=[data]" --data-urlencode "goto=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/email/createalias/

[Back to table of contents.](#top)

<a name='emaileditalias'></a>
###email/editalias

Url: `https://api.glesys.com/email/editalias`

Method: Only Https **POST**

Required arguments: ***emailalias*** , ***goto***

Optional arguments: None

Description: Edit an email alias.

Example: 

    curl -X PATCH --data-urlencode "emailalias=[data]" --data-urlencode "goto=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/email/editalias/

[Back to table of contents.](#top)

<a name='emailcosts'></a>
###email/costs

Url: `https://api.glesys.com/email/costs`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get email related costs and pricelists.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/email/costs/

[Back to table of contents.](#top)

