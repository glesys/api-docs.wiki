# API Documentation

<a name='top'></a>
## server

1. [list](#serverlist)
1. [details](#serverdetails)
1. [status](#serverstatus)
1. [networkadapters](#servernetworkadapters)
1. [backup](#serverbackup)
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
1. [addiso](#serveraddiso)

## ip

1. [listfree](#iplistfree)
1. [listown](#iplistown)
1. [details](#ipdetails)
1. [take](#iptake)
1. [release](#iprelease)
1. [add](#ipadd)
1. [remove](#ipremove)
1. [setptr](#ipsetptr)
1. [resetptr](#ipresetptr)

## domain

1. [list](#domainlist)
1. [add](#domainadd)
1. [register](#domainregister)
1. [transfer](#domaintransfer)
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
1. [allowedarguments](#domainallowedarguments)
1. [changenameservers](#domainchangenameservers)
1. [legacywebhosting](#domainlegacywebhosting)

## archive

1. [details](#archivedetails)
1. [delete](#archivedelete)
1. [list](#archivelist)
1. [create](#archivecreate)
1. [changepassword](#archivechangepassword)
1. [resize](#archiveresize)
1. [changedescription](#archivechangedescription)
1. [allowedarguments](#archiveallowedarguments)

## email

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

## invoice

1. [allowedarguments](#invoiceallowedarguments)
1. [billingperiod](#invoicebillingperiod)
1. [settings](#invoicesettings)
1. [list](#invoicelist)
1. [next](#invoicenext)
1. [paymenthistory](#invoicepaymenthistory)
1. [paybypaypal](#invoicepaybypaypal)

## changelog

1. [api](#changelogapi)
1. [controlpanel](#changelogcontrolpanel)

## country

1. [list](#countrylist)
1. [details](#countrydetails)

## customer

1. [info](#customerinfo)
1. [contactinfo](#customercontactinfo)
1. [listcollaborators](#customerlistcollaborators)
1. [listprojects](#customerlistprojects)
1. [editcollaborator](#customereditcollaborator)
1. [removecollaborator](#customerremovecollaborator)
1. [createproject](#customercreateproject)
1. [renameproject](#customerrenameproject)

## livechat

1. [newsession](#livechatnewsession)
1. [getmessages](#livechatgetmessages)
1. [closesession](#livechatclosesession)
1. [postmessage](#livechatpostmessage)
1. [status](#livechatstatus)
1. [sessioninfo](#livechatsessioninfo)

## account

1. [info](#accountinfo)

## paymentcard

1. [list](#paymentcardlist)
1. [delete](#paymentcarddelete)
1. [edit](#paymentcardedit)
1. [add](#paymentcardadd)
1. [payinvoices](#paymentcardpayinvoices)

## contactperson

1. [list](#contactpersonlist)

## transaction

1. [list](#transactionlist)
1. [cancel](#transactioncancel)
1. [start](#transactionstart)
1. [acknowledge](#transactionacknowledge)

## vpn

1. [listusers](#vpnlistusers)
1. [createuser](#vpncreateuser)
1. [deleteuser](#vpndeleteuser)
1. [edituser](#vpnedituser)

## loadbalancer

1. [list](#loadbalancerlist)
1. [details](#loadbalancerdetails)
1. [create](#loadbalancercreate)
1. [edit](#loadbalanceredit)
1. [destroy](#loadbalancerdestroy)
1. [addfrontend](#loadbalanceraddfrontend)
1. [editfrontend](#loadbalancereditfrontend)
1. [removefrontend](#loadbalancerremovefrontend)
1. [addbackend](#loadbalanceraddbackend)
1. [editbackend](#loadbalancereditbackend)
1. [removebackend](#loadbalancerremovebackend)
1. [addtarget](#loadbalanceraddtarget)
1. [edittarget](#loadbalanceredittarget)
1. [enabletarget](#loadbalancerenabletarget)
1. [disabletarget](#loadbalancerdisabletarget)
1. [removetarget](#loadbalancerremovetarget)
1. [addcertificate](#loadbalanceraddcertificate)
1. [listcertificate](#loadbalancerlistcertificate)
1. [removecertificate](#loadbalancerremovecertificate)
1. [errors](#loadbalancererrors)
1. [addtoblacklist](#loadbalanceraddtoblacklist)
1. [removefromblacklist](#loadbalancerremovefromblacklist)

## user

1. [register](#userregister)
1. [details](#userdetails)
1. [edit](#useredit)
1. [addphonenumber](#useraddphonenumber)
1. [removephonenumber](#userremovephonenumber)
1. [login](#userlogin)
1. [logout](#userlogout)
1. [enabletwofactor](#userenabletwofactor)
1. [disabletwofactor](#userdisabletwofactor)
1. [changepassword](#userchangepassword)
1. [listorganizations](#userlistorganizations)
1. [searchdata](#usersearchdata)

## api

1. [maintenance](#apimaintenance)
1. [serviceinfo](#apiserviceinfo)
1. [listfunctions](#apilistfunctions)

## sshkey

1. [add](#sshkeyadd)
1. [list](#sshkeylist)
1. [remove](#sshkeyremove)

## networkadapter

1. [create](#networkadaptercreate)
1. [details](#networkadapterdetails)
1. [edit](#networkadapteredit)
1. [delete](#networkadapterdelete)

## network

1. [list](#networklist)
1. [details](#networkdetails)
1. [create](#networkcreate)
1. [delete](#networkdelete)
1. [edit](#networkedit)

## filestorage

1. [createvolume](#filestoragecreatevolume)
1. [listvolumes](#filestoragelistvolumes)
1. [volumedetails](#filestoragevolumedetails)
1. [editvolume](#filestorageeditvolume)
1. [deletevolume](#filestoragedeletevolume)
1. [resourceusage](#filestorageresourceusage)
1. [listplans](#filestoragelistplans)

# server module

_Manage servers in the GleSYS server platforms._

## Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

## Functions

<a name='serverlist'></a>
### server/list

Url: `https://api.glesys.com/server/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of all servers on this account.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/list/

[Back to table of contents.](#top)

<a name='serverdetails'></a>
### server/details

Url: `https://api.glesys.com/server/details`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: ***includestate***

Description: Get detailed information about a server such as hostname, hardware configuration (cpu, memory and disk), ip adresses, cost, transfer, os and more.
        'state' in the output will be set to null if the input parameter 'includestate' is set to false. If it is set to true it will return 'running', 'stopped' or 'locked'. The default value for 'includestate' is false, for performance reasons.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" https://api.glesys.com/server/details/

[Back to table of contents.](#top)

<a name='serverstatus'></a>
### server/status

Url: `https://api.glesys.com/server/status`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: ***statustype***

Description: Get status information about a server.
        This information may contain on/off-status, cpu/memory/hdd-usage,
        bandwidth consumption and uptime. Not all information is supported
        by all platforms. To get specific details use the statustype
        parameter (comma separated for multiple).
        Cpu-, memory-, disk- and bandwidth-usage is cached for one minute.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" https://api.glesys.com/server/status/

[Back to table of contents.](#top)

<a name='servernetworkadapters'></a>
### server/networkadapters

Url: `https://api.glesys.com/server/networkadapters`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: None

Description: List networkadapters for the server.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" https://api.glesys.com/server/networkadapters/

[Back to table of contents.](#top)

<a name='serverbackup'></a>
### server/backup

Url: `https://api.glesys.com/server/backup`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***enabled***

Optional arguments: None

Description: Enable or disable backup for a server. Currently only supported for VMWare servers.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" --data-urlencode "enabled=[data]" https://api.glesys.com/server/backup/

[Back to table of contents.](#top)

<a name='serverreboot'></a>
### server/reboot

Url: `https://api.glesys.com/server/reboot`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***transactionstarttime***

Description: Reboots a server. Does the same thing as server/stop with type set to reboot.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" https://api.glesys.com/server/reboot/

[Back to table of contents.](#top)

<a name='serverstop'></a>
### server/stop

Url: `https://api.glesys.com/server/stop`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***type*** , ***transactionstarttime***

Description: Shutdown, power off or reboot a server. Not all shutdown types are supported on all platforms. Only Xen supports a hard power off.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" https://api.glesys.com/server/stop/

[Back to table of contents.](#top)

<a name='serverstart'></a>
### server/start

Url: `https://api.glesys.com/server/start`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***bios***

Description: Power up (boot) a server.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" https://api.glesys.com/server/start/

[Back to table of contents.](#top)

<a name='servercreate'></a>
### server/create

Url: `https://api.glesys.com/server/create`

Method: Only Https **POST**

Required arguments: ***datacenter*** , ***platform*** , ***hostname*** , ***templatename*** , ***disksize*** , ***memorysize*** , ***cpucores***

Optional arguments: ***description*** , ***ip*** , ***ipv6*** , ***transfer*** , ***bandwidth*** , ***campaigncode*** , ***sshkeyids*** , ***sshkey*** , ***rootpassword***

Description: Create a new virtual server.
        An Xen server needs an ip-address when created. If you use the word 'any' as an argument,
        instead of an ip address, one will be choosen for you, automatically.
        If you dont supply the ip argument, one will be choosen for you, both for ipv4 and for ipv6.
        If transfer is supplied as an argument, it will automatically be converted to bandwidth to keep backwards compatibility.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "datacenter=[data]" --data-urlencode "platform=[data]" --data-urlencode "hostname=[data]" --data-urlencode "templatename=[data]" --data-urlencode "disksize=[data]" --data-urlencode "memorysize=[data]" --data-urlencode "cpucores=[data]" https://api.glesys.com/server/create/

[Back to table of contents.](#top)

<a name='serverdestroy'></a>
### server/destroy

Url: `https://api.glesys.com/server/destroy`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***keepip***

Optional arguments: None

Description: Destroy a server and remove all files on
        it. This change is final and cannot be undone. You will NOT be asked for
        confirmation. Pass `keepip=yes` to keep the server's IP addresses on
        your account – or `keepip=no` to release them back to the public pool.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" --data-urlencode "keepip=[data]" https://api.glesys.com/server/destroy/

[Back to table of contents.](#top)

<a name='serveredit'></a>
### server/edit

Url: `https://api.glesys.com/server/edit`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***disksize*** , ***memorysize*** , ***cpucores*** , ***transfer*** , ***hostname*** , ***description*** , ***bandwidth***

Description: Edit the configuration of a server.
        You can change such parameters as amount of cpu cores, memory, hdd and transfer.
        Most arguments are optional so you can change all, none or just a few of the parameters at a time.
        If transfer is supplied as an argument, it will automatically be converted to bandwidth to keep backwards compatibility.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" https://api.glesys.com/server/edit/

[Back to table of contents.](#top)

<a name='serverclone'></a>
### server/clone

Url: `https://api.glesys.com/server/clone`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***hostname***

Optional arguments: ***disksize*** , ***memorysize*** , ***cpucores*** , ***transfer*** , ***bandwidth*** , ***description*** , ***datacenter***

Description: Create an copy (clone) of another server.
        This copies all files on the server. It will not boot the clone when
        the cloning is done. This has to be done manually. The ip-adresses
        are not moved from the original servers. The clone will not have any
        ip-address so if one is needed it should be added by the ip/add-function.
        Cloning is only supported on the OpenVZ- and VmWare-platforms.
        If transfer is supplied as an argument, it will automatically be converted to bandwidth to keep backwards compatibility.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" --data-urlencode "hostname=[data]" https://api.glesys.com/server/clone/

[Back to table of contents.](#top)

<a name='serverlimits'></a>
### server/limits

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

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" https://api.glesys.com/server/limits/

[Back to table of contents.](#top)

<a name='serverresetlimit'></a>
### server/resetlimit

Url: `https://api.glesys.com/server/resetlimit`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***type***

Optional arguments: None

Description: Only for OpenVZ. Resets the failcount
        for a beancounters limit to zero. See the documentation for server/limits
        for more information.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" --data-urlencode "type=[data]" https://api.glesys.com/server/resetlimit/

[Back to table of contents.](#top)

<a name='serverconsole'></a>
### server/console

Url: `https://api.glesys.com/server/console`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: None

Description: Get all the connection information you
        need to be able to connect to an server with VNC. This gives you console
        access and could be useful if you have locked yourself out using a
        firewall, or in a number of other situations.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" https://api.glesys.com/server/console/

[Back to table of contents.](#top)

<a name='serverresetpassword'></a>
### server/resetpassword

Url: `https://api.glesys.com/server/resetpassword`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***rootpassword***

Optional arguments: None

Description: Reset the root-password of a OpenVZ-server to a password of your choice.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" --data-urlencode "rootpassword=[data]" https://api.glesys.com/server/resetpassword/

[Back to table of contents.](#top)

<a name='servertemplates'></a>
### server/templates

Url: `https://api.glesys.com/server/templates`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of all operating system
        templates that are available when creating a server using the
        server/create-function.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/templates/

[Back to table of contents.](#top)

<a name='serverallowedarguments'></a>
### server/allowedarguments

Url: `https://api.glesys.com/server/allowedarguments`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: ***serverid***

Description: Lists the allowed arguments for some
        of the functions in this module such as disksize, cpucores etc.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/allowedarguments/

[Back to table of contents.](#top)

<a name='serverresourceusage'></a>
### server/resourceusage

Url: `https://api.glesys.com/server/resourceusage`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid*** , ***resource*** , ***resolution***

Optional arguments: None

Description: Return resource usage over time for server. 

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" --data-urlencode "resource=[data]" --data-urlencode "resolution=[data]" https://api.glesys.com/server/resourceusage/

[Back to table of contents.](#top)

<a name='servercosts'></a>
### server/costs

Url: `https://api.glesys.com/server/costs`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: None

Description: List all costs for this server such as cpu-, memory-, license- and managed hosting-costs and more.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" https://api.glesys.com/server/costs/

[Back to table of contents.](#top)

<a name='serverlistiso'></a>
### server/listiso

Url: `https://api.glesys.com/server/listiso`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: None

Description: List all isos available for mounting in a virtual machine

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" https://api.glesys.com/server/listiso/

[Back to table of contents.](#top)

<a name='servermountiso'></a>
### server/mountiso

Url: `https://api.glesys.com/server/mountiso`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: ***isofile***

Description: Mount one of the isos listed in server/listiso on a virtual machine. This currently only supports vmware-servers.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" https://api.glesys.com/server/mountiso/

[Back to table of contents.](#top)

<a name='serveraddiso'></a>
### server/addiso

Url: `https://api.glesys.com/server/addiso`

Method: Only Https **POST**

Required arguments: ***archiveusername*** , ***archivepassword*** , ***archivepath***

Optional arguments: None

Description: Add a iso for future usage with server/mountiso. Upload the iso to an GleSYS archive volume and provide the path to the iso together with the username and password to the archive volume.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "archiveusername=[data]" --data-urlencode "archivepassword=[data]" --data-urlencode "archivepath=[data]" https://api.glesys.com/server/addiso/

[Back to table of contents.](#top)

# ip module

_Functions for managing IP adresses, and their PTR records._

## Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

## Functions

<a name='iplistfree'></a>
### ip/listfree

Url: `https://api.glesys.com/ip/listfree`

Method: Both Https **POST** and **GET**

Required arguments: ***ipversion*** , ***datacenter*** , ***platform***

Optional arguments: None

Description: Get a list of all ip adresses that are
        available and not used on any account or server.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "ipversion=[data]" --data-urlencode "datacenter=[data]" --data-urlencode "platform=[data]" https://api.glesys.com/ip/listfree/

[Back to table of contents.](#top)

<a name='iplistown'></a>
### ip/listown

Url: `https://api.glesys.com/ip/listown`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: ***used*** , ***serverid*** , ***ipversion*** , ***datacenter*** , ***platform***

Description: List all ip addresses that are reserved
        on this account. This is both ip-addresses that are being used by
        servers and those that are free, on this account. You are able to filter
        the results using the optional arguments.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/ip/listown/

[Back to table of contents.](#top)

<a name='ipdetails'></a>
### ip/details

Url: `https://api.glesys.com/ip/details`

Method: Both Https **POST** and **GET**

Required arguments: ***ipaddress***

Optional arguments: None

Description: Get detailed information about an
        ip-address such as gateway and netmask. This information is not
        available, or needed, on all platforms.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "ipaddress=[data]" https://api.glesys.com/ip/details/

[Back to table of contents.](#top)

<a name='iptake'></a>
### ip/take

Url: `https://api.glesys.com/ip/take`

Method: Only Https **POST**

Required arguments: ***ipaddress***

Optional arguments: None

Description: Take an free ip and add it to this account.
        You can list free ips with the function ip/listfree. Once you have
        reserved an free ip on this account you can add it to a server with
        the ip/add function.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "ipaddress=[data]" https://api.glesys.com/ip/take/

[Back to table of contents.](#top)

<a name='iprelease'></a>
### ip/release

Url: `https://api.glesys.com/ip/release`

Method: Only Https **POST**

Required arguments: ***ipaddress***

Optional arguments: None

Description: Return an unused ip-address to the pool
        of free ips. This ip cannot be allocated to an server.
        If it is, you have to remove it first with the ip/remove
        function before you can release it with ip/release.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "ipaddress=[data]" https://api.glesys.com/ip/release/

[Back to table of contents.](#top)

<a name='ipadd'></a>
### ip/add

Url: `https://api.glesys.com/ip/add`

Method: Only Https **POST**

Required arguments: ***ipaddress***

Optional arguments: ***serverid*** , ***loadbalancerid***

Description: Add an ip-adress to an server or loadbalancer.
        The ip has to be free, but reserved on this account. You are able to list
        ip-adresses with ip/listown and reserve on this account by using ip/take.
        To find free ips you can use ip/listfree. When adding an ip to
        an Xen or VMware server you have to configure the server yourself, unless the
        ip was added during the creation of the server (server/create). You
        can get detailed information such as gateway and netmask using the
        ip/details-function. You must specify one of serverid or loadbalancerid but
        not both

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "ipaddress=[data]" https://api.glesys.com/ip/add/

[Back to table of contents.](#top)

<a name='ipremove'></a>
### ip/remove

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

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "ipaddress=[data]" https://api.glesys.com/ip/remove/

[Back to table of contents.](#top)

<a name='ipsetptr'></a>
### ip/setptr

Url: `https://api.glesys.com/ip/setptr`

Method: Only Https **POST**

Required arguments: ***ipaddress*** , ***data***

Optional arguments: None

Description: Sets PTR data for an IP. Use ip/listown or ip/details to get current PTR data

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "ipaddress=[data]" --data-urlencode "data=[data]" https://api.glesys.com/ip/setptr/

[Back to table of contents.](#top)

<a name='ipresetptr'></a>
### ip/resetptr

Url: `https://api.glesys.com/ip/resetptr`

Method: Only Https **POST**

Required arguments: ***ipaddress***

Optional arguments: None

Description: Resets PTR to default value

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "ipaddress=[data]" https://api.glesys.com/ip/resetptr/

[Back to table of contents.](#top)

# domain module

_Functions to manage domains and records, such as registrations, renewals or changes to the DNS zone._

## Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

## Functions

<a name='domainlist'></a>
### domain/list

Url: `https://api.glesys.com/domain/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of all domains on this account. The glesysnameserver-item in the returned
        data shows if this domain actually uses glesys nameservers or not. It looks in the domains NS-records for .namesystem.se

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/list/

[Back to table of contents.](#top)

<a name='domainadd'></a>
### domain/add

Url: `https://api.glesys.com/domain/add`

Method: Only Https **POST**

Required arguments: ***domainname***

Optional arguments: ***primarynameserver*** , ***responsibleperson*** , ***ttl*** , ***refresh*** , ***retry*** , ***expire*** , ***minimum*** , ***createrecords***

Description: Add a domain to our dns-system. Some default records will be created on the domain.
        If the optional argument create_records is set to 0, only NS and SOA records will be created by default.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "domainname=[data]" https://api.glesys.com/domain/add/

[Back to table of contents.](#top)

<a name='domainregister'></a>
### domain/register

Url: `https://api.glesys.com/domain/register`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***email*** , ***firstname*** , ***lastname*** , ***organization*** , ***organizationnumber*** , ***address*** , ***city*** , ***zipcode*** , ***country*** , ***phonenumber***

Optional arguments: ***fax*** , ***numyears***

Description: Register a domain. The domain has to be added to the account first by calling domain/add. Always send puny-coded domains to the api if you have international characters in it. The optional argument numyears decides how many years the domain in registered for. It defaults to the lowest number of years allowed for the tld.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "domainname=[data]" --data-urlencode "email=[data]" --data-urlencode "firstname=[data]" --data-urlencode "lastname=[data]" --data-urlencode "organization=[data]" --data-urlencode "organizationnumber=[data]" --data-urlencode "address=[data]" --data-urlencode "city=[data]" --data-urlencode "zipcode=[data]" --data-urlencode "country=[data]" --data-urlencode "phonenumber=[data]" https://api.glesys.com/domain/register/

[Back to table of contents.](#top)

<a name='domaintransfer'></a>
### domain/transfer

Url: `https://api.glesys.com/domain/transfer`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***authcode*** , ***email*** , ***firstname*** , ***lastname*** , ***organization*** , ***organizationnumber*** , ***address*** , ***city*** , ***zipcode*** , ***country*** , ***phonenumber***

Optional arguments: ***fax*** , ***numyears***

Description: Transfer a domain to glesys. The domain has to be added to the account first by calling domain/add. Always send puny-coded domains to the api if you have international characters in it. The optional argument numyears decides how many years the domain in registered for. It defaults to the lowest number of years allowed for the tld.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "domainname=[data]" --data-urlencode "authcode=[data]" --data-urlencode "email=[data]" --data-urlencode "firstname=[data]" --data-urlencode "lastname=[data]" --data-urlencode "organization=[data]" --data-urlencode "organizationnumber=[data]" --data-urlencode "address=[data]" --data-urlencode "city=[data]" --data-urlencode "zipcode=[data]" --data-urlencode "country=[data]" --data-urlencode "phonenumber=[data]" https://api.glesys.com/domain/transfer/

[Back to table of contents.](#top)

<a name='domainrenew'></a>
### domain/renew

Url: `https://api.glesys.com/domain/renew`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***numyears***

Optional arguments: None

Description: Renew a domain. The domain has to be added to the account first by calling domain/add. 

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "domainname=[data]" --data-urlencode "numyears=[data]" https://api.glesys.com/domain/renew/

[Back to table of contents.](#top)

<a name='domainsetautorenew'></a>
### domain/setautorenew

Url: `https://api.glesys.com/domain/setautorenew`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***autorenew***

Optional arguments: None

Description: Activate/deactivate autorenewal for a domain.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "domainname=[data]" --data-urlencode "autorenew=[data]" https://api.glesys.com/domain/setautorenew/

[Back to table of contents.](#top)

<a name='domaindetails'></a>
### domain/details

Url: `https://api.glesys.com/domain/details`

Method: Both Https **POST** and **GET**

Required arguments: ***domainname***

Optional arguments: None

Description: Gets detailed information about this domain. This is basically the information available in the domains SOA-record.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "domainname=[data]" https://api.glesys.com/domain/details/

[Back to table of contents.](#top)

<a name='domainavailable'></a>
### domain/available

Url: `https://api.glesys.com/domain/available`

Method: Both Https **POST** and **GET**

Required arguments: ***search***

Optional arguments: None

Description: Checks if the domain is available for registration.
        You can either set search to the domain you are interested in or leave out the tld and search for all tlds that we offer for registration.
        Example: example.com or example.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "search=[data]" https://api.glesys.com/domain/available/

[Back to table of contents.](#top)

<a name='domainpricelist'></a>
### domain/pricelist

Url: `https://api.glesys.com/domain/pricelist`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all prices for all operations (registrations, transfers etc) for all TLDs supported by GleSYS.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/pricelist/

[Back to table of contents.](#top)

<a name='domainedit'></a>
### domain/edit

Url: `https://api.glesys.com/domain/edit`

Method: Only Https **POST**

Required arguments: ***domainname***

Optional arguments: ***primarynameserver*** , ***responsibleperson*** , ***ttl*** , ***refresh*** , ***retry*** , ***expire*** , ***minimum***

Description: Edit soa for a domain in our dns-system

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "domainname=[data]" https://api.glesys.com/domain/edit/

[Back to table of contents.](#top)

<a name='domaindelete'></a>
### domain/delete

Url: `https://api.glesys.com/domain/delete`

Method: Only Https **POST**

Required arguments: ***domainname***

Optional arguments: ***forcedeleteemail***

Description: Deletes a domain from the dns system. By default, you will get an error message if
        you try to delete a domain with active email accounts or active email aliases. To override this,
        and force the removal of all the emailaccounts on the domain, set the forcedeleteemail parameter to true.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "domainname=[data]" https://api.glesys.com/domain/delete/

[Back to table of contents.](#top)

<a name='domainupdaterecord'></a>
### domain/updaterecord

Url: `https://api.glesys.com/domain/updaterecord`

Method: Only Https **POST**

Required arguments: ***recordid***

Optional arguments: ***ttl*** , ***host*** , ***type*** , ***data***

Description: Update a records dns information

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "recordid=[data]" https://api.glesys.com/domain/updaterecord/

[Back to table of contents.](#top)

<a name='domainlistrecords'></a>
### domain/listrecords

Url: `https://api.glesys.com/domain/listrecords`

Method: Only Https **POST**

Required arguments: ***domainname***

Optional arguments: None

Description: List records for a given domain. This information includes the recordid.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "domainname=[data]" https://api.glesys.com/domain/listrecords/

[Back to table of contents.](#top)

<a name='domainaddrecord'></a>
### domain/addrecord

Url: `https://api.glesys.com/domain/addrecord`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***host*** , ***type*** , ***data***

Optional arguments: ***ttl***

Description: Adds a dns record to a domain

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "domainname=[data]" --data-urlencode "host=[data]" --data-urlencode "type=[data]" --data-urlencode "data=[data]" https://api.glesys.com/domain/addrecord/

[Back to table of contents.](#top)

<a name='domaindeleterecord'></a>
### domain/deleterecord

Url: `https://api.glesys.com/domain/deleterecord`

Method: Only Https **POST**

Required arguments: ***recordid***

Optional arguments: None

Description: Removes a dns record from a domain. Get the recordid from domain/listrecords

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "recordid=[data]" https://api.glesys.com/domain/deleterecord/

[Back to table of contents.](#top)

<a name='domainallowedarguments'></a>
### domain/allowedarguments

Url: `https://api.glesys.com/domain/allowedarguments`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Lists the allowed arguments for some
        of the functions in this module such as register. Some tlds require that the registering part has connections to the country.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/allowedarguments/

[Back to table of contents.](#top)

<a name='domainchangenameservers'></a>
### domain/changenameservers

Url: `https://api.glesys.com/domain/changenameservers`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***ns1*** , ***ns2***

Optional arguments: ***ns3*** , ***ns4***

Description: Change nameservers for a domain. Check the registrarinfo field in domain/details to know if this can be done for a domain.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "domainname=[data]" --data-urlencode "ns1=[data]" --data-urlencode "ns2=[data]" https://api.glesys.com/domain/changenameservers/

[Back to table of contents.](#top)

<a name='domainlegacywebhosting'></a>
### domain/legacywebhosting

Url: `https://api.glesys.com/domain/legacywebhosting`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List domains on the account that have been migrated from web hosting accounts.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/legacywebhosting/

[Back to table of contents.](#top)

# archive module

_Manage archive volumes. Get information about archive volumes and create or edit volumes._

## Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

## Functions

<a name='archivedetails'></a>
### archive/details

Url: `https://api.glesys.com/archive/details`

Method: Both Https **POST** and **GET**

Required arguments: ***username***

Optional arguments: None

Description: Get detailed information about an archive volume.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "username=[data]" https://api.glesys.com/archive/details/

[Back to table of contents.](#top)

<a name='archivedelete'></a>
### archive/delete

Url: `https://api.glesys.com/archive/delete`

Method: Only Https **POST**

Required arguments: ***username***

Optional arguments: None

Description: Delete a archive volume. All files on the volume are permanently destroyed.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "username=[data]" https://api.glesys.com/archive/delete/

[Back to table of contents.](#top)

<a name='archivelist'></a>
### archive/list

Url: `https://api.glesys.com/archive/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Lists all active disks on this account.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/archive/list/

[Back to table of contents.](#top)

<a name='archivecreate'></a>
### archive/create

Url: `https://api.glesys.com/archive/create`

Method: Only Https **POST**

Required arguments: ***username*** , ***password*** , ***size***

Optional arguments: None

Description: Create a new backup volume. Size is in gigabytes.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "username=[data]" --data-urlencode "password=[data]" --data-urlencode "size=[data]" https://api.glesys.com/archive/create/

[Back to table of contents.](#top)

<a name='archivechangepassword'></a>
### archive/changepassword

Url: `https://api.glesys.com/archive/changepassword`

Method: Only Https **POST**

Required arguments: ***username*** , ***password***

Optional arguments: None

Description: Change the password for an archive user.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "username=[data]" --data-urlencode "password=[data]" https://api.glesys.com/archive/changepassword/

[Back to table of contents.](#top)

<a name='archiveresize'></a>
### archive/resize

Url: `https://api.glesys.com/archive/resize`

Method: Only Https **POST**

Required arguments: ***username*** , ***size***

Optional arguments: None

Description: Resize an archive volume. It is only 
        possible to upgrade the size of the disk. Downgrading is currently
        not supported. If you need to downgrade, please create a new volume
        and transfer all data to the new volume. Then delete the old volume.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "username=[data]" --data-urlencode "size=[data]" https://api.glesys.com/archive/resize/

[Back to table of contents.](#top)

<a name='archivechangedescription'></a>
### archive/changedescription

Url: `https://api.glesys.com/archive/changedescription`

Method: Only Https **POST**

Required arguments: ***username*** , ***description***

Optional arguments: None

Description: Change the description of an archive.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "username=[data]" --data-urlencode "description=[data]" https://api.glesys.com/archive/changedescription/

[Back to table of contents.](#top)

<a name='archiveallowedarguments'></a>
### archive/allowedarguments

Url: `https://api.glesys.com/archive/allowedarguments`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Lists the allowed arguments for some
        of the functions in this module such as archivesize.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/archive/allowedarguments/

[Back to table of contents.](#top)

# email module

_Functions for managing email account and email aliases on domains._

## Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

## Functions

<a name='emailoverview'></a>
### email/overview

Url: `https://api.glesys.com/email/overview`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: ***filter*** , ***page***

Description: Returns an overview of all domains and the number of email accounts and aliases. The
        results can be paginated by passing the `page` parameter and the relevant pagination information will be available in the 
        `meta` property of the response object. The results can be filtered using the `filter` parameter. 
    

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/email/overview/

[Back to table of contents.](#top)

<a name='emailglobalquota'></a>
### email/globalquota

Url: `https://api.glesys.com/email/globalquota`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***globalquota***

Description: Enables the user to set and get the global quota. The global quota is the total amount of space that is allowed to be allocated to email accounts. The globalquota argument should be in MB.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/email/globalquota/

[Back to table of contents.](#top)

<a name='emaillist'></a>
### email/list

Url: `https://api.glesys.com/email/list`

Method: Both Https **POST** and **GET**

Required arguments: ***domainname***

Optional arguments: ***filter***

Description: Gets a list of all accounts and aliases of a domain with full details. It is also
        possible to filter the results by setting the optional filter parameter to an existing alias or account. Example:
        user@example.com.
        Please note that if you are getting the list using HTTP GET, you need to escape the @ in the filter (@ == %40).

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "domainname=[data]" https://api.glesys.com/email/list/

[Back to table of contents.](#top)

<a name='emaileditaccount'></a>
### email/editaccount

Url: `https://api.glesys.com/email/editaccount`

Method: Only Https **POST**

Required arguments: ***emailaccount***

Optional arguments: ***antispamlevel*** , ***antivirus*** , ***password*** , ***autorespond*** , ***autorespondsaveemail*** , ***autorespondmessage*** , ***quota*** , ***rejectspam***

Description: Edit an email account and change things like quota, password, autoresponse and antispam level.
    Allowed values for antispam is 0-5. Quota is in MB. Set rejectspam to completely reject spam instead of just marking it as spam(defaults to false).

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "emailaccount=[data]" https://api.glesys.com/email/editaccount/

[Back to table of contents.](#top)

<a name='emaildelete'></a>
### email/delete

Url: `https://api.glesys.com/email/delete`

Method: Only Https **POST**

Required arguments: ***email***

Optional arguments: None

Description: Delete an email-account or alias.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "email=[data]" https://api.glesys.com/email/delete/

[Back to table of contents.](#top)

<a name='emailcreateaccount'></a>
### email/createaccount

Url: `https://api.glesys.com/email/createaccount`

Method: Only Https **POST**

Required arguments: ***emailaccount*** , ***password***

Optional arguments: ***antispamlevel*** , ***antivirus*** , ***autorespond*** , ***autorespondsaveemail*** , ***autorespondmessage*** , ***quota*** , ***rejectspam***

Description: Create an email account. Allowed values for antispam is 0-5. Set rejectspam to completely reject spam instead of just marking it as spam (defaults to false).

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "emailaccount=[data]" --data-urlencode "password=[data]" https://api.glesys.com/email/createaccount/

[Back to table of contents.](#top)

<a name='emailquota'></a>
### email/quota

Url: `https://api.glesys.com/email/quota`

Method: Both Https **POST** and **GET**

Required arguments: ***emailaccount***

Optional arguments: None

Description: Gets quota information about an account. How much is being used and how much is available.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "emailaccount=[data]" https://api.glesys.com/email/quota/

[Back to table of contents.](#top)

<a name='emailcreatealias'></a>
### email/createalias

Url: `https://api.glesys.com/email/createalias`

Method: Only Https **POST**

Required arguments: ***emailalias*** , ***goto***

Optional arguments: None

Description: Create an email alias.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "emailalias=[data]" --data-urlencode "goto=[data]" https://api.glesys.com/email/createalias/

[Back to table of contents.](#top)

<a name='emaileditalias'></a>
### email/editalias

Url: `https://api.glesys.com/email/editalias`

Method: Only Https **POST**

Required arguments: ***emailalias*** , ***goto***

Optional arguments: None

Description: Edit an email alias.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "emailalias=[data]" --data-urlencode "goto=[data]" https://api.glesys.com/email/editalias/

[Back to table of contents.](#top)

<a name='emailcosts'></a>
### email/costs

Url: `https://api.glesys.com/email/costs`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get email related costs and pricelists.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/email/costs/

[Back to table of contents.](#top)

# invoice module

_List invoices and manage invoicing related settings._

## Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: no
    * customernumber: yes
* anonymous: no

## Functions

<a name='invoiceallowedarguments'></a>
### invoice/allowedarguments

Url: `https://api.glesys.com/invoice/allowedarguments`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Gets a list of the values that the invoice functions allow.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/invoice/allowedarguments/

[Back to table of contents.](#top)

<a name='invoicebillingperiod'></a>
### invoice/billingperiod

Url: `https://api.glesys.com/invoice/billingperiod`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***account*** , ***interval***

Description: Change the billing period of this account or another account on this customer.
        You can choose between 1 or 3 months. Not all customers are allowed to change their billing period.
        The limit mainly applies to new customers.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/invoice/billingperiod/

[Back to table of contents.](#top)

<a name='invoicesettings'></a>
### invoice/settings

Url: `https://api.glesys.com/invoice/settings`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***invoicemethod*** , ***invoiceemailaddress*** , ***vatnumber*** , ***paymentdays***

Description: Change invoice method and invoice email address.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/invoice/settings/

[Back to table of contents.](#top)

<a name='invoicelist'></a>
### invoice/list

Url: `https://api.glesys.com/invoice/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all invoices of the customer that own this account.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/invoice/list/

[Back to table of contents.](#top)

<a name='invoicenext'></a>
### invoice/next

Url: `https://api.glesys.com/invoice/next`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Shows an estimation of what the next invoice will look like.
        This shows costs for servers, changes, what has been changed and summaries.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/invoice/next/

[Back to table of contents.](#top)

<a name='invoicepaymenthistory'></a>
### invoice/paymenthistory

Url: `https://api.glesys.com/invoice/paymenthistory`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List payments made by this customer.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/invoice/paymenthistory/

[Back to table of contents.](#top)

<a name='invoicepaybypaypal'></a>
### invoice/paybypaypal

Url: `https://api.glesys.com/invoice/paybypaypal`

Method: Only Https **POST**

Required arguments: ***invoicenumbers***

Optional arguments: None

Description: Pay one (or more) invoices with paypal

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "invoicenumbers=[data]" https://api.glesys.com/invoice/paybypaypal/

[Back to table of contents.](#top)

# changelog module

_Changelogs for services related to the API._

## Authentication

Not required. 

## Functions

<a name='changelogapi'></a>
### changelog/api

Url: `https://api.glesys.com/changelog/api`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Returns the changelog for api (https://api.glesys.com)

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/changelog/api/

[Back to table of contents.](#top)

<a name='changelogcontrolpanel'></a>
### changelog/controlpanel

Url: `https://api.glesys.com/changelog/controlpanel`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Returns the changelog for glesys controlpanel (https://customer.glesys.com)

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/changelog/controlpanel/

[Back to table of contents.](#top)

# country module

_Information about available country data._

## Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

## Functions

<a name='countrylist'></a>
### country/list

Url: `https://api.glesys.com/country/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: ***eumembers***

Description: Fetch a list of all known countries and territories. Optional boolean
argument 'eumembers' controls wheter only return EU countries and
territories.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/country/list/

[Back to table of contents.](#top)

<a name='countrydetails'></a>
### country/details

Url: `https://api.glesys.com/country/details`

Method: Both Https **POST** and **GET**

Required arguments: ***iso***

Optional arguments: None

Description: Fetch info about a specific country identified by the ISO 3166-1 alpha2 code.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "iso=[data]" https://api.glesys.com/country/details/

[Back to table of contents.](#top)

# customer module

_Manage the current customer._

## Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: no
    * customernumber: yes
* anonymous: no

## Functions

<a name='customerinfo'></a>
### customer/info

Url: `https://api.glesys.com/customer/info`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Show basic information about the customer. This includes customernumber, contactinfo and sla-information.
        The sla levels are called base, bronze, gold and platinum. All customers have at least base level.
        If base level is active for this customer, the pincode, phonenumber and cost.amount-fields will be null.
        

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/customer/info/

[Back to table of contents.](#top)

<a name='customercontactinfo'></a>
### customer/contactinfo

Url: `https://api.glesys.com/customer/contactinfo`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***companyname*** , ***contactperson*** , ***invoicereference*** , ***address*** , ***zipcode*** , ***city*** , ***country*** , ***nationalidnumber*** , ***phonenumber*** , ***email*** , ***invoiceaddress*** , ***invoicezipcode*** , ***invoicecity*** , ***invoicecountry*** , ***separateinvoiceaddress***

Description: List and change contact and invoicing information about this customer.
        You can also set if you want an separate invoice address or not.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/customer/contactinfo/

[Back to table of contents.](#top)

<a name='customerlistcollaborators'></a>
### customer/listcollaborators

Url: `https://api.glesys.com/customer/listcollaborators`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Lists the collaborators for the organization. Collaborators can be
        given access to projects within the organization. Organization owners has full access to the organization,
        including billing.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/customer/listcollaborators/

[Back to table of contents.](#top)

<a name='customerlistprojects'></a>
### customer/listprojects

Url: `https://api.glesys.com/customer/listprojects`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all Projects for this Organization. This endpoint is not accessible with an API key.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/customer/listprojects/

[Back to table of contents.](#top)

<a name='customereditcollaborator'></a>
### customer/editcollaborator

Url: `https://api.glesys.com/customer/editcollaborator`

Method: Only Https **POST**

Required arguments: ***collaboratorid***

Optional arguments: ***isowner*** , ***projectaccess***

Description: Edit a collaborator. Project should be specified in the format
        `cl21345:full,cl6789:read`.
    

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "collaboratorid=[data]" https://api.glesys.com/customer/editcollaborator/

[Back to table of contents.](#top)

<a name='customerremovecollaborator'></a>
### customer/removecollaborator

Url: `https://api.glesys.com/customer/removecollaborator`

Method: Only Https **POST**

Required arguments: ***collaboratorid***

Optional arguments: None

Description: Removes a collaborator from the organization.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "collaboratorid=[data]" https://api.glesys.com/customer/removecollaborator/

[Back to table of contents.](#top)

<a name='customercreateproject'></a>
### customer/createproject

Url: `https://api.glesys.com/customer/createproject`

Method: Only Https **POST**

Required arguments: ***name***

Optional arguments: None

Description: Create a new project. Requires authentication as a user.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "name=[data]" https://api.glesys.com/customer/createproject/

[Back to table of contents.](#top)

<a name='customerrenameproject'></a>
### customer/renameproject

Url: `https://api.glesys.com/customer/renameproject`

Method: Only Https **POST**

Required arguments: ***accountname*** , ***name***

Optional arguments: None

Description: Rename a project. accountname should be set to the projects accountname. Ex: CL12345. Requires authentication as a user.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "accountname=[data]" --data-urlencode "name=[data]" https://api.glesys.com/customer/renameproject/

[Back to table of contents.](#top)

# livechat module

_Livechat with GleSYS support team._

## Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: yes

## Functions

<a name='livechatnewsession'></a>
### livechat/newsession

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

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "name=[data]" https://api.glesys.com/livechat/newsession/

[Back to table of contents.](#top)

<a name='livechatgetmessages'></a>
### livechat/getmessages

Url: `https://api.glesys.com/livechat/getmessages`

Method: Both Https **POST** and **GET**

Required arguments: ***sessionid*** , ***sessionkey***

Optional arguments: ***onlynew***

Description: Gets all messages in the current chat session. If you set the optional parameter
                                           onlynew to true, you will only get new messages. All calls to getmessages marks
                                           all messages in the current session as old.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "sessionid=[data]" --data-urlencode "sessionkey=[data]" https://api.glesys.com/livechat/getmessages/

[Back to table of contents.](#top)

<a name='livechatclosesession'></a>
### livechat/closesession

Url: `https://api.glesys.com/livechat/closesession`

Method: Only Https **POST**

Required arguments: ***sessionid*** , ***sessionkey***

Optional arguments: None

Description: Closes the current session.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "sessionid=[data]" --data-urlencode "sessionkey=[data]" https://api.glesys.com/livechat/closesession/

[Back to table of contents.](#top)

<a name='livechatpostmessage'></a>
### livechat/postmessage

Url: `https://api.glesys.com/livechat/postmessage`

Method: Only Https **POST**

Required arguments: ***sessionid*** , ***sessionkey*** , ***message***

Optional arguments: None

Description: Posts a message to the current session.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "sessionid=[data]" --data-urlencode "sessionkey=[data]" --data-urlencode "message=[data]" https://api.glesys.com/livechat/postmessage/

[Back to table of contents.](#top)

<a name='livechatstatus'></a>
### livechat/status

Url: `https://api.glesys.com/livechat/status`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get information about if the livechat is opened or closed.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/livechat/status/

[Back to table of contents.](#top)

<a name='livechatsessioninfo'></a>
### livechat/sessioninfo

Url: `https://api.glesys.com/livechat/sessioninfo`

Method: Only Https **POST**

Required arguments: ***sessionid*** , ***sessionkey***

Optional arguments: None

Description: This function can be used to know if the current session is active or not.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "sessionid=[data]" --data-urlencode "sessionkey=[data]" https://api.glesys.com/livechat/sessioninfo/

[Back to table of contents.](#top)

# account module

_Functions to manage the current account._

## Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

## Functions

<a name='accountinfo'></a>
### account/info

Url: `https://api.glesys.com/account/info`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Provides information about the currently logged in account. PLEASE NOTE: maxnumemailaccount has been deprecated in favor of maxnumemailaccounts.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/account/info/

[Back to table of contents.](#top)

# paymentcard module

_Manage and use a users payment cards._

## Authentication

* apikey: no
* user login
    * username: yes
    * cloudaccount: no
    * customernumber: no
* anonymous: no

## Functions

<a name='paymentcardlist'></a>
### paymentcard/list

Url: `https://api.glesys.com/paymentcard/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: ***customernumber***

Description: List paymentcards.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/paymentcard/list/

[Back to table of contents.](#top)

<a name='paymentcarddelete'></a>
### paymentcard/delete

Url: `https://api.glesys.com/paymentcard/delete`

Method: Only Https **POST**

Required arguments: ***paymentcardid***

Optional arguments: None

Description: Remove a paymentcard from GleSYS systems.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "paymentcardid=[data]" https://api.glesys.com/paymentcard/delete/

[Back to table of contents.](#top)

<a name='paymentcardedit'></a>
### paymentcard/edit

Url: `https://api.glesys.com/paymentcard/edit`

Method: Only Https **POST**

Required arguments: ***paymentcardid***

Optional arguments: ***description*** , ***sort*** , ***autodebit***

Description: Edit the description, autodebit and sort of an payment card.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "paymentcardid=[data]" https://api.glesys.com/paymentcard/edit/

[Back to table of contents.](#top)

<a name='paymentcardadd'></a>
### paymentcard/add

Url: `https://api.glesys.com/paymentcard/add`

Method: Only Https **POST**

Required arguments: ***description*** , ***language***

Optional arguments: ***customernumber***

Description: Get an url that needs to be visited to add a new payment card.
    The language parameter determines the language of the website the url points to. Can be EN or SV.
    Cards are tied to a specific card for autodebit purposes. The card will only be used to autodebit that customers
    invoices, if autodebit is enabled.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "description=[data]" --data-urlencode "language=[data]" https://api.glesys.com/paymentcard/add/

[Back to table of contents.](#top)

<a name='paymentcardpayinvoices'></a>
### paymentcard/payinvoices

Url: `https://api.glesys.com/paymentcard/payinvoices`

Method: Only Https **POST**

Required arguments: ***invoicenumbers*** , ***paymentcardid***

Optional arguments: None

Description: Pay one (or more) invoices with an payment card

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "invoicenumbers=[data]" --data-urlencode "paymentcardid=[data]" https://api.glesys.com/paymentcard/payinvoices/

[Back to table of contents.](#top)

# contactperson module

_List contact persons. This module is deprecated._

## Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

## Functions

<a name='contactpersonlist'></a>
### contactperson/list

Url: `https://api.glesys.com/contactperson/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all the contact persons for this customer.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/contactperson/list/

[Back to table of contents.](#top)

# transaction module

_List and manage transactions that have been created by the API._

## Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

## Functions

<a name='transactionlist'></a>
### transaction/list

Url: `https://api.glesys.com/transaction/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List transactions for this account.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/transaction/list/

[Back to table of contents.](#top)

<a name='transactioncancel'></a>
### transaction/cancel

Url: `https://api.glesys.com/transaction/cancel`

Method: Only Https **POST**

Required arguments: ***transactionid***

Optional arguments: None

Description: Cancel a pending transaction.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "transactionid=[data]" https://api.glesys.com/transaction/cancel/

[Back to table of contents.](#top)

<a name='transactionstart'></a>
### transaction/start

Url: `https://api.glesys.com/transaction/start`

Method: Only Https **POST**

Required arguments: ***transactionid***

Optional arguments: None

Description: Start a pending transaction immediately.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "transactionid=[data]" https://api.glesys.com/transaction/start/

[Back to table of contents.](#top)

<a name='transactionacknowledge'></a>
### transaction/acknowledge

Url: `https://api.glesys.com/transaction/acknowledge`

Method: Only Https **POST**

Required arguments: ***transactionid***

Optional arguments: None

Description: Acknowledges the failed transaction, which will stop the alerts of it.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "transactionid=[data]" https://api.glesys.com/transaction/acknowledge/

[Back to table of contents.](#top)

# vpn module

_Set up and handle VPN-accounts._

## Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

## Functions

<a name='vpnlistusers'></a>
### vpn/listusers

Url: `https://api.glesys.com/vpn/listusers`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all vpn-users on this account

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/vpn/listusers/

[Back to table of contents.](#top)

<a name='vpncreateuser'></a>
### vpn/createuser

Url: `https://api.glesys.com/vpn/createuser`

Method: Only Https **POST**

Required arguments: ***username*** , ***password***

Optional arguments: None

Description: Create a new vpn-user. Usernames has to be prefixed with your accountname, ex: clxxxxx_vpnuser.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "username=[data]" --data-urlencode "password=[data]" https://api.glesys.com/vpn/createuser/

[Back to table of contents.](#top)

<a name='vpndeleteuser'></a>
### vpn/deleteuser

Url: `https://api.glesys.com/vpn/deleteuser`

Method: Only Https **POST**

Required arguments: ***username***

Optional arguments: None

Description: Delete a vpn-user from this account.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "username=[data]" https://api.glesys.com/vpn/deleteuser/

[Back to table of contents.](#top)

<a name='vpnedituser'></a>
### vpn/edituser

Url: `https://api.glesys.com/vpn/edituser`

Method: Only Https **POST**

Required arguments: ***username***

Optional arguments: ***password*** , ***enabled***

Description: Enable/disable and change password for an vpn-user.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "username=[data]" https://api.glesys.com/vpn/edituser/

[Back to table of contents.](#top)

# loadbalancer module

_Create and manage loadbalander instances._

## Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

## Functions

<a name='loadbalancerlist'></a>
### loadbalancer/list

Url: `https://api.glesys.com/loadbalancer/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all loadbalancers on your account

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/loadbalancer/list/

[Back to table of contents.](#top)

<a name='loadbalancerdetails'></a>
### loadbalancer/details

Url: `https://api.glesys.com/loadbalancer/details`

Method: Both Https **POST** and **GET**

Required arguments: ***loadbalancerid***

Optional arguments: None

Description: Detailed information about a loadbalancer instance

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" https://api.glesys.com/loadbalancer/details/

[Back to table of contents.](#top)

<a name='loadbalancercreate'></a>
### loadbalancer/create

Url: `https://api.glesys.com/loadbalancer/create`

Method: Only Https **POST**

Required arguments: ***name*** , ***datacenter***

Optional arguments: ***ip*** , ***ipv6***

Description: Creates a new loadbalancer with the
    provided `name` in the specified `datacenter`. At least one of `ip` and
    `ipv6` has to be present with a value other than `none` (default). Valid
    values are IPv4/IPv6 addresses or `any` (to randomly assign a new IP).

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "name=[data]" --data-urlencode "datacenter=[data]" https://api.glesys.com/loadbalancer/create/

[Back to table of contents.](#top)

<a name='loadbalanceredit'></a>
### loadbalancer/edit

Url: `https://api.glesys.com/loadbalancer/edit`

Method: Only Https **POST**

Required arguments: ***loadbalancerid***

Optional arguments: ***name***

Description: Edit a loadbalancer

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" https://api.glesys.com/loadbalancer/edit/

[Back to table of contents.](#top)

<a name='loadbalancerdestroy'></a>
### loadbalancer/destroy

Url: `https://api.glesys.com/loadbalancer/destroy`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***keepip***

Optional arguments: None

Description: Completly destroys a specified loadbalancer instance

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" --data-urlencode "keepip=[data]" https://api.glesys.com/loadbalancer/destroy/

[Back to table of contents.](#top)

<a name='loadbalanceraddfrontend'></a>
### loadbalancer/addfrontend

Url: `https://api.glesys.com/loadbalancer/addfrontend`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***name*** , ***port*** , ***backendname***

Optional arguments: ***sslcertificate*** , ***maxconnections*** , ***clienttimeout***

Description: Creates a frontend on specified loadbalancer.
    It will bind to a port on the loadbalancer instance and forward it to the specified backend.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" --data-urlencode "name=[data]" --data-urlencode "port=[data]" --data-urlencode "backendname=[data]" https://api.glesys.com/loadbalancer/addfrontend/

[Back to table of contents.](#top)

<a name='loadbalancereditfrontend'></a>
### loadbalancer/editfrontend

Url: `https://api.glesys.com/loadbalancer/editfrontend`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***frontendname***

Optional arguments: ***sslcertificate*** , ***port*** , ***maxconnections*** , ***clienttimeout***

Description: Edit a frontend on a loadbalancer.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" --data-urlencode "frontendname=[data]" https://api.glesys.com/loadbalancer/editfrontend/

[Back to table of contents.](#top)

<a name='loadbalancerremovefrontend'></a>
### loadbalancer/removefrontend

Url: `https://api.glesys.com/loadbalancer/removefrontend`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***frontendname***

Optional arguments: None

Description: Remove a specifed fronted.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" --data-urlencode "frontendname=[data]" https://api.glesys.com/loadbalancer/removefrontend/

[Back to table of contents.](#top)

<a name='loadbalanceraddbackend'></a>
### loadbalancer/addbackend

Url: `https://api.glesys.com/loadbalancer/addbackend`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***name***

Optional arguments: ***mode*** , ***stickysession*** , ***connecttimeout*** , ***responsetimeout***

Description: Creates a backend on specified loadbalancer.
    It will forward traffic from related frontend to specified targets.
    Mode will default to TCP but HTTP mode can be used to get more HTTP specific functions as StickySessions
    which will route traffic from a specific client only to a specific target.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" --data-urlencode "name=[data]" https://api.glesys.com/loadbalancer/addbackend/

[Back to table of contents.](#top)

<a name='loadbalancereditbackend'></a>
### loadbalancer/editbackend

Url: `https://api.glesys.com/loadbalancer/editbackend`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname***

Optional arguments: ***mode*** , ***stickysession*** , ***connecttimeout*** , ***responsetimeout***

Description: Edit a frontend on a loadbalancer.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" --data-urlencode "backendname=[data]" https://api.glesys.com/loadbalancer/editbackend/

[Back to table of contents.](#top)

<a name='loadbalancerremovebackend'></a>
### loadbalancer/removebackend

Url: `https://api.glesys.com/loadbalancer/removebackend`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname***

Optional arguments: None

Description: Remove a specified backend.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" --data-urlencode "backendname=[data]" https://api.glesys.com/loadbalancer/removebackend/

[Back to table of contents.](#top)

<a name='loadbalanceraddtarget'></a>
### loadbalancer/addtarget

Url: `https://api.glesys.com/loadbalancer/addtarget`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname*** , ***ipaddress*** , ***port*** , ***name*** , ***weight***

Optional arguments: None

Description: Creates as target which will represent one of the servers related
    backends will forward traffic to.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" --data-urlencode "backendname=[data]" --data-urlencode "ipaddress=[data]" --data-urlencode "port=[data]" --data-urlencode "name=[data]" --data-urlencode "weight=[data]" https://api.glesys.com/loadbalancer/addtarget/

[Back to table of contents.](#top)

<a name='loadbalanceredittarget'></a>
### loadbalancer/edittarget

Url: `https://api.glesys.com/loadbalancer/edittarget`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname*** , ***targetname***

Optional arguments: ***ipaddress*** , ***port*** , ***weight***

Description: Edit the options for the specified target.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" --data-urlencode "backendname=[data]" --data-urlencode "targetname=[data]" https://api.glesys.com/loadbalancer/edittarget/

[Back to table of contents.](#top)

<a name='loadbalancerenabletarget'></a>
### loadbalancer/enabletarget

Url: `https://api.glesys.com/loadbalancer/enabletarget`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname*** , ***targetname***

Optional arguments: None

Description: Enables specified target.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" --data-urlencode "backendname=[data]" --data-urlencode "targetname=[data]" https://api.glesys.com/loadbalancer/enabletarget/

[Back to table of contents.](#top)

<a name='loadbalancerdisabletarget'></a>
### loadbalancer/disabletarget

Url: `https://api.glesys.com/loadbalancer/disabletarget`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname*** , ***targetname***

Optional arguments: None

Description: Disables specified target. A disabled target will NOT recive any traffic

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" --data-urlencode "backendname=[data]" --data-urlencode "targetname=[data]" https://api.glesys.com/loadbalancer/disabletarget/

[Back to table of contents.](#top)

<a name='loadbalancerremovetarget'></a>
### loadbalancer/removetarget

Url: `https://api.glesys.com/loadbalancer/removetarget`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname*** , ***name***

Optional arguments: None

Description: Removes specified target

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" --data-urlencode "backendname=[data]" --data-urlencode "name=[data]" https://api.glesys.com/loadbalancer/removetarget/

[Back to table of contents.](#top)

<a name='loadbalanceraddcertificate'></a>
### loadbalancer/addcertificate

Url: `https://api.glesys.com/loadbalancer/addcertificate`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***certificatename*** , ***certificate***

Optional arguments: None

Description: Add ssl certficate to loadbalancer instance. certificate should be a
    base64 encoded .pem file that contains a certificate and a private key.
    Note: ssl will not automatically be used, you will need to added it to a frontend.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" --data-urlencode "certificatename=[data]" --data-urlencode "certificate=[data]" https://api.glesys.com/loadbalancer/addcertificate/

[Back to table of contents.](#top)

<a name='loadbalancerlistcertificate'></a>
### loadbalancer/listcertificate

Url: `https://api.glesys.com/loadbalancer/listcertificate`

Method: Both Https **POST** and **GET**

Required arguments: ***loadbalancerid***

Optional arguments: None

Description: List certificate attached to an loadbalancer instance.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" https://api.glesys.com/loadbalancer/listcertificate/

[Back to table of contents.](#top)

<a name='loadbalancerremovecertificate'></a>
### loadbalancer/removecertificate

Url: `https://api.glesys.com/loadbalancer/removecertificate`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***certificatename***

Optional arguments: None

Description: Removes ssl certificate from loadbalancer instance.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" --data-urlencode "certificatename=[data]" https://api.glesys.com/loadbalancer/removecertificate/

[Back to table of contents.](#top)

<a name='loadbalancererrors'></a>
### loadbalancer/errors

Url: `https://api.glesys.com/loadbalancer/errors`

Method: Both Https **POST** and **GET**

Required arguments: ***loadbalancerid***

Optional arguments: None

Description: Show loadbalancer errors

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" https://api.glesys.com/loadbalancer/errors/

[Back to table of contents.](#top)

<a name='loadbalanceraddtoblacklist'></a>
### loadbalancer/addtoblacklist

Url: `https://api.glesys.com/loadbalancer/addtoblacklist`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***prefix***

Optional arguments: None

Description: Blocks ip or prefix from access any url on the loadbalancer

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" --data-urlencode "prefix=[data]" https://api.glesys.com/loadbalancer/addtoblacklist/

[Back to table of contents.](#top)

<a name='loadbalancerremovefromblacklist'></a>
### loadbalancer/removefromblacklist

Url: `https://api.glesys.com/loadbalancer/removefromblacklist`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***prefix***

Optional arguments: None

Description: Removed an ip or prefix from loadbalancer blacklist

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "loadbalancerid=[data]" --data-urlencode "prefix=[data]" https://api.glesys.com/loadbalancer/removefromblacklist/

[Back to table of contents.](#top)

# user module

_Log in/out and manage the currently logged in user._

## Authentication

* apikey: no
* user login
    * username: yes
    * cloudaccount: no
    * customernumber: no
* anonymous: no

## Functions

<a name='userregister'></a>
### user/register

Url: `https://api.glesys.com/user/register`

Method: Both Https **POST** and **GET**

Required arguments: ***name*** , ***username*** , ***password***

Optional arguments: None

Description: Register a new user.

Example: 

    curl -X POST --data-urlencode "name=[data]" --data-urlencode "username=[data]" --data-urlencode "password=[data]" https://api.glesys.com/user/register/

[Back to table of contents.](#top)

<a name='userdetails'></a>
### user/details

Url: `https://api.glesys.com/user/details`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get information about the currently logged in user. Username, name, twofactor method and more.

Example: 

    curl -X POST  https://api.glesys.com/user/details/

[Back to table of contents.](#top)

<a name='useredit'></a>
### user/edit

Url: `https://api.glesys.com/user/edit`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***name***

Description: Update information about the current user.

Example: 

    curl -X POST  https://api.glesys.com/user/edit/

[Back to table of contents.](#top)

<a name='useraddphonenumber'></a>
### user/addphonenumber

Url: `https://api.glesys.com/user/addphonenumber`

Method: Only Https **POST**

Required arguments: ***phonenumber***

Optional arguments: ***description***

Description: Add a phonenumber to the user.

Example: 

    curl -X POST --data-urlencode "phonenumber=[data]" https://api.glesys.com/user/addphonenumber/

[Back to table of contents.](#top)

<a name='userremovephonenumber'></a>
### user/removephonenumber

Url: `https://api.glesys.com/user/removephonenumber`

Method: Only Https **POST**

Required arguments: ***id***

Optional arguments: None

Description: Remove a phonenumber from the user.

Example: 

    curl -X POST --data-urlencode "id=[data]" https://api.glesys.com/user/removephonenumber/

[Back to table of contents.](#top)

<a name='userlogin'></a>
### user/login

Url: `https://api.glesys.com/user/login`

Method: Only Https **POST**

Required arguments: ***username*** , ***password***

Optional arguments: ***otp*** , ***ip***

Description: This function is used to login with an username and password.
If twofactor authentication is enabled, an authentication token is required.
You will be provided with an temporary api-key that can be used together with any of the accounts that is listed in the account.
One of these accounts and the api-key can be used as authentication for subsequent api requests.
Script that needs to use the api should generally not use this. Using non-temporary api-keys created through the Control Panel
is far better for that usecase as they don't require you to share your password and OTP-devices and can be limited to accept
connections from just a few ip adresses and can limit which functions they can be used with.

Example: 

    curl -X POST --data-urlencode "username=[data]" --data-urlencode "password=[data]" https://api.glesys.com/user/login/

[Back to table of contents.](#top)

<a name='userlogout'></a>
### user/logout

Url: `https://api.glesys.com/user/logout`

Method: Only Https **POST**

Required arguments: None

Optional arguments: None

Description: Destroy the current user session.

Example: 

    curl -X POST  https://api.glesys.com/user/logout/

[Back to table of contents.](#top)

<a name='userenabletwofactor'></a>
### user/enabletwofactor

Url: `https://api.glesys.com/user/enabletwofactor`

Method: Only Https **POST**

Required arguments: ***method*** , ***secret*** , ***verification***

Optional arguments: None

Description: Enable twofactor authentication for the currently logged in user.

Example: 

    curl -X POST --data-urlencode "method=[data]" --data-urlencode "secret=[data]" --data-urlencode "verification=[data]" https://api.glesys.com/user/enabletwofactor/

[Back to table of contents.](#top)

<a name='userdisabletwofactor'></a>
### user/disabletwofactor

Url: `https://api.glesys.com/user/disabletwofactor`

Method: Only Https **POST**

Required arguments: ***password*** , ***otp***

Optional arguments: None

Description: Disable twofactor authentication for the currently logged in user.

Example: 

    curl -X POST --data-urlencode "password=[data]" --data-urlencode "otp=[data]" https://api.glesys.com/user/disabletwofactor/

[Back to table of contents.](#top)

<a name='userchangepassword'></a>
### user/changepassword

Url: `https://api.glesys.com/user/changepassword`

Method: Only Https **POST**

Required arguments: ***currentpassword*** , ***newpassword***

Optional arguments: ***otp***

Description: Change password for the currently logged in user. This require otp-authentication if it is enabled for the user.

Example: 

    curl -X POST --data-urlencode "currentpassword=[data]" --data-urlencode "newpassword=[data]" https://api.glesys.com/user/changepassword/

[Back to table of contents.](#top)

<a name='userlistorganizations'></a>
### user/listorganizations

Url: `https://api.glesys.com/user/listorganizations`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Lists information about the organizations your user belongs to.

Example: 

    curl -X POST  https://api.glesys.com/user/listorganizations/

[Back to table of contents.](#top)

<a name='usersearchdata'></a>
### user/searchdata

Url: `https://api.glesys.com/user/searchdata`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a dataset for service entites on the projects and organizations this user has access to. This dataset can be used for searches.

Example: 

    curl -X POST  https://api.glesys.com/user/searchdata/

[Back to table of contents.](#top)

# api module

_Information about the GleSYS API, such as service information._

## Authentication

Not required. 

## Functions

<a name='apimaintenance'></a>
### api/maintenance

Url: `https://api.glesys.com/api/maintenance`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of GleSYS services that are in maintenance mode.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/api/maintenance/

[Back to table of contents.](#top)

<a name='apiserviceinfo'></a>
### api/serviceinfo

Url: `https://api.glesys.com/api/serviceinfo`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Service information. This is also available on status.glesys.com.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/api/serviceinfo/

[Back to table of contents.](#top)

<a name='apilistfunctions'></a>
### api/listfunctions

Url: `https://api.glesys.com/api/listfunctions`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all functions in the api

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/api/listfunctions/

[Back to table of contents.](#top)

# sshkey module

_Module for managing SSH keys that can be used for GleSYS servers._

## Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

## Functions

<a name='sshkeyadd'></a>
### sshkey/add

Url: `https://api.glesys.com/sshkey/add`

Method: Only Https **POST**

Required arguments: ***sshkey*** , ***description***

Optional arguments: None

Description: Add public sshkey to your account which can be used when deploying new servers.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "sshkey=[data]" --data-urlencode "description=[data]" https://api.glesys.com/sshkey/add/

[Back to table of contents.](#top)

<a name='sshkeylist'></a>
### sshkey/list

Url: `https://api.glesys.com/sshkey/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List your saved sshkeys.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/sshkey/list/

[Back to table of contents.](#top)

<a name='sshkeyremove'></a>
### sshkey/remove

Url: `https://api.glesys.com/sshkey/remove`

Method: Only Https **POST**

Required arguments: ***sshkeyids***

Optional arguments: None

Description: Remove specified sshkey.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "sshkeyids=[data]" https://api.glesys.com/sshkey/remove/

[Back to table of contents.](#top)

# networkadapter module

_Set up and handle network adapters._

## Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

## Functions

<a name='networkadaptercreate'></a>
### networkadapter/create

Url: `https://api.glesys.com/networkadapter/create`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***bandwidth*** , ***adaptertype*** , ***networkid***

Description: Create a network adapter.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "serverid=[data]" https://api.glesys.com/networkadapter/create/

[Back to table of contents.](#top)

<a name='networkadapterdetails'></a>
### networkadapter/details

Url: `https://api.glesys.com/networkadapter/details`

Method: Both Https **POST** and **GET**

Required arguments: ***networkadapterid***

Optional arguments: None

Description: Details for a network adapter.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "networkadapterid=[data]" https://api.glesys.com/networkadapter/details/

[Back to table of contents.](#top)

<a name='networkadapteredit'></a>
### networkadapter/edit

Url: `https://api.glesys.com/networkadapter/edit`

Method: Only Https **POST**

Required arguments: ***networkadapterid***

Optional arguments: ***bandwidth*** , ***networkid***

Description: Edit a network adapter.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "networkadapterid=[data]" https://api.glesys.com/networkadapter/edit/

[Back to table of contents.](#top)

<a name='networkadapterdelete'></a>
### networkadapter/delete

Url: `https://api.glesys.com/networkadapter/delete`

Method: Only Https **POST**

Required arguments: ***networkadapterid***

Optional arguments: None

Description: Delete a network adapter.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "networkadapterid=[data]" https://api.glesys.com/networkadapter/delete/

[Back to table of contents.](#top)

# network module

_Set up and manage Networks._

## Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

## Functions

<a name='networklist'></a>
### network/list

Url: `https://api.glesys.com/network/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List your networks.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/network/list/

[Back to table of contents.](#top)

<a name='networkdetails'></a>
### network/details

Url: `https://api.glesys.com/network/details`

Method: Both Https **POST** and **GET**

Required arguments: ***networkid***

Optional arguments: None

Description: Details for a specific network

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "networkid=[data]" https://api.glesys.com/network/details/

[Back to table of contents.](#top)

<a name='networkcreate'></a>
### network/create

Url: `https://api.glesys.com/network/create`

Method: Only Https **POST**

Required arguments: ***datacenter*** , ***description***

Optional arguments: None

Description: Create a network

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "datacenter=[data]" --data-urlencode "description=[data]" https://api.glesys.com/network/create/

[Back to table of contents.](#top)

<a name='networkdelete'></a>
### network/delete

Url: `https://api.glesys.com/network/delete`

Method: Only Https **POST**

Required arguments: ***networkid***

Optional arguments: None

Description: Delete a network

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "networkid=[data]" https://api.glesys.com/network/delete/

[Back to table of contents.](#top)

<a name='networkedit'></a>
### network/edit

Url: `https://api.glesys.com/network/edit`

Method: Only Https **POST**

Required arguments: ***networkid***

Optional arguments: ***description***

Description: Edit a network

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "networkid=[data]" https://api.glesys.com/network/edit/

[Back to table of contents.](#top)

# filestorage module

_Manage file storages._

## Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

## Functions

<a name='filestoragecreatevolume'></a>
### filestorage/createvolume

Url: `https://api.glesys.com/filestorage/createvolume`

Method: Only Https **POST**

Required arguments: ***datacenter*** , ***planid***

Optional arguments: ***name*** , ***autopromotion***

Description: Create a new file storage.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "datacenter=[data]" --data-urlencode "planid=[data]" https://api.glesys.com/filestorage/createvolume/

[Back to table of contents.](#top)

<a name='filestoragelistvolumes'></a>
### filestorage/listvolumes

Url: `https://api.glesys.com/filestorage/listvolumes`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List file storages.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/filestorage/listvolumes/

[Back to table of contents.](#top)

<a name='filestoragevolumedetails'></a>
### filestorage/volumedetails

Url: `https://api.glesys.com/filestorage/volumedetails`

Method: Both Https **POST** and **GET**

Required arguments: ***volumeid***

Optional arguments: None

Description: Details for a file storage.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "volumeid=[data]" https://api.glesys.com/filestorage/volumedetails/

[Back to table of contents.](#top)

<a name='filestorageeditvolume'></a>
### filestorage/editvolume

Url: `https://api.glesys.com/filestorage/editvolume`

Method: Only Https **POST**

Required arguments: ***volumeid***

Optional arguments: ***accesslist*** , ***planid*** , ***autopromotion***

Description: Create a file storage

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "volumeid=[data]" https://api.glesys.com/filestorage/editvolume/

[Back to table of contents.](#top)

<a name='filestoragedeletevolume'></a>
### filestorage/deletevolume

Url: `https://api.glesys.com/filestorage/deletevolume`

Method: Only Https **POST**

Required arguments: ***volumeid***

Optional arguments: None

Description: Edit a file storage.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "volumeid=[data]" https://api.glesys.com/filestorage/deletevolume/

[Back to table of contents.](#top)

<a name='filestorageresourceusage'></a>
### filestorage/resourceusage

Url: `https://api.glesys.com/filestorage/resourceusage`

Method: Both Https **POST** and **GET**

Required arguments: ***volumeid***

Optional arguments: None

Description: Resource usage for a file storage.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] --data-urlencode "volumeid=[data]" https://api.glesys.com/filestorage/resourceusage/

[Back to table of contents.](#top)

<a name='filestoragelistplans'></a>
### filestorage/listplans

Url: `https://api.glesys.com/filestorage/listplans`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: ***volumeid***

Description: List all available plans.

Example: 

    curl -X POST --basic -u [API-USER]:[API-KEY] https://api.glesys.com/filestorage/listplans/

[Back to table of contents.](#top)

