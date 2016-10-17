#transaction module

[Back to module list](API-modules)

_List and manage transactions that have been created by the API._

##Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

##Functions

<a name='top'></a>

1. [list](#transactionlist)
1. [cancel](#transactioncancel)
1. [start](#transactionstart)
1. [acknowledge](#transactionacknowledge)


<a name='transactionlist'></a>
###transaction/list

Url: `https://api.glesys.com/transaction/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List transactions for this account.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/transaction/list/

[Back to table of contents.](#top)

<a name='transactioncancel'></a>
###transaction/cancel

Url: `https://api.glesys.com/transaction/cancel`

Method: Only Https **POST**

Required arguments: ***transactionid***

Optional arguments: None

Description: Cancel a pending transaction.

Example: 

    curl -X PATCH --data-urlencode "transactionid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/transaction/cancel/

[Back to table of contents.](#top)

<a name='transactionstart'></a>
###transaction/start

Url: `https://api.glesys.com/transaction/start`

Method: Only Https **POST**

Required arguments: ***transactionid***

Optional arguments: None

Description: Start a pending transaction immediately.

Example: 

    curl -X PATCH --data-urlencode "transactionid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/transaction/start/

[Back to table of contents.](#top)

<a name='transactionacknowledge'></a>
###transaction/acknowledge

Url: `https://api.glesys.com/transaction/acknowledge`

Method: Only Https **POST**

Required arguments: ***transactionid***

Optional arguments: None

Description: Acknowledges the failed transaction, which will stop the alerts of it.

Example: 

    curl -X PATCH --data-urlencode "transactionid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/transaction/acknowledge/

[Back to table of contents.](#top)

