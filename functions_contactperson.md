#contactperson module

<a name='top'></a>
[Back to module list](API-modules)

1. [list](#contactpersonlist)
1. [add](#contactpersonadd)
1. [edit](#contactpersonedit)
1. [delete](#contactpersondelete)


<a name='contactpersonlist'></a>
##contactperson/list

Url: `https://api.glesys.com/contactperson/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all the contact persons for this customer.

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/contactperson/list/

[Back to table of contents.](#top)

<a name='contactpersonadd'></a>
##contactperson/add

Url: `https://api.glesys.com/contactperson/add`

Method: Only Https **POST**

Required arguments: ***name*** , ***email*** , ***role*** , ***receiveservicenotices***

Optional arguments: ***phonenumber*** , ***personalidentificationnumber*** , ***account***

Description: Add a new contact person for this customer. You can limit the person to one account on this customer or specify all. Account defaults to all.

Example: 

    curl -X POST -d "name=[data]&email=[data]&role=[data]&receiveservicenotices=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/contactperson/add/

[Back to table of contents.](#top)

<a name='contactpersonedit'></a>
##contactperson/edit

Url: `https://api.glesys.com/contactperson/edit`

Method: Only Https **POST**

Required arguments: ***contactpersonid***

Optional arguments: ***name*** , ***email*** , ***role*** , ***receiveservicenotices*** , ***phonenumber*** , ***personalidentificationnumber*** , ***account***

Description: Add a new contact person for this customer. You can limit the person to one account on this customer or specify all. Account defaults to all.

Example: 

    curl -X POST -d "contactpersonid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/contactperson/edit/

[Back to table of contents.](#top)

<a name='contactpersondelete'></a>
##contactperson/delete

Url: `https://api.glesys.com/contactperson/delete`

Method: Only Https **POST**

Required arguments: ***contactpersonid***

Optional arguments: None

Description: Delete a contact person

Example: 

    curl -X POST -d "contactpersonid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/contactperson/delete/

[Back to table of contents.](#top)

