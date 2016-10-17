#paymentcard module

[Back to module list](API-modules)

_Manage and use a users payment cards._

##Authentication

* apikey: no
* user login
    * username: yes
    * cloudaccount: no
    * customernumber: no
* anonymous: no

##Functions

<a name='top'></a>

1. [list](#paymentcardlist)
1. [delete](#paymentcarddelete)
1. [edit](#paymentcardedit)
1. [add](#paymentcardadd)
1. [payinvoices](#paymentcardpayinvoices)


<a name='paymentcardlist'></a>
###paymentcard/list

Url: `https://api.glesys.com/paymentcard/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: ***customernumber***

Description: List paymentcards.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/paymentcard/list/

[Back to table of contents.](#top)

<a name='paymentcarddelete'></a>
###paymentcard/delete

Url: `https://api.glesys.com/paymentcard/delete`

Method: Only Https **POST**

Required arguments: ***paymentcardid***

Optional arguments: None

Description: Remove a paymentcard from GleSYS systems.

Example: 

    curl -X PATCH --data-urlencode "paymentcardid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/paymentcard/delete/

[Back to table of contents.](#top)

<a name='paymentcardedit'></a>
###paymentcard/edit

Url: `https://api.glesys.com/paymentcard/edit`

Method: Only Https **POST**

Required arguments: ***paymentcardid***

Optional arguments: ***description*** , ***sort*** , ***autodebit***

Description: Edit the description, autodebit and sort of an payment card.

Example: 

    curl -X PATCH --data-urlencode "paymentcardid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/paymentcard/edit/

[Back to table of contents.](#top)

<a name='paymentcardadd'></a>
###paymentcard/add

Url: `https://api.glesys.com/paymentcard/add`

Method: Only Https **POST**

Required arguments: ***description*** , ***language***

Optional arguments: ***customernumber***

Description: Get an url that needs to be visited to add a new payment card.
    The language parameter determines the language of the website the url points to. Can be EN or SV.
    Cards are tied to a specific card for autodebit purposes. The card will only be used to autodebit that customers
    invoices, if autodebit is enabled.

Example: 

    curl -X PATCH --data-urlencode "description=[data]" --data-urlencode "language=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/paymentcard/add/

[Back to table of contents.](#top)

<a name='paymentcardpayinvoices'></a>
###paymentcard/payinvoices

Url: `https://api.glesys.com/paymentcard/payinvoices`

Method: Only Https **POST**

Required arguments: ***invoicenumbers*** , ***paymentcardid***

Optional arguments: None

Description: Pay one (or more) invoices with an payment card

Example: 

    curl -X PATCH --data-urlencode "invoicenumbers=[data]" --data-urlencode "paymentcardid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/paymentcard/payinvoices/

[Back to table of contents.](#top)

