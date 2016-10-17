#server module

[Back to module list](API-modules)

_Manage servers in the GleSYS server platforms._

##Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

##Functions

<a name='top'></a>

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


<a name='serverlist'></a>
###server/list

Url: `https://api.glesys.com/server/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of all servers on this account.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/list/

[Back to table of contents.](#top)

<a name='serverdetails'></a>
###server/details

Url: `https://api.glesys.com/server/details`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: ***includestate***

Description: Get detailed information about a server such as hostname, hardware configuration (cpu, memory and disk), ip adresses, cost, transfer, os and more.
        'state' in the output will be set to null if the input parameter 'includestate' is set to false. If it is set to true it will return 'running', 'stopped' or 'locked'. The default value for 'includestate' is false, for performance reasons.

Example: 

    curl -X PATCH --data-urlencode "serverid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/details/

[Back to table of contents.](#top)

<a name='serverstatus'></a>
###server/status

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

    curl -X PATCH --data-urlencode "serverid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/status/

[Back to table of contents.](#top)

<a name='servernetworkadapters'></a>
###server/networkadapters

Url: `https://api.glesys.com/server/networkadapters`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: None

Description: List networkadapters for the server.

Example: 

    curl -X PATCH --data-urlencode "serverid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/networkadapters/

[Back to table of contents.](#top)

<a name='serverbackup'></a>
###server/backup

Url: `https://api.glesys.com/server/backup`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***enabled***

Optional arguments: None

Description: Enable or disable backup for a server. Currently only supported for VMWare servers.

Example: 

    curl -X PATCH --data-urlencode "serverid=[data]" --data-urlencode "enabled=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/backup/

[Back to table of contents.](#top)

<a name='serverreboot'></a>
###server/reboot

Url: `https://api.glesys.com/server/reboot`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***transactionstarttime***

Description: Reboots a server. Does the same thing as server/stop with type set to reboot.

Example: 

    curl -X PATCH --data-urlencode "serverid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/reboot/

[Back to table of contents.](#top)

<a name='serverstop'></a>
###server/stop

Url: `https://api.glesys.com/server/stop`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***type*** , ***transactionstarttime***

Description: Shutdown, power off or reboot a server. Not all shutdown types are supported on all platforms. Only Xen supports a hard power off.

Example: 

    curl -X PATCH --data-urlencode "serverid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/stop/

[Back to table of contents.](#top)

<a name='serverstart'></a>
###server/start

Url: `https://api.glesys.com/server/start`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***bios***

Description: Power up (boot) a server.

Example: 

    curl -X PATCH --data-urlencode "serverid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/start/

[Back to table of contents.](#top)

<a name='servercreate'></a>
###server/create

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

    curl -X PATCH --data-urlencode "datacenter=[data]" --data-urlencode "platform=[data]" --data-urlencode "hostname=[data]" --data-urlencode "templatename=[data]" --data-urlencode "disksize=[data]" --data-urlencode "memorysize=[data]" --data-urlencode "cpucores=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/create/

[Back to table of contents.](#top)

<a name='serverdestroy'></a>
###server/destroy

Url: `https://api.glesys.com/server/destroy`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***keepip***

Optional arguments: None

Description: Destroy a server and remove all files
        on it. This change is final and cannot be undone. You will NOT
        be asked for confirmation.

Example: 

    curl -X PATCH --data-urlencode "serverid=[data]" --data-urlencode "keepip=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/destroy/

[Back to table of contents.](#top)

<a name='serveredit'></a>
###server/edit

Url: `https://api.glesys.com/server/edit`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***disksize*** , ***memorysize*** , ***cpucores*** , ***transfer*** , ***hostname*** , ***description*** , ***bandwidth***

Description: Edit the configuration of a server.
        You can change such parameters as amount of cpu cores, memory, hdd and transfer.
        Most arguments are optional so you can change all, none or just a few of the parameters at a time.
        If transfer is supplied as an argument, it will automatically be converted to bandwidth to keep backwards compatibility.

Example: 

    curl -X PATCH --data-urlencode "serverid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/edit/

[Back to table of contents.](#top)

<a name='serverclone'></a>
###server/clone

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

    curl -X PATCH --data-urlencode "serverid=[data]" --data-urlencode "hostname=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/clone/

[Back to table of contents.](#top)

<a name='serverlimits'></a>
###server/limits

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

    curl -X PATCH --data-urlencode "serverid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/limits/

[Back to table of contents.](#top)

<a name='serverresetlimit'></a>
###server/resetlimit

Url: `https://api.glesys.com/server/resetlimit`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***type***

Optional arguments: None

Description: Only for OpenVZ. Resets the failcount
        for a beancounters limit to zero. See the documentation for server/limits
        for more information.

Example: 

    curl -X PATCH --data-urlencode "serverid=[data]" --data-urlencode "type=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/resetlimit/

[Back to table of contents.](#top)

<a name='serverconsole'></a>
###server/console

Url: `https://api.glesys.com/server/console`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: None

Description: Get all the connection information you
        need to be able to connect to an server with VNC. This gives you console
        access and could be useful if you have locked yourself out using a
        firewall, or in a number of other situations.

Example: 

    curl -X PATCH --data-urlencode "serverid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/console/

[Back to table of contents.](#top)

<a name='serverresetpassword'></a>
###server/resetpassword

Url: `https://api.glesys.com/server/resetpassword`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***rootpassword***

Optional arguments: None

Description: Reset the root-password of a OpenVZ-server to a password of your choice.

Example: 

    curl -X PATCH --data-urlencode "serverid=[data]" --data-urlencode "rootpassword=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/resetpassword/

[Back to table of contents.](#top)

<a name='servertemplates'></a>
###server/templates

Url: `https://api.glesys.com/server/templates`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of all operating system
        templates that are available when creating a server using the
        server/create-function.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/templates/

[Back to table of contents.](#top)

<a name='serverallowedarguments'></a>
###server/allowedarguments

Url: `https://api.glesys.com/server/allowedarguments`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: ***serverid***

Description: Lists the allowed arguments for some
        of the functions in this module such as disksize, cpucores etc.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/allowedarguments/

[Back to table of contents.](#top)

<a name='serverresourceusage'></a>
###server/resourceusage

Url: `https://api.glesys.com/server/resourceusage`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid*** , ***resource*** , ***resolution***

Optional arguments: None

Description: Return resource usage over time for server. 

Example: 

    curl -X PATCH --data-urlencode "serverid=[data]" --data-urlencode "resource=[data]" --data-urlencode "resolution=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/resourceusage/

[Back to table of contents.](#top)

<a name='servercosts'></a>
###server/costs

Url: `https://api.glesys.com/server/costs`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: None

Description: List all costs for this server such as cpu-, memory-, license- and managed hosting-costs and more.

Example: 

    curl -X PATCH --data-urlencode "serverid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/costs/

[Back to table of contents.](#top)

<a name='serverlistiso'></a>
###server/listiso

Url: `https://api.glesys.com/server/listiso`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: None

Description: List all isos available for mounting in a virtual machine

Example: 

    curl -X PATCH --data-urlencode "serverid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/listiso/

[Back to table of contents.](#top)

<a name='servermountiso'></a>
###server/mountiso

Url: `https://api.glesys.com/server/mountiso`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: ***isofile***

Description: Mount one of the isos listed in server/listiso on a virtual machine. This currently only supports vmware-servers.

Example: 

    curl -X PATCH --data-urlencode "serverid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/mountiso/

[Back to table of contents.](#top)

<a name='serveraddiso'></a>
###server/addiso

Url: `https://api.glesys.com/server/addiso`

Method: Only Https **POST**

Required arguments: ***archiveusername*** , ***archivepassword*** , ***archivepath***

Optional arguments: None

Description: Add a iso for future usage with server/mountiso. Upload the iso to an GleSYS archive volume and provide the path to the iso together with the username and password to the archive volume.

Example: 

    curl -X PATCH --data-urlencode "archiveusername=[data]" --data-urlencode "archivepassword=[data]" --data-urlencode "archivepath=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/server/addiso/

[Back to table of contents.](#top)

