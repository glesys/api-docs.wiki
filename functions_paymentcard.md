#paymentcard module

<a name='top'></a>
[Back to module list](API-modules)

1. [list](#paymentcardlist)
1. [delete](#paymentcarddelete)
1. [edit](#paymentcardedit)
1. [add](#paymentcardadd)


<a name='paymentcardlist'></a>
##paymentcard/list

Url: `https://api.glesys.com/paymentcard/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List paymentcards.

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/paymentcard/list/

[Back to table of contents.](#top)

<a name='paymentcarddelete'></a>
##paymentcard/delete

Url: `https://api.glesys.com/paymentcard/delete`

Method: Only Https **POST**

Required arguments: ***paymentcardid***

Optional arguments: None

Description: Remove a paymentcard from GleSYS systems.

Example: 

    curl -X POST -d "paymentcardid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/paymentcard/delete/

[Back to table of contents.](#top)

<a name='paymentcardedit'></a>
##paymentcard/edit

Url: `https://api.glesys.com/paymentcard/edit`

Method: Only Https **POST**

Required arguments: ***paymentcardid***

Optional arguments: ***description*** , ***sort*** , ***autodebit***

Description: Edit the description, autodebit and sort of an payment card.

Example: 

    curl -X POST -d "paymentcardid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/paymentcard/edit/

[Back to table of contents.](#top)

<a name='paymentcardadd'></a>
##paymentcard/add

Url: `https://api.glesys.com/paymentcard/add`

Method: Only Https **POST**

Required arguments: ***description*** , ***language***

Optional arguments: None

Description: Get an url that needs to be visited to add a new payment card.

Example: 

    curl -X POST -d "description=[data]&language=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/paymentcard/add/

[Back to table of contents.](#top)

