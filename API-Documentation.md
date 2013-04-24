#API-documentation
(testedit)
<a name="top"></a>
##Table of contents

###server
1. [list](#serverlist)
1. [details](#serverdetails)
1. [status](#serverstatus)
1. [reboot](#serverreboot)
1. [stop](#serverstop)
1. [start](#serverstart)
1. [create](#servercreate)
1. [destroy](#serverdestroy)
1. [edit](#serveredit)
1. [clone](#serverclone)
1. [limits](#serverlimits)
1. [resetlimit](#serverresetlimit)
1. [console](#serverconsole)
1. [resetpassword](#serverresetpassword)
1. [templates](#servertemplates)
1. [allowedarguments](#serverallowedarguments)
1. [resourceusage](#serverresourceusage)
1. [costs](#servercosts)

###ip
1. [listfree](#iplistfree)
1. [listown](#iplistown)
1. [details](#ipdetails)
1. [take](#iptake)
1. [release](#iprelease)
1. [add](#ipadd)
1. [remove](#ipremove)
1. [setptr](#ipsetptr)
1. [resetptr](#ipresetptr)

###domain
1. [list](#domainlist)
1. [add](#domainadd)
1. [details](#domaindetails)
1. [edit](#domainedit)
1. [delete](#domaindelete)
1. [updaterecord](#domainupdaterecord)
1. [listrecords](#domainlistrecords)
1. [addrecord](#domainaddrecord)
1. [deleterecord](#domaindeleterecord)

###archive
1. [details](#archivedetails)
1. [delete](#archivedelete)
1. [list](#archivelist)
1. [create](#archivecreate)
1. [changepassword](#archivechangepassword)
1. [resize](#archiveresize)
1. [allowedarguments](#archiveallowedarguments)

###email
1. [overview](#emailoverview)
1. [list](#emaillist)
1. [editaccount](#emaileditaccount)
1. [delete](#emaildelete)
1. [createaccount](#emailcreateaccount)
1. [quota](#emailquota)
1. [createalias](#emailcreatealias)
1. [editalias](#emaileditalias)

###invoice
1. [settings](#invoicesettings)
1. [billingperiod](#invoicebillingperiod)
1. [list](#invoicelist)
1. [next](#invoicenext)
1. [paymenthistory](#invoicepaymenthistory)

###changelog
1. [api](#changelogapi)
1. [controlpanel](#changelogcontrolpanel)

###customer
1. [contactinfo](#customercontactinfo)

###livechat
1. [newsession](#livechatnewsession)
1. [getmessages](#livechatgetmessages)
1. [closesession](#livechatclosesession)
1. [postmessage](#livechatpostmessage)
1. [status](#livechatstatus)
1. [sessioninfo](#livechatsessioninfo)

###account
1. [changepassword](#accountchangepassword)
1. [info](#accountinfo)

             
##Documentation

###server
<a name="serverlist"></a>
[Back to table of contents.](#top)

##server/list

Url: `https://api.glesys.com/server/list`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: Get a list of all servers on this account.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/server/list/`


<a name="serverdetails"></a>
[Back to table of contents.](#top)

##server/details

Url: `https://api.glesys.com/server/details`

Method: Both Https POST and GET

Required arguments: ***serverid***

Optional arguments: ***includestate***

Description: Get detailed information about a server such as hostname, hardware configuration (cpu, memory and disk), ip adresses, cost, transfer, os and more.
        'state' in the output will be set to null if the input parameter 'includestate' is set to false. If it is set to true it will return 'running', 'stopped' or 'locked'. The default value for 'includestate' is false, for performance reasons.

Example: `curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/details/`


<a name="serverstatus"></a>
[Back to table of contents.](#top)

##server/status

Url: `https://api.glesys.com/server/status`

Method: Both Https POST and GET

Required arguments: ***serverid***

Optional arguments: ***statustype***

Description: Get status information about a server.
        This information may contain on/off-status, cpu/memory/hdd-usage,
        bandwidth consumption and uptime. Not all information is supported
        by all platforms.

Example: `curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/status/`


<a name="serverreboot"></a>
[Back to table of contents.](#top)

##server/reboot

Url: `https://api.glesys.com/server/reboot`

Method: Only Https POST

Required arguments: ***serverid***

Optional arguments: None

Description: Reboots a server. Does the same thing as server/stop with type set to reboot.

Example: `curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/reboot/`


<a name="serverstop"></a>
[Back to table of contents.](#top)

##server/stop

Url: `https://api.glesys.com/server/stop`

Method: Only Https POST

Required arguments: ***serverid***

Optional arguments: ***type***

Description: Shutdown, power off or reboot a server. Not all shutdown types are supported on all platforms. Only Xen supports a hard power off.

Example: `curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/stop/`


<a name="serverstart"></a>
[Back to table of contents.](#top)

##server/start

Url: `https://api.glesys.com/server/start`

Method: Only Https POST

Required arguments: ***serverid***

Optional arguments: None

Description: Power up (boot) a server.

Example: `curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/start/`


<a name="servercreate"></a>
[Back to table of contents.](#top)

##server/create

Url: `https://api.glesys.com/server/create`

Method: Only Https POST

Required arguments: ***datacenter*** , ***platform*** , ***hostname*** , ***templatename*** , ***disksize*** , ***memorysize*** , ***cpucores*** , ***rootpassword*** , ***transfer***

Optional arguments: ***description*** , ***ip***

Description: Create a new virtual server. 
        An Xen server needs an ip-address when created. If you use the word 'any' as an argument,
        instead of an ip address, one will be choosen for you, automatically.
        If you dont supply the ip argument, one will be choosen for you.

Example: `curl -X POST -d datacenter=[data]&platform=[data]&hostname=[data]&templatename=[data]&disksize=[data]&memorysize=[data]&cpucores=[data]&rootpassword=[data]&transfer=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/create/`


<a name="serverdestroy"></a>
[Back to table of contents.](#top)

##server/destroy

Url: `https://api.glesys.com/server/destroy`

Method: Only Https POST

Required arguments: ***serverid*** , ***keepip***

Optional arguments: None

Description: Destroy a server and remove all files 
        on it. This change is final and cannot be undone. You will NOT
        be asked for confirmation.

Example: `curl -X POST -d serverid=[data]&keepip=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/destroy/`


<a name="serveredit"></a>
[Back to table of contents.](#top)

##server/edit

Url: `https://api.glesys.com/server/edit`

Method: Only Https POST

Required arguments: ***serverid***

Optional arguments: ***disksize*** , ***memorysize*** , ***cpucores*** , ***transfer*** , ***hostname*** , ***description***

Description: Edit the configuration of a server. 
        You can change such parameters as amount of cpu cores, memory, hdd and transfer. 
        Most arguments are optional so you can change all, none or just a few of the parameters at a time.

Example: `curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/edit/`


<a name="serverclone"></a>
[Back to table of contents.](#top)

##server/clone

Url: `https://api.glesys.com/server/clone`

Method: Only Https POST

Required arguments: ***serverid*** , ***hostname***

Optional arguments: ***disksize*** , ***memorysize*** , ***cpucores*** , ***transfer*** , ***description*** , ***datacenter***

Description: Create an copy (clone) of another server.
        This copies all files on the server. It will not boot the clone when
        the cloning is done. This has to be done manually. The ip-adresses 
        are not moved from the original servers. The clone will not have any
        ip-address so if one is needed it should be added by the ip/add-function.
        Cloning is only supported on the OpenVZ-platform.

Example: `curl -X POST -d serverid=[data]&hostname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/clone/`


<a name="serverlimits"></a>
[Back to table of contents.](#top)

##server/limits

Url: `https://api.glesys.com/server/limits`

Method: Both Https POST and GET

Required arguments: ***serverid***

Optional arguments: None

Description: Only for OpenVZ. Get the beancounter limits for a server.
        The limits lets you know if you have exceeded any of the limits that are 
        set for your server. These are limitations such as allocated memory, open files and more.
        More information about the parameters returned by this function can be found at http://wiki.openvz.org/UBC .
        You can reset the failcount of a limit using the function server/resetlimit.

Example: `curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/limits/`


<a name="serverresetlimit"></a>
[Back to table of contents.](#top)

##server/resetlimit

Url: `https://api.glesys.com/server/resetlimit`

Method: Only Https POST

Required arguments: ***serverid*** , ***type***

Optional arguments: None

Description: Only for OpenVZ. Resets the failcount
        for a beancounters limit to zero. See the documentation for server/limits
        for more information.

Example: `curl -X POST -d serverid=[data]&type=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/resetlimit/`


<a name="serverconsole"></a>
[Back to table of contents.](#top)

##server/console

Url: `https://api.glesys.com/server/console`

Method: Both Https POST and GET

Required arguments: ***serverid***

Optional arguments: None

Description: Get all the connection information you 
        need to be able to connect to an server with VNC. This gives you console
        access and could be useful if you have locked yourself out using a
        firewall, or in a number of other situations.

Example: `curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/console/`


<a name="serverresetpassword"></a>
[Back to table of contents.](#top)

##server/resetpassword

Url: `https://api.glesys.com/server/resetpassword`

Method: Only Https POST

Required arguments: ***serverid*** , ***rootpassword***

Optional arguments: None

Description: Reset the root-password of a OpenVZ-server to a password of your choice.

Example: `curl -X POST -d serverid=[data]&rootpassword=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/resetpassword/`


<a name="servertemplates"></a>
[Back to table of contents.](#top)

##server/templates

Url: `https://api.glesys.com/server/templates`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: Get a list of all operating system 
        templates that are available when creating a server using the 
        server/create-function.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/server/templates/`


<a name="serverallowedarguments"></a>
[Back to table of contents.](#top)

##server/allowedarguments

Url: `https://api.glesys.com/server/allowedarguments`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: ***serverid***

Description: Lists the allowed arguments for some
        of the functions in this module such as disksize, cpucores etc.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/server/allowedarguments/`


<a name="serverresourceusage"></a>
[Back to table of contents.](#top)

##server/resourceusage

Url: `https://api.glesys.com/server/resourceusage`

Method: Both Https POST and GET

Required arguments: ***serverid*** , ***resource*** , ***resolution***

Optional arguments: None

Description: Return resource usage over time for server. 

Example: `curl -X POST -d serverid=[data]&resource=[data]&resolution=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/resourceusage/`


<a name="servercosts"></a>
[Back to table of contents.](#top)

##server/costs

Url: `https://api.glesys.com/server/costs`

Method: Both Https POST and GET

Required arguments: ***serverid***

Optional arguments: None

Description: TODO

Example: `curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/costs/`

###ip
<a name="iplistfree"></a>
[Back to table of contents.](#top)

##ip/listfree

Url: `https://api.glesys.com/ip/listfree`

Method: Both Https POST and GET

Required arguments: ***ipversion*** , ***datacenter*** , ***platform***

Optional arguments: None

Description: Get a list of all ip adresses that are 
        available and not used on any account or server.

Example: `curl -X POST -d ipversion=[data]&datacenter=[data]&platform=[data] -k --basic -u :[API-KEY] https://api.glesys.com/ip/listfree/`


<a name="iplistown"></a>
[Back to table of contents.](#top)

##ip/listown

Url: `https://api.glesys.com/ip/listown`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: ***used*** , ***serverid*** , ***ipversion*** , ***datacenter*** , ***platform***

Description: List all ip adresses that are reserved
        on this account. This is both ip-adresses that are beeing used by 
        servers and those that are free, on this account. You are able to filter
        the results using the optional arguments.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/ip/listown/`


<a name="ipdetails"></a>
[Back to table of contents.](#top)

##ip/details

Url: `https://api.glesys.com/ip/details`

Method: Both Https POST and GET

Required arguments: ***ipaddress***

Optional arguments: None

Description: Get detailed information about an
        ip-address such as gateway and netmask. This information is not
        available, or needed, on all platforms.

Example: `curl -X POST -d ipaddress=[data] -k --basic -u :[API-KEY] https://api.glesys.com/ip/details/`


<a name="iptake"></a>
[Back to table of contents.](#top)

##ip/take

Url: `https://api.glesys.com/ip/take`

Method: Only Https POST

Required arguments: ***ipaddress***

Optional arguments: None

Description: Take an free ip and add it to this account.
        You can list free ips with the function ip/listfree. Once you have 
        reserved an free ip on this account you can add it to a server with
        the ip/add function.

Example: `curl -X POST -d ipaddress=[data] -k --basic -u :[API-KEY] https://api.glesys.com/ip/take/`


<a name="iprelease"></a>
[Back to table of contents.](#top)

##ip/release

Url: `https://api.glesys.com/ip/release`

Method: Only Https POST

Required arguments: ***ipaddress***

Optional arguments: None

Description: Return an unused ip-address to the pool 
        of free ips. This ip cannot be allocated to an server.
        If it is, you have to remove it first with the ip/remove
        function before you can release it with ip/release.

Example: `curl -X POST -d ipaddress=[data] -k --basic -u :[API-KEY] https://api.glesys.com/ip/release/`


<a name="ipadd"></a>
[Back to table of contents.](#top)

##ip/add

Url: `https://api.glesys.com/ip/add`

Method: Only Https POST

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

Example: `curl -X POST -d serverid=[data]&ipaddress=[data] -k --basic -u :[API-KEY] https://api.glesys.com/ip/add/`


<a name="ipremove"></a>
[Back to table of contents.](#top)

##ip/remove

Url: `https://api.glesys.com/ip/remove`

Method: Only Https POST

Required arguments: ***ipaddress***

Optional arguments: ***release***

Description: Remove an ip from a server. This does not 
        release it back to GleSYS pool of free ips. It just removes it from 
        the server and keeps it on the account so that you can use it for 
        other servers or the same server at a later time. If you want to 
        remove the ip from this account entirely, use the function ip/release.

Example: `curl -X POST -d ipaddress=[data] -k --basic -u :[API-KEY] https://api.glesys.com/ip/remove/`


<a name="ipsetptr"></a>
[Back to table of contents.](#top)

##ip/setptr

Url: `https://api.glesys.com/ip/setptr`

Method: Only Https POST

Required arguments: ***ipaddress*** , ***data***

Optional arguments: None

Description: Sets PTR data for an IP. Use ip/listown or ip/details to get current PTR data

Example: `curl -X POST -d ipaddress=[data]&data=[data] -k --basic -u :[API-KEY] https://api.glesys.com/ip/setptr/`


<a name="ipresetptr"></a>
[Back to table of contents.](#top)

##ip/resetptr

Url: `https://api.glesys.com/ip/resetptr`

Method: Only Https POST

Required arguments: ***ipaddress***

Optional arguments: None

Description: Resets PTR to default value

Example: `curl -X POST -d ipaddress=[data] -k --basic -u :[API-KEY] https://api.glesys.com/ip/resetptr/`

###domain
<a name="domainlist"></a>
[Back to table of contents.](#top)

##domain/list

Url: `https://api.glesys.com/domain/list`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: Get a list of all domains on this account. The glesysnameserver-item in the returned 
        data shows if this domain actually uses glesys nameservers or not. It looks in the domains NS-records for .namesystem.se

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/domain/list/`


<a name="domainadd"></a>
[Back to table of contents.](#top)

##domain/add

Url: `https://api.glesys.com/domain/add`

Method: Only Https POST

Required arguments: ***domainname***

Optional arguments: ***primarynameserver*** , ***responsibleperson*** , ***ttl*** , ***refresh*** , ***retry*** , ***expire*** , ***minimum*** , ***createrecords***

Description: Add a domain to our dns-system. Some default records will be created on the domain.
        If the optional argument create_records is set to 0, only NS and SOA records will be created by default.

Example: `curl -X POST -d domainname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/add/`


<a name="domaindetails"></a>
[Back to table of contents.](#top)

##domain/details

Url: `https://api.glesys.com/domain/details`

Method: Both Https POST and GET

Required arguments: ***domainname***

Optional arguments: None

Description: TODO

Example: `curl -X POST -d domainname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/details/`


<a name="domainedit"></a>
[Back to table of contents.](#top)

##domain/edit

Url: `https://api.glesys.com/domain/edit`

Method: Only Https POST

Required arguments: ***domainname***

Optional arguments: ***primarynameserver*** , ***responsibleperson*** , ***ttl*** , ***refresh*** , ***retry*** , ***expire*** , ***minimum***

Description: edit soa for a domain in our dns-system

Example: `curl -X POST -d domainname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/edit/`


<a name="domaindelete"></a>
[Back to table of contents.](#top)

##domain/delete

Url: `https://api.glesys.com/domain/delete`

Method: Only Https POST

Required arguments: ***domainname***

Optional arguments: None

Description: Delete a domain from the dns system

Example: `curl -X POST -d domainname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/delete/`


<a name="domainupdaterecord"></a>
[Back to table of contents.](#top)

##domain/updaterecord

Url: `https://api.glesys.com/domain/updaterecord`

Method: Only Https POST

Required arguments: ***recordid***

Optional arguments: ***ttl*** , ***host*** , ***type*** , ***data***

Description: Update a records dns information

Example: `curl -X POST -d recordid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/updaterecord/`


<a name="domainlistrecords"></a>
[Back to table of contents.](#top)

##domain/listrecords

Url: `https://api.glesys.com/domain/listrecords`

Method: Only Https POST

Required arguments: ***domainname***

Optional arguments: None

Description: List records for a given domain (including recordid).

Example: `curl -X POST -d domainname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/listrecords/`


<a name="domainaddrecord"></a>
[Back to table of contents.](#top)

##domain/addrecord

Url: `https://api.glesys.com/domain/addrecord`

Method: Only Https POST

Required arguments: ***domainname*** , ***host*** , ***type*** , ***data***

Optional arguments: ***ttl***

Description: TODO

Example: `curl -X POST -d domainname=[data]&host=[data]&type=[data]&data=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/addrecord/`


<a name="domaindeleterecord"></a>
[Back to table of contents.](#top)

##domain/deleterecord

Url: `https://api.glesys.com/domain/deleterecord`

Method: Only Https POST

Required arguments: ***recordid***

Optional arguments: None

Description: removes a dns record from a domain. Get the recordid using domain/listrecords.

Example: `curl -X POST -d recordid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/deleterecord/`

###archive
<a name="archivedetails"></a>
[Back to table of contents.](#top)

##archive/details

Url: `https://api.glesys.com/archive/details`

Method: Both Https POST and GET

Required arguments: ***username***

Optional arguments: None

Description: Get detailed information about an archive volume.

Example: `curl -X POST -d username=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/details/`


<a name="archivedelete"></a>
[Back to table of contents.](#top)

##archive/delete

Url: `https://api.glesys.com/archive/delete`

Method: Only Https POST

Required arguments: ***username***

Optional arguments: None

Description: Delete a archive volume. All files on the volume 

Example: `curl -X POST -d username=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/delete/`


<a name="archivelist"></a>
[Back to table of contents.](#top)

##archive/list

Url: `https://api.glesys.com/archive/list`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: Lists all active disks on this account.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/archive/list/`


<a name="archivecreate"></a>
[Back to table of contents.](#top)

##archive/create

Url: `https://api.glesys.com/archive/create`

Method: Only Https POST

Required arguments: ***username*** , ***password*** , ***size***

Optional arguments: None

Description: Create a new backup volume. Size is in gigabytes.

Example: `curl -X POST -d username=[data]&password=[data]&size=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/create/`


<a name="archivechangepassword"></a>
[Back to table of contents.](#top)

##archive/changepassword

Url: `https://api.glesys.com/archive/changepassword`

Method: Only Https POST

Required arguments: ***username*** , ***password***

Optional arguments: None

Description: Change the password for an archive user.

Example: `curl -X POST -d username=[data]&password=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/changepassword/`


<a name="archiveresize"></a>
[Back to table of contents.](#top)

##archive/resize

Url: `https://api.glesys.com/archive/resize`

Method: Only Https POST

Required arguments: ***username*** , ***size***

Optional arguments: None

Description: Resize an archive volume. It is only 
        possible to upgrade the size of the disk. Downgrading is currently
        not supported. If you need to downgrade, please create a new volume
        and transfer all data to the new volume. Then delete the old volume.

Example: `curl -X POST -d username=[data]&size=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/resize/`


<a name="archiveallowedarguments"></a>
[Back to table of contents.](#top)

##archive/allowedarguments

Url: `https://api.glesys.com/archive/allowedarguments`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: Lists the allowed arguments for some
        of the functions in this module such as archivesize.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/archive/allowedarguments/`

###email
<a name="emailoverview"></a>
[Back to table of contents.](#top)

##email/overview

Url: `https://api.glesys.com/email/overview`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: Returns a overview of all domains and count of emailaccounts and alias.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/email/overview/`


<a name="emaillist"></a>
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


<a name="emaileditaccount"></a>
[Back to table of contents.](#top)

##email/editaccount

Url: `https://api.glesys.com/email/editaccount`

Method: Only Https POST

Required arguments: ***emailaccount***

Optional arguments: ***antispamlevel*** , ***antivirus*** , ***password*** , ***autorespond*** , ***autorespondsaveemail*** , ***autorespondmessage***

Description: TODO

Example: `curl -X POST -d emailaccount=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/editaccount/`


<a name="emaildelete"></a>
[Back to table of contents.](#top)

##email/delete

Url: `https://api.glesys.com/email/delete`

Method: Only Https POST

Required arguments: ***email***

Optional arguments: None

Description: Delete an email-account or alias.

Example: `curl -X POST -d email=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/delete/`


<a name="emailcreateaccount"></a>
[Back to table of contents.](#top)

##email/createaccount

Url: `https://api.glesys.com/email/createaccount`

Method: Only Https POST

Required arguments: ***emailaccount*** , ***password***

Optional arguments: ***antispamlevel*** , ***antivirus*** , ***autorespond*** , ***autorespondsaveemail*** , ***autorespondmessage***

Description: Create an email account.

Example: `curl -X POST -d emailaccount=[data]&password=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/createaccount/`


<a name="emailquota"></a>
[Back to table of contents.](#top)

##email/quota

Url: `https://api.glesys.com/email/quota`

Method: Both Https POST and GET

Required arguments: ***emailaccount***

Optional arguments: None

Description: Gets quota information about an account. How much is being used and how much is available.

Example: `curl -X POST -d emailaccount=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/quota/`


<a name="emailcreatealias"></a>
[Back to table of contents.](#top)

##email/createalias

Url: `https://api.glesys.com/email/createalias`

Method: Only Https POST

Required arguments: ***emailalias*** , ***goto***

Optional arguments: None

Description: Create an email alias.

Example: `curl -X POST -d emailalias=[data]&goto=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/createalias/`


<a name="emaileditalias"></a>
[Back to table of contents.](#top)

##email/editalias

Url: `https://api.glesys.com/email/editalias`

Method: Only Https POST

Required arguments: ***emailalias*** , ***goto***

Optional arguments: None

Description: Edit an email alias.

Example: `curl -X POST -d emailalias=[data]&goto=[data] -k --basic -u :[API-KEY] https://api.glesys.com/email/editalias/`

###invoice
<a name="invoicesettings"></a>
[Back to table of contents.](#top)

##invoice/settings

Url: `https://api.glesys.com/invoice/settings`

Method: Only Https POST

Required arguments: None

Optional arguments: ***invoicemethod*** , ***invoiceemailaddress*** , ***vatnumber***

Description: Change invoice method and invoice email address.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/invoice/settings/`


<a name="invoicebillingperiod"></a>
[Back to table of contents.](#top)

##invoice/billingperiod

Url: `https://api.glesys.com/invoice/billingperiod`

Method: Only Https POST

Required arguments: None

Optional arguments: ***account*** , ***interval***

Description: TODO

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/invoice/billingperiod/`


<a name="invoicelist"></a>
[Back to table of contents.](#top)

##invoice/list

Url: `https://api.glesys.com/invoice/list`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: List all invoices of the customer that own this account.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/invoice/list/`


<a name="invoicenext"></a>
[Back to table of contents.](#top)

##invoice/next

Url: `https://api.glesys.com/invoice/next`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: Shows an estimation of what the next invoice will look like.
        This shows costs for servers, changes, what has been changed and summaries.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/invoice/next/`


<a name="invoicepaymenthistory"></a>
[Back to table of contents.](#top)

##invoice/paymenthistory

Url: `https://api.glesys.com/invoice/paymenthistory`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: TODO

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/invoice/paymenthistory/`

###changelog
<a name="changelogapi"></a>
[Back to table of contents.](#top)

##changelog/api

Url: `https://api.glesys.com/changelog/api`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: Returns the changelog for api (https://api.glesys.com)

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/changelog/api/`


<a name="changelogcontrolpanel"></a>
[Back to table of contents.](#top)

##changelog/controlpanel

Url: `https://api.glesys.com/changelog/controlpanel`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: Returns the changelog for glesys controlpanel (https://customer.glesys.com)

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/changelog/controlpanel/`

###customer
<a name="customercontactinfo"></a>
[Back to table of contents.](#top)

##customer/contactinfo

Url: `https://api.glesys.com/customer/contactinfo`

Method: Only Https POST

Required arguments: None

Optional arguments: ***companyname*** , ***contactperson*** , ***invoicereference*** , ***address*** , ***zipcode*** , ***city*** , ***country*** , ***nationalidnumber*** , ***phonenumber*** , ***email*** , ***invoiceaddress*** , ***invoicezipcode*** , ***invoicecity*** , ***invoicecountry*** , ***separateinvoiceaddress***

Description: List and change contact and invoicing information about this customer.
        You can also set if you want an separate invoice address or not.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/customer/contactinfo/`

###livechat
<a name="livechatnewsession"></a>
[Back to table of contents.](#top)

##livechat/newsession

Url: `https://api.glesys.com/livechat/newsession`

Method: Only Https POST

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


<a name="livechatgetmessages"></a>
[Back to table of contents.](#top)

##livechat/getmessages

Url: `https://api.glesys.com/livechat/getmessages`

Method: Both Https POST and GET

Required arguments: ***sessionid*** , ***sessionkey***

Optional arguments: ***onlynew***

Description: Gets all messages in the current chat session. If you set the optional parameter
                                           onlynew to true, you will only get new messages. All calls to getmessages marks
                                           all messages in the current session as old.

Example: `curl -X POST -d sessionid=[data]&sessionkey=[data] -k --basic -u :[API-KEY] https://api.glesys.com/livechat/getmessages/`


<a name="livechatclosesession"></a>
[Back to table of contents.](#top)

##livechat/closesession

Url: `https://api.glesys.com/livechat/closesession`

Method: Only Https POST

Required arguments: ***sessionid*** , ***sessionkey***

Optional arguments: None

Description: Closes the current session.

Example: `curl -X POST -d sessionid=[data]&sessionkey=[data] -k --basic -u :[API-KEY] https://api.glesys.com/livechat/closesession/`


<a name="livechatpostmessage"></a>
[Back to table of contents.](#top)

##livechat/postmessage

Url: `https://api.glesys.com/livechat/postmessage`

Method: Only Https POST

Required arguments: ***sessionid*** , ***sessionkey*** , ***message***

Optional arguments: None

Description: Posts a message to the current session.

Example: `curl -X POST -d sessionid=[data]&sessionkey=[data]&message=[data] -k --basic -u :[API-KEY] https://api.glesys.com/livechat/postmessage/`


<a name="livechatstatus"></a>
[Back to table of contents.](#top)

##livechat/status

Url: `https://api.glesys.com/livechat/status`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: Get information about if the livechat is opened or closed.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/livechat/status/`


<a name="livechatsessioninfo"></a>
[Back to table of contents.](#top)

##livechat/sessioninfo

Url: `https://api.glesys.com/livechat/sessioninfo`

Method: Only Https POST

Required arguments: ***sessionid*** , ***sessionkey***

Optional arguments: None

Description: This function can be used to know if the current session is active or not.

Example: `curl -X POST -d sessionid=[data]&sessionkey=[data] -k --basic -u :[API-KEY] https://api.glesys.com/livechat/sessioninfo/`

###account
<a name="accountchangepassword"></a>
[Back to table of contents.](#top)

##account/changepassword

Url: `https://api.glesys.com/account/changepassword`

Method: Only Https POST

Required arguments: ***password***

Optional arguments: None

Description: TODO

Example: `curl -X POST -d password=[data] -k --basic -u :[API-KEY] https://api.glesys.com/account/changepassword/`


<a name="accountinfo"></a>
[Back to table of contents.](#top)

##account/info

Url: `https://api.glesys.com/account/info`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: Provides information about the currently logged in account.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/account/info/`
