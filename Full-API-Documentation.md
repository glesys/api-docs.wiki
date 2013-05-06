#Full API Documentation

##server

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
1. [listiso](#serverlistiso)
1. [mountiso](#servermountiso)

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


##archive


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

<a name='serverlist'></a>
##server/list

Url: `https://api.glesys.com/server/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of all servers on this account.

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/server/list/

[Back to table of contents.](#top)

<a name='serverdetails'></a>
##server/details

Url: `https://api.glesys.com/server/details`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: ***includestate***

Description: Get detailed information about a server such as hostname, hardware configuration (cpu, memory and disk), ip adresses, cost, transfer, os and more.
        'state' in the output will be set to null if the input parameter 'includestate' is set to false. If it is set to true it will return 'running', 'stopped' or 'locked'. The default value for 'includestate' is false, for performance reasons.

Example: 

    curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/details/

[Back to table of contents.](#top)

<a name='serverstatus'></a>
##server/status

Url: `https://api.glesys.com/server/status`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: ***statustype***

Description: Get status information about a server.
        This information may contain on/off-status, cpu/memory/hdd-usage,
        bandwidth consumption and uptime. Not all information is supported
        by all platforms.

Example: 

    curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/status/

[Back to table of contents.](#top)

<a name='serverreboot'></a>
##server/reboot

Url: `https://api.glesys.com/server/reboot`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: None

Description: Reboots a server. Does the same thing as server/stop with type set to reboot.

Example: 

    curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/reboot/

[Back to table of contents.](#top)

<a name='serverstop'></a>
##server/stop

Url: `https://api.glesys.com/server/stop`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***type***

Description: Shutdown, power off or reboot a server. Not all shutdown types are supported on all platforms. Only Xen supports a hard power off.

Example: 

    curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/stop/

[Back to table of contents.](#top)

<a name='serverstart'></a>
##server/start

Url: `https://api.glesys.com/server/start`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: None

Description: Power up (boot) a server.

Example: 

    curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/start/

[Back to table of contents.](#top)

<a name='servercreate'></a>
##server/create

Url: `https://api.glesys.com/server/create`

Method: Only Https **POST**

Required arguments: ***datacenter*** , ***platform*** , ***hostname*** , ***templatename*** , ***disksize*** , ***memorysize*** , ***cpucores*** , ***rootpassword*** , ***transfer***

Optional arguments: ***description*** , ***ip*** , ***ipv6***

Description: Create a new virtual server.
        An Xen server needs an ip-address when created. If you use the word 'any' as an argument,
        instead of an ip address, one will be choosen for you, automatically.
        If you dont supply the ip argument, one will be choosen for you.

Example: 

    curl -X POST -d datacenter=[data]&platform=[data]&hostname=[data]&templatename=[data]&disksize=[data]&memorysize=[data]&cpucores=[data]&rootpassword=[data]&transfer=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/create/

[Back to table of contents.](#top)

<a name='serverdestroy'></a>
##server/destroy

Url: `https://api.glesys.com/server/destroy`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***keepip***

Optional arguments: None

Description: Destroy a server and remove all files
        on it. This change is final and cannot be undone. You will NOT
        be asked for confirmation.

Example: 

    curl -X POST -d serverid=[data]&keepip=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/destroy/

[Back to table of contents.](#top)

<a name='serveredit'></a>
##server/edit

Url: `https://api.glesys.com/server/edit`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***disksize*** , ***memorysize*** , ***cpucores*** , ***transfer*** , ***hostname*** , ***description***

Description: Edit the configuration of a server.
        You can change such parameters as amount of cpu cores, memory, hdd and transfer.
        Most arguments are optional so you can change all, none or just a few of the parameters at a time.

Example: 

    curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/edit/

[Back to table of contents.](#top)

<a name='serverclone'></a>
##server/clone

Url: `https://api.glesys.com/server/clone`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***hostname***

Optional arguments: ***disksize*** , ***memorysize*** , ***cpucores*** , ***transfer*** , ***description*** , ***datacenter***

Description: Create an copy (clone) of another server.
        This copies all files on the server. It will not boot the clone when
        the cloning is done. This has to be done manually. The ip-adresses
        are not moved from the original servers. The clone will not have any
        ip-address so if one is needed it should be added by the ip/add-function.
        Cloning is only supported on the OpenVZ-platform.

Example: 

    curl -X POST -d serverid=[data]&hostname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/clone/

[Back to table of contents.](#top)

<a name='serverlimits'></a>
##server/limits

Url: `https://api.glesys.com/server/limits`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: None

Description: Only for OpenVZ. Get the beancounter limits for a server.
        The limits lets you know if you have exceeded any of the limits that are
        set for your server. These are limitations such as allocated memory, open files and more.
        More information about the parameters returned by this function can be found at http://wiki.openvz.org/UBC .
        You can reset the failcount of a limit using the function server/resetlimit.

Example: 

    curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/limits/

[Back to table of contents.](#top)

<a name='serverresetlimit'></a>
##server/resetlimit

Url: `https://api.glesys.com/server/resetlimit`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***type***

Optional arguments: None

Description: Only for OpenVZ. Resets the failcount
        for a beancounters limit to zero. See the documentation for server/limits
        for more information.

Example: 

    curl -X POST -d serverid=[data]&type=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/resetlimit/

[Back to table of contents.](#top)

<a name='serverconsole'></a>
##server/console

Url: `https://api.glesys.com/server/console`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: None

Description: Get all the connection information you
        need to be able to connect to an server with VNC. This gives you console
        access and could be useful if you have locked yourself out using a
        firewall, or in a number of other situations.

Example: 

    curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/console/

[Back to table of contents.](#top)

<a name='serverresetpassword'></a>
##server/resetpassword

Url: `https://api.glesys.com/server/resetpassword`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***rootpassword***

Optional arguments: None

Description: Reset the root-password of a OpenVZ-server to a password of your choice.

Example: 

    curl -X POST -d serverid=[data]&rootpassword=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/resetpassword/

[Back to table of contents.](#top)

<a name='servertemplates'></a>
##server/templates

Url: `https://api.glesys.com/server/templates`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of all operating system
        templates that are available when creating a server using the
        server/create-function.

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/server/templates/

[Back to table of contents.](#top)

<a name='serverallowedarguments'></a>
##server/allowedarguments

Url: `https://api.glesys.com/server/allowedarguments`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: ***serverid***

Description: Lists the allowed arguments for some
        of the functions in this module such as disksize, cpucores etc.

Example: 

    curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/server/allowedarguments/

[Back to table of contents.](#top)

<a name='serverresourceusage'></a>
##server/resourceusage

Url: `https://api.glesys.com/server/resourceusage`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid*** , ***resource*** , ***resolution***

Optional arguments: None

Description: Return resource usage over time for server. 

Example: 

    curl -X POST -d serverid=[data]&resource=[data]&resolution=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/resourceusage/

[Back to table of contents.](#top)

<a name='servercosts'></a>
##server/costs

Url: `https://api.glesys.com/server/costs`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: None

Description: List all costs for this server such as cpu-, memory-, license- and managed hosting-costs and more.

Example: 

    curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/costs/

[Back to table of contents.](#top)

<a name='serverlistiso'></a>
##server/listiso

Url: `https://api.glesys.com/server/listiso`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: None

Description: TODO

Example: 

    curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/listiso/

[Back to table of contents.](#top)

<a name='servermountiso'></a>
##server/mountiso

Url: `https://api.glesys.com/server/mountiso`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: ***isofile***

Description: TODO

Example: 

    curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/mountiso/

[Back to table of contents.](#top)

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

#archive module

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

