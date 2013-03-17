#Full API Documentation

##server


##ip


##domain


##archive

1. [details](#archivedetails)
1. [delete](#archivedelete)
1. [list](#archivelist)
1. [create](#archivecreate)
1. [changepassword](#archivechangepassword)
1. [resize](#archiveresize)
1. [changedescription](#archivechangedescription)
1. [allowedarguments](#archiveallowedarguments)

##email


##invoice


##changelog

1. [api](#changelogapi)
1. [controlpanel](#changelogcontrolpanel)

##customer

1. [contactinfo](#customercontactinfo)

##livechat

1. [newsession](#livechatnewsession)
1. [getmessages](#livechatgetmessages)
1. [closesession](#livechatclosesession)
1. [postmessage](#livechatpostmessage)
1. [status](#livechatstatus)
1. [sessioninfo](#livechatsessioninfo)

##account

1. [changepassword](#accountchangepassword)
1. [info](#accountinfo)

##paymentcard

1. [list](#paymentcardlist)
1. [delete](#paymentcarddelete)
1. [edit](#paymentcardedit)
1. [add](#paymentcardadd)

#server module

#ip module

#domain module

#archive module

<a name='archivedetails'></a>
##archive/details

Url: `https://api.glesys.com/archive/details`

Method: Both Https **POST** and **GET**

Required arguments: ***username***

Optional arguments: None

Description: Get detailed information about an archive volume.

Example: `curl -X POST -d username=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/details/`

[Back to table of contents.](#top)

<a name='archivedelete'></a>
##archive/delete

Url: `https://api.glesys.com/archive/delete`

Method: Only Https **POST**

Required arguments: ***username***

Optional arguments: None

Description: Delete a archive volume. All files on the volume 

Example: `curl -X POST -d username=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/delete/`

[Back to table of contents.](#top)

<a name='archivelist'></a>
##archive/list

Url: `https://api.glesys.com/archive/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Lists all active disks on this account.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/archive/list/`

[Back to table of contents.](#top)

<a name='archivecreate'></a>
##archive/create

Url: `https://api.glesys.com/archive/create`

Method: Only Https **POST**

Required arguments: ***username*** , ***password*** , ***size***

Optional arguments: None

Description: Create a new backup volume. Size is in gigabytes.

Example: `curl -X POST -d username=[data]&password=[data]&size=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/create/`

[Back to table of contents.](#top)

<a name='archivechangepassword'></a>
##archive/changepassword

Url: `https://api.glesys.com/archive/changepassword`

Method: Only Https **POST**

Required arguments: ***username*** , ***password***

Optional arguments: None

Description: Change the password for an archive user.

Example: `curl -X POST -d username=[data]&password=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/changepassword/`

[Back to table of contents.](#top)

<a name='archiveresize'></a>
##archive/resize

Url: `https://api.glesys.com/archive/resize`

Method: Only Https **POST**

Required arguments: ***username*** , ***size***

Optional arguments: None

Description: Resize an archive volume. It is only 
        possible to upgrade the size of the disk. Downgrading is currently
        not supported. If you need to downgrade, please create a new volume
        and transfer all data to the new volume. Then delete the old volume.

Example: `curl -X POST -d username=[data]&size=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/resize/`

[Back to table of contents.](#top)

<a name='archivechangedescription'></a>
##archive/changedescription

Url: `https://api.glesys.com/archive/changedescription`

Method: Only Https **POST**

Required arguments: ***username*** , ***description***

Optional arguments: None

Description: Change the description of an archive.

Example: `curl -X POST -d username=[data]&description=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/changedescription/`

[Back to table of contents.](#top)

<a name='archiveallowedarguments'></a>
##archive/allowedarguments

Url: `https://api.glesys.com/archive/allowedarguments`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Lists the allowed arguments for some
        of the functions in this module such as archivesize.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/archive/allowedarguments/`

[Back to table of contents.](#top)

#email module

#invoice module

#changelog module

<a name='changelogapi'></a>
##changelog/api

Url: `https://api.glesys.com/changelog/api`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Returns the changelog for api (https://api.glesys.com)

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/changelog/api/`

[Back to table of contents.](#top)

<a name='changelogcontrolpanel'></a>
##changelog/controlpanel

Url: `https://api.glesys.com/changelog/controlpanel`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Returns the changelog for glesys controlpanel (https://customer.glesys.com)

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/changelog/controlpanel/`

[Back to table of contents.](#top)

#customer module

<a name='customercontactinfo'></a>
##customer/contactinfo

Url: `https://api.glesys.com/customer/contactinfo`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***companyname*** , ***contactperson*** , ***invoicereference*** , ***address*** , ***zipcode*** , ***city*** , ***country*** , ***nationalidnumber*** , ***phonenumber*** , ***email*** , ***invoiceaddress*** , ***invoicezipcode*** , ***invoicecity*** , ***invoicecountry*** , ***separateinvoiceaddress***

Description: List and change contact and invoicing information about this customer.
        You can also set if you want an separate invoice address or not.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/customer/contactinfo/`

[Back to table of contents.](#top)

#livechat module

<a name='livechatnewsession'></a>
##livechat/newsession

Url: `https://api.glesys.com/livechat/newsession`

Method: Only Https **POST**

Required arguments: ***name***

Optional arguments: None

Description: Creates a new livechat session. You will get a sessionid and a sessionkey back,
                                           that will used by all other functions in this module.
                                           This function (and all other functions in this module) can be used without
                                           authenticating with an accountname and an api-key. If you dont authenticate the
                                           account field in the output will be null. If you authenticate, this field will
                                           contain your current account. This is used by GleSYS to verify that you have the
                                           right to make changes on your account.

Example: `curl -X POST -d name=[data] -k --basic -u :[API-KEY] https://api.glesys.com/livechat/newsession/`

[Back to table of contents.](#top)

<a name='livechatgetmessages'></a>
##livechat/getmessages

Url: `https://api.glesys.com/livechat/getmessages`

Method: Both Https **POST** and **GET**

Required arguments: ***sessionid*** , ***sessionkey***

Optional arguments: ***onlynew***

Description: Gets all messages in the current chat session. If you set the optional parameter
                                           onlynew to true, you will only get new messages. All calls to getmessages marks
                                           all messages in the current session as old.

Example: `curl -X POST -d sessionid=[data]&sessionkey=[data] -k --basic -u :[API-KEY] https://api.glesys.com/livechat/getmessages/`

[Back to table of contents.](#top)

<a name='livechatclosesession'></a>
##livechat/closesession

Url: `https://api.glesys.com/livechat/closesession`

Method: Only Https **POST**

Required arguments: ***sessionid*** , ***sessionkey***

Optional arguments: None

Description: Closes the current session.

Example: `curl -X POST -d sessionid=[data]&sessionkey=[data] -k --basic -u :[API-KEY] https://api.glesys.com/livechat/closesession/`

[Back to table of contents.](#top)

<a name='livechatpostmessage'></a>
##livechat/postmessage

Url: `https://api.glesys.com/livechat/postmessage`

Method: Only Https **POST**

Required arguments: ***sessionid*** , ***sessionkey*** , ***message***

Optional arguments: None

Description: Posts a message to the current session.

Example: `curl -X POST -d sessionid=[data]&sessionkey=[data]&message=[data] -k --basic -u :[API-KEY] https://api.glesys.com/livechat/postmessage/`

[Back to table of contents.](#top)

<a name='livechatstatus'></a>
##livechat/status

Url: `https://api.glesys.com/livechat/status`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get information about if the livechat is opened or closed.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/livechat/status/`

[Back to table of contents.](#top)

<a name='livechatsessioninfo'></a>
##livechat/sessioninfo

Url: `https://api.glesys.com/livechat/sessioninfo`

Method: Only Https **POST**

Required arguments: ***sessionid*** , ***sessionkey***

Optional arguments: None

Description: This function can be used to know if the current session is active or not.

Example: `curl -X POST -d sessionid=[data]&sessionkey=[data] -k --basic -u :[API-KEY] https://api.glesys.com/livechat/sessioninfo/`

[Back to table of contents.](#top)

#account module

<a name='accountchangepassword'></a>
##account/changepassword

Url: `https://api.glesys.com/account/changepassword`

Method: Only Https **POST**

Required arguments: ***password***

Optional arguments: None

Description: Change the password for this account.

Example: `curl -X POST -d password=[data] -k --basic -u :[API-KEY] https://api.glesys.com/account/changepassword/`

[Back to table of contents.](#top)

<a name='accountinfo'></a>
##account/info

Url: `https://api.glesys.com/account/info`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Provides information about the currently logged in account.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/account/info/`

[Back to table of contents.](#top)

#paymentcard module

<a name='paymentcardlist'></a>
##paymentcard/list

Url: `https://api.glesys.com/paymentcard/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List paymentcards.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/paymentcard/list/`

[Back to table of contents.](#top)

<a name='paymentcarddelete'></a>
##paymentcard/delete

Url: `https://api.glesys.com/paymentcard/delete`

Method: Only Https **POST**

Required arguments: ***paymentcardid***

Optional arguments: None

Description: Remove a paymentcard from GleSYS systems.

Example: `curl -X POST -d paymentcardid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/paymentcard/delete/`

[Back to table of contents.](#top)

<a name='paymentcardedit'></a>
##paymentcard/edit

Url: `https://api.glesys.com/paymentcard/edit`

Method: Only Https **POST**

Required arguments: ***paymentcardid***

Optional arguments: ***description*** , ***sort*** , ***autodebit***

Description: Edit the description, autodebit and sort of an payment card.

Example: `curl -X POST -d paymentcardid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/paymentcard/edit/`

[Back to table of contents.](#top)

<a name='paymentcardadd'></a>
##paymentcard/add

Url: `https://api.glesys.com/paymentcard/add`

Method: Only Https **POST**

Required arguments: ***description*** , ***language***

Optional arguments: None

Description: Get an url that needs to be visited to add a new payment card.

Example: `curl -X POST -d description=[data]&language=[data] -k --basic -u :[API-KEY] https://api.glesys.com/paymentcard/add/`

[Back to table of contents.](#top)

