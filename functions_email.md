#email module

<a name='top'></a>
[Back to module list](apimodules)

1. [overview](#emailoverview)
1. [list](#emaillist)
1. [editaccount](#emaileditaccount)
1. [delete](#emaildelete)
1. [createaccount](#emailcreateaccount)
1. [quota](#emailquota)
1. [createalias](#emailcreatealias)
1. [editalias](#emaileditalias)


<a name='emailoverview'></a>
[Back to table of contents.](#top)
##email/overview

Url: `https://api.glesys.com/email/overview`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: Returns a overview of all domains and count of emailaccounts and alias.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/email/overview/`

<a name='emaillist'></a>
[Back to table of contents.](#top)
##email/list

Url: `https://api.glesys.com/email/list`

Method: Both Https POST and GET

Required arguments: ***domainname***

Optional arguments: ***filter***

Description: Gets a list of all accounts and aliases of a domain with full details. It is also
        possible to filter the results by setting the optional filter parameter to an existing alias or account. Example:
        user@example.com.
        Please note that if you are getting the list using HTTP GET, you need to escape the @ in the filter (@ == %40).

Example: `curl -X POST -d domainname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/list/`

<a name='emaileditaccount'></a>
[Back to table of contents.](#top)
##email/editaccount

Url: `https://api.glesys.com/email/editaccount`

Method: Only Https POST

Required arguments: ***emailaccount***

Optional arguments: ***antispamlevel*** , ***antivirus*** , ***password*** , ***autorespond*** , ***autorespondsaveemail*** , ***autorespondmessage***

Description: TODO

Example: `curl -X POST -d emailaccount=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/editaccount/`

<a name='emaildelete'></a>
[Back to table of contents.](#top)
##email/delete

Url: `https://api.glesys.com/email/delete`

Method: Only Https POST

Required arguments: ***email***

Optional arguments: None

Description: Delete an email-account or alias.

Example: `curl -X POST -d email=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/delete/`

<a name='emailcreateaccount'></a>
[Back to table of contents.](#top)
##email/createaccount

Url: `https://api.glesys.com/email/createaccount`

Method: Only Https POST

Required arguments: ***emailaccount*** , ***password***

Optional arguments: ***antispamlevel*** , ***antivirus*** , ***autorespond*** , ***autorespondsaveemail*** , ***autorespondmessage***

Description: Create an email account.

Example: `curl -X POST -d emailaccount=[data]&password=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/createaccount/`

<a name='emailquota'></a>
[Back to table of contents.](#top)
##email/quota

Url: `https://api.glesys.com/email/quota`

Method: Both Https POST and GET

Required arguments: ***emailaccount***

Optional arguments: None

Description: Gets quota information about an account. How much is being used and how much is available.

Example: `curl -X POST -d emailaccount=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/quota/`

<a name='emailcreatealias'></a>
[Back to table of contents.](#top)
##email/createalias

Url: `https://api.glesys.com/email/createalias`

Method: Only Https POST

Required arguments: ***emailalias*** , ***goto***

Optional arguments: None

Description: Create an email alias.

Example: `curl -X POST -d emailalias=[data]&goto=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/createalias/`

<a name='emaileditalias'></a>
[Back to table of contents.](#top)
##email/editalias

Url: `https://api.glesys.com/email/editalias`

Method: Only Https POST

Required arguments: ***emailalias*** , ***goto***

Optional arguments: None

Description: Edit an email alias.

Example: `curl -X POST -d emailalias=[data]&goto=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/editalias/`

