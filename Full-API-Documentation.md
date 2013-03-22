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

##ip


##domain


##archive


##email


##invoice


##changelog


##customer


##livechat

1. [newsession](#livechatnewsession)
1. [getmessages](#livechatgetmessages)
1. [closesession](#livechatclosesession)
1. [postmessage](#livechatpostmessage)
1. [status](#livechatstatus)
1. [sessioninfo](#livechatsessioninfo)

##account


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

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/server/list/`

[Back to table of contents.](#top)

<a name='serverdetails'></a>
##server/details

Url: `https://api.glesys.com/server/details`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: ***includestate***

Description: Get detailed information about a server such as hostname, hardware configuration (cpu, memory and disk), ip adresses, cost, transfer, os and more.
        'state' in the output will be set to null if the input parameter 'includestate' is set to false. If it is set to true it will return 'running', 'stopped' or 'locked'. The default value for 'includestate' is false, for performance reasons.

Example: `curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/details/`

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

Example: `curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/status/`

[Back to table of contents.](#top)

<a name='serverreboot'></a>
##server/reboot

Url: `https://api.glesys.com/server/reboot`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: None

Description: Reboots a server. Does the same thing as server/stop with type set to reboot.

Example: `curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/reboot/`

[Back to table of contents.](#top)

<a name='serverstop'></a>
##server/stop

Url: `https://api.glesys.com/server/stop`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***type***

Description: Shutdown, power off or reboot a server. Not all shutdown types are supported on all platforms. Only Xen supports a hard power off.

Example: `curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/stop/`

[Back to table of contents.](#top)

<a name='serverstart'></a>
##server/start

Url: `https://api.glesys.com/server/start`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: None

Description: Power up (boot) a server.

Example: `curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/start/`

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

Example: `curl -X POST -d datacenter=[data]&platform=[data]&hostname=[data]&templatename=[data]&disksize=[data]&memorysize=[data]&cpucores=[data]&rootpassword=[data]&transfer=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/create/`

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

Example: `curl -X POST -d serverid=[data]&keepip=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/destroy/`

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

Example: `curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/edit/`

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

Example: `curl -X POST -d serverid=[data]&hostname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/clone/`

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

Example: `curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/limits/`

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

Example: `curl -X POST -d serverid=[data]&type=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/resetlimit/`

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

Example: `curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/console/`

[Back to table of contents.](#top)

<a name='serverresetpassword'></a>
##server/resetpassword

Url: `https://api.glesys.com/server/resetpassword`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***rootpassword***

Optional arguments: None

Description: Reset the root-password of a OpenVZ-server to a password of your choice.

Example: `curl -X POST -d serverid=[data]&rootpassword=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/resetpassword/`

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

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/server/templates/`

[Back to table of contents.](#top)

<a name='serverallowedarguments'></a>
##server/allowedarguments

Url: `https://api.glesys.com/server/allowedarguments`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: ***serverid***

Description: Lists the allowed arguments for some
        of the functions in this module such as disksize, cpucores etc.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/server/allowedarguments/`

[Back to table of contents.](#top)

<a name='serverresourceusage'></a>
##server/resourceusage

Url: `https://api.glesys.com/server/resourceusage`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid*** , ***resource*** , ***resolution***

Optional arguments: None

Description: Return resource usage over time for server. 

Example: `curl -X POST -d serverid=[data]&resource=[data]&resolution=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/resourceusage/`

[Back to table of contents.](#top)

<a name='servercosts'></a>
##server/costs

Url: `https://api.glesys.com/server/costs`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: None

Description: List all costs for this server such as cpu-, memory-, license- and managed hosting-costs and more.

Example: `curl -X POST -d serverid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/server/costs/`

[Back to table of contents.](#top)

#ip module

#domain module

#archive module

#email module

#invoice module

#changelog module

#customer module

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

