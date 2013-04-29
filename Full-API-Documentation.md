#Full API Documentation

##server


##ip

1. [listfree](#iplistfree)
1. [listown](#iplistown)
1. [details](#ipdetails)
1. [take](#iptake)
1. [release](#iprelease)
1. [add](#ipadd)
1. [remove](#ipremove)
1. [setptr](#ipsetptr)
1. [resetptr](#ipresetptr)

##domain

1. [list](#domainlist)
1. [add](#domainadd)
1. [register](#domainregister)
1. [renew](#domainrenew)
1. [setautorenew](#domainsetautorenew)
1. [details](#domaindetails)
1. [available](#domainavailable)
1. [pricelist](#domainpricelist)
1. [edit](#domainedit)
1. [delete](#domaindelete)
1. [updaterecord](#domainupdaterecord)
1. [listrecords](#domainlistrecords)
1. [addrecord](#domainaddrecord)
1. [deleterecord](#domaindeleterecord)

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

##invoice

1. [billingperiod](#invoicebillingperiod)
1. [settings](#invoicesettings)
1. [list](#invoicelist)
1. [next](#invoicenext)
1. [paymenthistory](#invoicepaymenthistory)
1. [paybycard](#invoicepaybycard)
1. [paybypaypal](#invoicepaybypaypal)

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

<a name='iplistfree'></a>
##ip/listfree

Url: `https://api.glesys.com/ip/listfree`

Method: Both Https **POST** and **GET**

Required arguments: ***ipversion*** , ***datacenter*** , ***platform***

Optional arguments: None

Description: Get a list of all ip adresses that are 
        available and not used on any account or server.

Example: 

    curl -X POST -d ipversion=[data]&datacenter=[data]&platform=[data] -k --basic -u :[API-KEY] https://api.glesys.com/ip/listfree/

[Back to table of contents.](#top)

<a name='iplistown'></a>
##ip/listown

Url: `https://api.glesys.com/ip/listown`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: ***used*** , ***serverid*** , ***ipversion*** , ***datacenter*** , ***platform***

Description: List all ip adresses that are reserved
        on this account. This is both ip-adresses that are beeing used by 
        servers and those that are free, on this account. You are able to filter
        the results using the optional arguments.

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/ip/listown/

[Back to table of contents.](#top)

<a name='ipdetails'></a>
##ip/details

Url: `https://api.glesys.com/ip/details`

Method: Both Https **POST** and **GET**

Required arguments: ***ipaddress***

Optional arguments: None

Description: Get detailed information about an
        ip-address such as gateway and netmask. This information is not
        available, or needed, on all platforms.

Example: 

    curl -X POST -d ipaddress=[data] -k --basic -u :[API-KEY] https://api.glesys.com/ip/details/

[Back to table of contents.](#top)

<a name='iptake'></a>
##ip/take

Url: `https://api.glesys.com/ip/take`

Method: Only Https **POST**

Required arguments: ***ipaddress***

Optional arguments: None

Description: Take an free ip and add it to this account.
        You can list free ips with the function ip/listfree. Once you have 
        reserved an free ip on this account you can add it to a server with
        the ip/add function.

Example: 

    curl -X POST -d ipaddress=[data] -k --basic -u :[API-KEY] https://api.glesys.com/ip/take/

[Back to table of contents.](#top)

<a name='iprelease'></a>
##ip/release

Url: `https://api.glesys.com/ip/release`

Method: Only Https **POST**

Required arguments: ***ipaddress***

Optional arguments: None

Description: Return an unused ip-address to the pool 
        of free ips. This ip cannot be allocated to an server.
        If it is, you have to remove it first with the ip/remove
        function before you can release it with ip/release.

Example: 

    curl -X POST -d ipaddress=[data] -k --basic -u :[API-KEY] https://api.glesys.com/ip/release/

[Back to table of contents.](#top)

<a name='ipadd'></a>
##ip/add

Url: `https://api.glesys.com/ip/add`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***ipaddress***

Optional arguments: None

Description: Add an ip-adress to an server. The ip has to 
        be free, but reserved on this account. You are able to list ip-adresses 
        with ip/listown and reserve on this account by using ip/take. 
        To find free ips you can use ip/listfree. When adding an ip to 
        an Xen-server you have to configure the server yourself, unless the
        ip was added during the creation of the server (server/create). You 
        can get detailed information such as gateway and netmask using the 
        ip/details-function.

Example: 

    curl -X POST -d serverid=[data]&ipaddress=[data] -k --basic -u :[API-KEY] https://api.glesys.com/ip/add/

[Back to table of contents.](#top)

<a name='ipremove'></a>
##ip/remove

Url: `https://api.glesys.com/ip/remove`

Method: Only Https **POST**

Required arguments: ***ipaddress***

Optional arguments: ***release***

Description: Remove an ip from a server. This does not 
        release it back to GleSYS pool of free ips. It just removes it from 
        the server and keeps it on the account so that you can use it for 
        other servers or the same server at a later time. If you want to 
        remove the ip from this account entirely, use the function ip/release.

Example: 

    curl -X POST -d ipaddress=[data] -k --basic -u :[API-KEY] https://api.glesys.com/ip/remove/

[Back to table of contents.](#top)

<a name='ipsetptr'></a>
##ip/setptr

Url: `https://api.glesys.com/ip/setptr`

Method: Only Https **POST**

Required arguments: ***ipaddress*** , ***data***

Optional arguments: None

Description: Sets PTR data for an IP. Use ip/listown or ip/details to get current PTR data

Example: 

    curl -X POST -d ipaddress=[data]&data=[data] -k --basic -u :[API-KEY] https://api.glesys.com/ip/setptr/

[Back to table of contents.](#top)

<a name='ipresetptr'></a>
##ip/resetptr

Url: `https://api.glesys.com/ip/resetptr`

Method: Only Https **POST**

Required arguments: ***ipaddress***

Optional arguments: None

Description: Resets PTR to default value

Example: 

    curl -X POST -d ipaddress=[data] -k --basic -u :[API-KEY] https://api.glesys.com/ip/resetptr/

[Back to table of contents.](#top)

#domain module

<a name='domainlist'></a>
##domain/list

Url: `https://api.glesys.com/domain/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of all domains on this account. The glesysnameserver-item in the returned 
        data shows if this domain actually uses glesys nameservers or not. It looks in the domains NS-records for .namesystem.se

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/domain/list/

[Back to table of contents.](#top)

<a name='domainadd'></a>
##domain/add

Url: `https://api.glesys.com/domain/add`

Method: Only Https **POST**

Required arguments: ***domainname***

Optional arguments: ***primarynameserver*** , ***responsibleperson*** , ***ttl*** , ***refresh*** , ***retry*** , ***expire*** , ***minimum*** , ***createrecords***

Description: Add a domain to our dns-system. Some default records will be created on the domain.
        If the optional argument create_records is set to 0, only NS and SOA records will be created by default.

Example: 

    curl -X POST -d domainname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/add/

[Back to table of contents.](#top)

<a name='domainregister'></a>
##domain/register

Url: `https://api.glesys.com/domain/register`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***email*** , ***firstname*** , ***lastname*** , ***organization*** , ***organizationnumber*** , ***address*** , ***city*** , ***zipcode*** , ***country*** , ***phonenumber***

Optional arguments: ***fax***

Description: Register a domain. The domain has to be added to the account first by calling domain/add. Always send puny-coded domains to the api if you have international characters in it. 

Example: 

    curl -X POST -d domainname=[data]&email=[data]&firstname=[data]&lastname=[data]&organization=[data]&organizationnumber=[data]&address=[data]&city=[data]&zipcode=[data]&country=[data]&phonenumber=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/register/

[Back to table of contents.](#top)

<a name='domainrenew'></a>
##domain/renew

Url: `https://api.glesys.com/domain/renew`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***numyears***

Optional arguments: None

Description: Renew a domain. The domain has to be added to the account first by calling domain/add. 

Example: 

    curl -X POST -d domainname=[data]&numyears=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/renew/

[Back to table of contents.](#top)

<a name='domainsetautorenew'></a>
##domain/setautorenew

Url: `https://api.glesys.com/domain/setautorenew`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***autorenew***

Optional arguments: None

Description: Activate/deactivate autorenewal for a domain.

Example: 

    curl -X POST -d domainname=[data]&autorenew=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/setautorenew/

[Back to table of contents.](#top)

<a name='domaindetails'></a>
##domain/details

Url: `https://api.glesys.com/domain/details`

Method: Both Https **POST** and **GET**

Required arguments: ***domainname***

Optional arguments: None

Description: Gets detailed information about this domain. This is basically the information available in the domains SOA-record.

Example: 

    curl -X POST -d domainname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/details/

[Back to table of contents.](#top)

<a name='domainavailable'></a>
##domain/available

Url: `https://api.glesys.com/domain/available`

Method: Both Https **POST** and **GET**

Required arguments: ***search***

Optional arguments: None

Description: Checks if the domain is available for registration. 
        You can either set search to the domain you are interested in or leave out the tld and search for all tlds that we offer for registration. 
        Example: example.com or example.

Example: 

    curl -X POST -d search=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/available/

[Back to table of contents.](#top)

<a name='domainpricelist'></a>
##domain/pricelist

Url: `https://api.glesys.com/domain/pricelist`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: TODO

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/domain/pricelist/

[Back to table of contents.](#top)

<a name='domainedit'></a>
##domain/edit

Url: `https://api.glesys.com/domain/edit`

Method: Only Https **POST**

Required arguments: ***domainname***

Optional arguments: ***primarynameserver*** , ***responsibleperson*** , ***ttl*** , ***refresh*** , ***retry*** , ***expire*** , ***minimum***

Description: edit soa for a domain in our dns-system

Example: 

    curl -X POST -d domainname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/edit/

[Back to table of contents.](#top)

<a name='domaindelete'></a>
##domain/delete

Url: `https://api.glesys.com/domain/delete`

Method: Only Https **POST**

Required arguments: ***domainname***

Optional arguments: None

Description: Delete a domain from the dns system

Example: 

    curl -X POST -d domainname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/delete/

[Back to table of contents.](#top)

<a name='domainupdaterecord'></a>
##domain/updaterecord

Url: `https://api.glesys.com/domain/updaterecord`

Method: Only Https **POST**

Required arguments: ***recordid***

Optional arguments: ***ttl*** , ***host*** , ***type*** , ***data***

Description: Update a records dns information

Example: 

    curl -X POST -d recordid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/updaterecord/

[Back to table of contents.](#top)

<a name='domainlistrecords'></a>
##domain/listrecords

Url: `https://api.glesys.com/domain/listrecords`

Method: Only Https **POST**

Required arguments: ***domainname***

Optional arguments: None

Description: List records for a given domain. This information includes the recordid.

Example: 

    curl -X POST -d domainname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/listrecords/

[Back to table of contents.](#top)

<a name='domainaddrecord'></a>
##domain/addrecord

Url: `https://api.glesys.com/domain/addrecord`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***host*** , ***type*** , ***data***

Optional arguments: ***ttl***

Description: Adds a dns record to a domain

Example: 

    curl -X POST -d domainname=[data]&host=[data]&type=[data]&data=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/addrecord/

[Back to table of contents.](#top)

<a name='domaindeleterecord'></a>
##domain/deleterecord

Url: `https://api.glesys.com/domain/deleterecord`

Method: Only Https **POST**

Required arguments: ***recordid***

Optional arguments: None

Description: Removes a dns record from a domain. Get the recordid from domain/listrecords

Example: 

    curl -X POST -d recordid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/deleterecord/

[Back to table of contents.](#top)

#archive module

<a name='archivedetails'></a>
##archive/details

Url: `https://api.glesys.com/archive/details`

Method: Both Https **POST** and **GET**

Required arguments: ***username***

Optional arguments: None

Description: Get detailed information about an archive volume.

Example: 

    curl -X POST -d username=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/details/

[Back to table of contents.](#top)

<a name='archivedelete'></a>
##archive/delete

Url: `https://api.glesys.com/archive/delete`

Method: Only Https **POST**

Required arguments: ***username***

Optional arguments: None

Description: Delete a archive volume. All files on the volume 

Example: 

    curl -X POST -d username=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/delete/

[Back to table of contents.](#top)

<a name='archivelist'></a>
##archive/list

Url: `https://api.glesys.com/archive/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Lists all active disks on this account.

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/archive/list/

[Back to table of contents.](#top)

<a name='archivecreate'></a>
##archive/create

Url: `https://api.glesys.com/archive/create`

Method: Only Https **POST**

Required arguments: ***username*** , ***password*** , ***size***

Optional arguments: None

Description: Create a new backup volume. Size is in gigabytes.

Example: 

    curl -X POST -d username=[data]&password=[data]&size=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/create/

[Back to table of contents.](#top)

<a name='archivechangepassword'></a>
##archive/changepassword

Url: `https://api.glesys.com/archive/changepassword`

Method: Only Https **POST**

Required arguments: ***username*** , ***password***

Optional arguments: None

Description: Change the password for an archive user.

Example: 

    curl -X POST -d username=[data]&password=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/changepassword/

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

Example: 

    curl -X POST -d username=[data]&size=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/resize/

[Back to table of contents.](#top)

<a name='archivechangedescription'></a>
##archive/changedescription

Url: `https://api.glesys.com/archive/changedescription`

Method: Only Https **POST**

Required arguments: ***username*** , ***description***

Optional arguments: None

Description: Change the description of an archive.

Example: 

    curl -X POST -d username=[data]&description=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/changedescription/

[Back to table of contents.](#top)

<a name='archiveallowedarguments'></a>
##archive/allowedarguments

Url: `https://api.glesys.com/archive/allowedarguments`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Lists the allowed arguments for some
        of the functions in this module such as archivesize.

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/archive/allowedarguments/

[Back to table of contents.](#top)

#email module

<a name='emailoverview'></a>
##email/overview

Url: `https://api.glesys.com/email/overview`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Returns a overview of all domains and count of emailaccounts and alias.

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/email/overview/

[Back to table of contents.](#top)

<a name='emailglobalquota'></a>
##email/globalquota

Url: `https://api.glesys.com/email/globalquota`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***globalquota***

Description: Enables the user to set and get the global quota. The global quota is the total amount of space that is allowed to be allocated to email accounts. The globalquota argument should be in MB.

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/email/globalquota/

[Back to table of contents.](#top)

<a name='emaillist'></a>
##email/list

Url: `https://api.glesys.com/email/list`

Method: Both Https **POST** and **GET**

Required arguments: ***domainname***

Optional arguments: ***filter***

Description: Gets a list of all accounts and aliases of a domain with full details. It is also
        possible to filter the results by setting the optional filter parameter to an existing alias or account. Example:
        user@example.com.
        Please note that if you are getting the list using HTTP GET, you need to escape the @ in the filter (@ == %40).

Example: 

    curl -X POST -d domainname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/list/

[Back to table of contents.](#top)

<a name='emaileditaccount'></a>
##email/editaccount

Url: `https://api.glesys.com/email/editaccount`

Method: Only Https **POST**

Required arguments: ***emailaccount***

Optional arguments: ***antispamlevel*** , ***antivirus*** , ***password*** , ***autorespond*** , ***autorespondsaveemail*** , ***autorespondmessage*** , ***quota***

Description: Edit an email account and change things like quota, password, autoresponse and antispam level. Allowed values for antispam is 0-5. Quota is in MB.

Example: 

    curl -X POST -d emailaccount=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/editaccount/

[Back to table of contents.](#top)

<a name='emaildelete'></a>
##email/delete

Url: `https://api.glesys.com/email/delete`

Method: Only Https **POST**

Required arguments: ***email***

Optional arguments: None

Description: Delete an email-account or alias.

Example: 

    curl -X POST -d email=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/delete/

[Back to table of contents.](#top)

<a name='emailcreateaccount'></a>
##email/createaccount

Url: `https://api.glesys.com/email/createaccount`

Method: Only Https **POST**

Required arguments: ***emailaccount*** , ***password***

Optional arguments: ***antispamlevel*** , ***antivirus*** , ***autorespond*** , ***autorespondsaveemail*** , ***autorespondmessage*** , ***quota***

Description: Create an email account. Allowed values for antispam is 0-5.

Example: 

    curl -X POST -d emailaccount=[data]&password=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/createaccount/

[Back to table of contents.](#top)

<a name='emailquota'></a>
##email/quota

Url: `https://api.glesys.com/email/quota`

Method: Both Https **POST** and **GET**

Required arguments: ***emailaccount***

Optional arguments: None

Description: Gets quota information about an account. How much is being used and how much is available.

Example: 

    curl -X POST -d emailaccount=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/quota/

[Back to table of contents.](#top)

<a name='emailcreatealias'></a>
##email/createalias

Url: `https://api.glesys.com/email/createalias`

Method: Only Https **POST**

Required arguments: ***emailalias*** , ***goto***

Optional arguments: None

Description: Create an email alias.

Example: 

    curl -X POST -d emailalias=[data]&goto=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/createalias/

[Back to table of contents.](#top)

<a name='emaileditalias'></a>
##email/editalias

Url: `https://api.glesys.com/email/editalias`

Method: Only Https **POST**

Required arguments: ***emailalias*** , ***goto***

Optional arguments: None

Description: Edit an email alias.

Example: 

    curl -X POST -d emailalias=[data]&goto=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/editalias/

[Back to table of contents.](#top)

<a name='emailcosts'></a>
##email/costs

Url: `https://api.glesys.com/email/costs`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get email related costs and pricelists.

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/email/costs/

[Back to table of contents.](#top)

#invoice module

<a name='invoicebillingperiod'></a>
##invoice/billingperiod

Url: `https://api.glesys.com/invoice/billingperiod`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***account*** , ***interval***

Description: Change the billing period of this account or another account on this customer. 
        You can choose between 1 or 3 months. Not all customers are allowed to change their billing period. 
        The limit mainly applies to new customers.

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/invoice/billingperiod/

[Back to table of contents.](#top)

<a name='invoicesettings'></a>
##invoice/settings

Url: `https://api.glesys.com/invoice/settings`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***invoicemethod*** , ***invoiceemailaddress*** , ***vatnumber***

Description: Change invoice method and invoice email address.

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/invoice/settings/

[Back to table of contents.](#top)

<a name='invoicelist'></a>
##invoice/list

Url: `https://api.glesys.com/invoice/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all invoices of the customer that own this account.

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/invoice/list/

[Back to table of contents.](#top)

<a name='invoicenext'></a>
##invoice/next

Url: `https://api.glesys.com/invoice/next`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Shows an estimation of what the next invoice will look like.
        This shows costs for servers, changes, what has been changed and summaries.

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/invoice/next/

[Back to table of contents.](#top)

<a name='invoicepaymenthistory'></a>
##invoice/paymenthistory

Url: `https://api.glesys.com/invoice/paymenthistory`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List payments made by this customer.

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/invoice/paymenthistory/

[Back to table of contents.](#top)

<a name='invoicepaybycard'></a>
##invoice/paybycard

Url: `https://api.glesys.com/invoice/paybycard`

Method: Only Https **POST**

Required arguments: ***invoicenumbers*** , ***paymentcardid***

Optional arguments: None

Description: Pay one (or more) invoices with an payment card

Example: 

    curl -X POST -d invoicenumbers=[data]&paymentcardid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/invoice/paybycard/

[Back to table of contents.](#top)

<a name='invoicepaybypaypal'></a>
##invoice/paybypaypal

Url: `https://api.glesys.com/invoice/paybypaypal`

Method: Only Https **POST**

Required arguments: ***invoicenumbers***

Optional arguments: None

Description: Pay one (or more) invoices with paypal

Example: 

    curl -X POST -d invoicenumbers=[data] -k --basic -u :[API-KEY] https://api.glesys.com/invoice/paybypaypal/

[Back to table of contents.](#top)

#changelog module

<a name='changelogapi'></a>
##changelog/api

Url: `https://api.glesys.com/changelog/api`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Returns the changelog for api (https://api.glesys.com)

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/changelog/api/

[Back to table of contents.](#top)

<a name='changelogcontrolpanel'></a>
##changelog/controlpanel

Url: `https://api.glesys.com/changelog/controlpanel`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Returns the changelog for glesys controlpanel (https://customer.glesys.com)

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/changelog/controlpanel/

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

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/customer/contactinfo/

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

Example: 

    curl -X POST -d name=[data] -k --basic -u :[API-KEY] https://api.glesys.com/livechat/newsession/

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

Example: 

    curl -X POST -d sessionid=[data]&sessionkey=[data] -k --basic -u :[API-KEY] https://api.glesys.com/livechat/getmessages/

[Back to table of contents.](#top)

<a name='livechatclosesession'></a>
##livechat/closesession

Url: `https://api.glesys.com/livechat/closesession`

Method: Only Https **POST**

Required arguments: ***sessionid*** , ***sessionkey***

Optional arguments: None

Description: Closes the current session.

Example: 

    curl -X POST -d sessionid=[data]&sessionkey=[data] -k --basic -u :[API-KEY] https://api.glesys.com/livechat/closesession/

[Back to table of contents.](#top)

<a name='livechatpostmessage'></a>
##livechat/postmessage

Url: `https://api.glesys.com/livechat/postmessage`

Method: Only Https **POST**

Required arguments: ***sessionid*** , ***sessionkey*** , ***message***

Optional arguments: None

Description: Posts a message to the current session.

Example: 

    curl -X POST -d sessionid=[data]&sessionkey=[data]&message=[data] -k --basic -u :[API-KEY] https://api.glesys.com/livechat/postmessage/

[Back to table of contents.](#top)

<a name='livechatstatus'></a>
##livechat/status

Url: `https://api.glesys.com/livechat/status`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get information about if the livechat is opened or closed.

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/livechat/status/

[Back to table of contents.](#top)

<a name='livechatsessioninfo'></a>
##livechat/sessioninfo

Url: `https://api.glesys.com/livechat/sessioninfo`

Method: Only Https **POST**

Required arguments: ***sessionid*** , ***sessionkey***

Optional arguments: None

Description: This function can be used to know if the current session is active or not.

Example: 

    curl -X POST -d sessionid=[data]&sessionkey=[data] -k --basic -u :[API-KEY] https://api.glesys.com/livechat/sessioninfo/

[Back to table of contents.](#top)

#account module

<a name='accountchangepassword'></a>
##account/changepassword

Url: `https://api.glesys.com/account/changepassword`

Method: Only Https **POST**

Required arguments: ***password***

Optional arguments: None

Description: Change the password for this account.

Example: 

    curl -X POST -d password=[data] -k --basic -u :[API-KEY] https://api.glesys.com/account/changepassword/

[Back to table of contents.](#top)

<a name='accountinfo'></a>
##account/info

Url: `https://api.glesys.com/account/info`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Provides information about the currently logged in account.

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/account/info/

[Back to table of contents.](#top)

#paymentcard module

<a name='paymentcardlist'></a>
##paymentcard/list

Url: `https://api.glesys.com/paymentcard/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List paymentcards.

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/paymentcard/list/

[Back to table of contents.](#top)

<a name='paymentcarddelete'></a>
##paymentcard/delete

Url: `https://api.glesys.com/paymentcard/delete`

Method: Only Https **POST**

Required arguments: ***paymentcardid***

Optional arguments: None

Description: Remove a paymentcard from GleSYS systems.

Example: 

    curl -X POST -d paymentcardid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/paymentcard/delete/

[Back to table of contents.](#top)

<a name='paymentcardedit'></a>
##paymentcard/edit

Url: `https://api.glesys.com/paymentcard/edit`

Method: Only Https **POST**

Required arguments: ***paymentcardid***

Optional arguments: ***description*** , ***sort*** , ***autodebit***

Description: Edit the description, autodebit and sort of an payment card.

Example: 

    curl -X POST -d paymentcardid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/paymentcard/edit/

[Back to table of contents.](#top)

<a name='paymentcardadd'></a>
##paymentcard/add

Url: `https://api.glesys.com/paymentcard/add`

Method: Only Https **POST**

Required arguments: ***description*** , ***language***

Optional arguments: None

Description: Get an url that needs to be visited to add a new payment card.

Example: 

    curl -X POST -d description=[data]&language=[data] -k --basic -u :[API-KEY] https://api.glesys.com/paymentcard/add/

[Back to table of contents.](#top)

