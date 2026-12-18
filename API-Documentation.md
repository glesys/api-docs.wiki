# API Documentation

## Server module

_Manage servers in the Glesys server platforms._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### server/list

Url: `https://api.glesys.com/server/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of all servers on this account.

### server/details

Url: `https://api.glesys.com/server/details`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: ***includestate***

Description: Get detailed information about a server such as hostname, hardware configuration (cpu, memory and disk), ip adresses, cost, transfer, os and more.
    Set 'includestate' to true to include 'isrunning', 'islocked' and 'status' to the response. The 'status'-field can be either 'running', 'updating' or 'ready'. These fields replaces the deprecated 'state'-field. These fields are not included by default for performance reasons.

### server/networkadapters

Url: `https://api.glesys.com/server/networkadapters`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: None

Description: List networkadapters for the server.

### server/backup

Url: `https://api.glesys.com/server/backup`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***enabled***

Optional arguments: None

Description: Enable or disable backup for a server. Currently only supported for VMWare servers.

### server/estimatedbackupcost

Url: `https://api.glesys.com/server/estimatedbackupcost`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***enabled***

Description: Estimate backup cost for existing servers. Currently only supported
        for VMWare servers. The `current` object in the response contains the current backup cost for the server. The
        `estimated` object in the response contains the estimated backup cost for the server including overrides. The
        `diff` object in the response contains the difference between the `estimated` and `current` object.

### server/status

Url: `https://api.glesys.com/server/status`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: ***statustype***

Description: Get status information about a server.
        This information may contain on/off-status, CPU/memory/disk-usage and uptime. Not all information is supported
        by all platforms. To get specific details use the statustype parameter (comma separated for multiple).
        CPU/memory/disk-usage is cached for one minute.
        The 'isrunning'-, 'islocked'- and 'status'-fields replaces the deprecated 'state'-field. The 'status'-field can be either 'running', 'updating' or 'ready'.

### server/reboot

Url: `https://api.glesys.com/server/reboot`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: None

Description: Reboots a server. Does the same thing as server/stop with type set to reboot.

### server/reset

Url: `https://api.glesys.com/server/reset`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: None

Description: Resets a server. Comparable to reboot but forcefully shuts the server down and starts it up again, without breaking power to the server. Currently only supported for KVM servers.

### server/stop

Url: `https://api.glesys.com/server/stop`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***type***

Description: Shutdown, power off or reboot a server. Not all shutdown types are supported on all platforms.

### server/start

Url: `https://api.glesys.com/server/start`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***bios***

Description: Power up (boot) a server.

### server/create

Url: `https://api.glesys.com/server/create`

Method: Only Https **POST**

Required arguments: ***datacenter*** , ***platform*** , ***hostname*** , ***templatename***

Optional arguments: ***disksize*** , ***memorysize*** , ***cpucores*** , ***plansizekey*** , ***description*** , ***ip*** , ***ipv6*** , ***transfer*** , ***bandwidth*** , ***campaigncode*** , ***sshkeyids*** , ***sshkey*** , ***rootpassword*** , ***users*** , ***backupschedules*** , ***cloudconfig*** , ***cloudconfigparams***

Description: Create a new virtual server.
        While both id, tag or name for templates can be used as the `templatename` argument, it is recommended that you use id.
        Available templates can be found via the `server/templates` endpoint.
        If you use the word 'any' as an argument, instead of an ip address, one will be choosen for you, automatically.
        If you dont supply the ip argument, one will be choosen for you, both for ipv4 and for ipv6.
        If transfer is supplied as an argument, it will automatically be converted to bandwidth to keep backwards compatibility.
        To enable backup for KVM supply a schedule. Supported frequencies are 'daily' and 'weekly'.
        Example: `{ "backupschedules": [{ "frequency": "daily", "numberofimagestokeep": 7 }] }`
        Supports passing of a cloud config template written in the mustache templating language via the 'cloudconfig' argument. The 'cloudconfigparams' and 'users' will be
        available when rendering the template. To try out rendering you template, the server/previewcloudconfig endpoint can be used.
        The `users` argument is required unless a custom cloud config is passed.
        For any user supplied in the `users` argument a password and/or a public SSH key is required.
        Example: `{ "users": [{ "username": "cloud", "password": "correct-horse-battery-staple", "sshkeys": ["ssh-rsa AAAAB3Nz..."] }] }`
        

### server/createfrombackup

Url: `https://api.glesys.com/server/createfrombackup`

Method: Only Https **POST**

Required arguments: ***backupid***

Optional arguments: ***datacenter***

Description: Create a server from backup. Currently only supported for KVM servers.

### server/createmanualbackup

Url: `https://api.glesys.com/server/createmanualbackup`

Method: Only Https **POST**

Required arguments: None

Optional arguments: None

Description: TODO

### server/deletemanualbackup

Url: `https://api.glesys.com/server/deletemanualbackup`

Method: Only Https **POST**

Required arguments: None

Optional arguments: None

Description: TODO

### server/destroy

Url: `https://api.glesys.com/server/destroy`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***keepip***

Optional arguments: None

Description: Destroy a server and remove all files on
        it. This change is final and cannot be undone. You will NOT be asked for
        confirmation. Pass `keepip=yes` to keep the server's IP addresses on
        your account – or `keepip=no` to release them back to the public pool.

### server/edit

Url: `https://api.glesys.com/server/edit`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***disksize*** , ***memorysize*** , ***cpucores*** , ***hostname*** , ***description*** , ***backupschedules***

Description: Edit the configuration of a server.
        You can change such parameters as amount of cpu cores, memory and hdd.
        Most arguments are optional so you can change all, none or just a few of the parameters at a time.
        To edit backup for KVM supply a new or empty schedule. Supported frequencies are 'daily' and 'weekly'.
        Update: `{ "backupschedules": [{ "frequency": "daily", "numberofimagestokeep": 7 }] }`
        Delete: `{ "backupschedules": [] }`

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
        Cloning is only supported on the VMware platform.
        If transfer is supplied as an argument, it will automatically be converted to bandwidth to keep backwards compatibility.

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

### server/resetlimit

Url: `https://api.glesys.com/server/resetlimit`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***type***

Optional arguments: None

Description: Only for OpenVZ. Resets the failcount
        for a beancounters limit to zero. See the documentation for server/limits
        for more information.

### server/listbackups

Url: `https://api.glesys.com/server/listbackups`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: ***serverid*** , ***projectkey***

Description: List available backups. Supply 'serverid' to list the backups for a single server, or 'projectkey' to list every backup in a project, including backups belonging to deleted servers. At least one of 'serverid' or 'projectkey' is required.

### server/console

Url: `https://api.glesys.com/server/console`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: None

Description: Get all the connection information you
        need to be able to connect to an server with VNC. This gives you console
        access and could be useful if you have locked yourself out using a
        firewall, or in a number of other situations.

### server/resetpassword

Url: `https://api.glesys.com/server/resetpassword`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***rootpassword***

Optional arguments: None

Description: Reset the root-password of a OpenVZ-server to a password of your choice.
        The password needs to be at least 8 characters.

### server/templates

Url: `https://api.glesys.com/server/templates`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: ***projectkey***

Description: Get a list of all operating system
        templates that are available when creating a server using the
        server/create-function.

### server/allowedarguments

Url: `https://api.glesys.com/server/allowedarguments`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: ***serverid***

Description: Lists the allowed arguments for some
        of the functions in this module such as disksize, cpucores etc.

### server/resourceusage

Url: `https://api.glesys.com/server/resourceusage`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid*** , ***resource*** , ***resolution***

Optional arguments: None

Description: Return resource usage over time for server. 

### server/costs

Url: `https://api.glesys.com/server/costs`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: None

Description: List all costs for this server such as cpu-, memory-, license- and managed hosting-costs and more.

### server/listiso

Url: `https://api.glesys.com/server/listiso`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: None

Description: List all isos available for mounting in a virtual machine

### server/mountiso

Url: `https://api.glesys.com/server/mountiso`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: ***isofile***

Description: Mount one of the isos listed in server/listiso on a virtual machine. This currently only supports vmware-servers.

### server/estimatedcost

Url: `https://api.glesys.com/server/estimatedcost`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***serverid*** , ***cpucores*** , ***disksize*** , ***memorysize*** , ***bandwidth*** , ***campaigncode***

Description: Estimate cost for a server, new or existing.

### server/previewcloudconfig

Url: `https://api.glesys.com/server/previewcloudconfig`

Method: Only Https **POST**

Required arguments: ***cloudconfig***

Optional arguments: ***cloudconfigparams*** , ***users***

Description: Preview a cloud config mustache template. A list of parameters to be used when rendering the template can be provided, along with a list of users in the same format as the server/create endpoint.

### server/listplans

Url: `https://api.glesys.com/server/listplans`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List available server plans with sizes and templates.

## Ip module

_Functions for managing IP adresses, and their PTR records._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### ip/listfree

Url: `https://api.glesys.com/ip/listfree`

Method: Both Https **POST** and **GET**

Required arguments: ***ipversion*** , ***datacenter*** , ***platform***

Optional arguments: None

Description: Get a list of all ip adresses that are
        available and not used on any project or server.

### ip/listown

Url: `https://api.glesys.com/ip/listown`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: ***used*** , ***ipversion*** , ***datacenter*** , ***platform***

Description: List all ip addresses that are reserved
        on this project. This is both ip-addresses that are being used by
        servers and those that are free, on this project. You are able to filter
        the results using the optional arguments.

### ip/details

Url: `https://api.glesys.com/ip/details`

Method: Both Https **POST** and **GET**

Required arguments: ***ipaddress***

Optional arguments: None

Description: Get detailed information about an
        ip-address such as gateway and netmask. This information is not
        available, or needed, on all platforms.

### ip/take

Url: `https://api.glesys.com/ip/take`

Method: Only Https **POST**

Required arguments: ***ipaddress***

Optional arguments: None

Description: Take an free ip and add it to this project.
        You can list free ips with the function ip/listfree. Once you have
        reserved an free ip on this project you can add it to a server with
        the ip/add function.

### ip/release

Url: `https://api.glesys.com/ip/release`

Method: Only Https **POST**

Required arguments: ***ipaddress***

Optional arguments: None

Description: Return an unused ip-address to the pool
        of free ips. This ip cannot be allocated to an server.
        If it is, you have to remove it first with the ip/remove
        function before you can release it with ip/release.

### ip/add

Url: `https://api.glesys.com/ip/add`

Method: Only Https **POST**

Required arguments: ***ipaddress***

Optional arguments: ***serverid***

Description: Add an ip-adress to an server.
        The ip has to be free, but reserved on this project. You are able to list
        ip-adresses with ip/listown and reserve on this project by using ip/take.
        To find free ips you can use ip/listfree. When adding an ip to
        a VMware server you have to configure the server yourself, unless the
        ip was added during the creation of the server (server/create). You
        can get detailed information such as gateway and netmask using the
        ip/details-function.

### ip/remove

Url: `https://api.glesys.com/ip/remove`

Method: Only Https **POST**

Required arguments: ***ipaddress***

Optional arguments: ***release***

Description: Remove an ip from a server. This does not
        release it back to Glesys pool of free ips. It just removes it from
        the server and keeps it on the project so that you can use it for
        other servers or the same server at a later time. If you want to
        remove the ip from this project entirely, use the function ip/release.

### ip/setptr

Url: `https://api.glesys.com/ip/setptr`

Method: Only Https **POST**

Required arguments: ***ipaddress*** , ***data***

Optional arguments: None

Description: Sets PTR data for an IP. Use ip/listown or ip/details to get current PTR data

### ip/resetptr

Url: `https://api.glesys.com/ip/resetptr`

Method: Only Https **POST**

Required arguments: ***ipaddress***

Optional arguments: None

Description: Resets PTR to default value

### ip/estimatedcost

Url: `https://api.glesys.com/ip/estimatedcost`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Estimate IP address costs for a project.

## Database module

_Manage your databases._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### database/create

Url: `https://api.glesys.com/database/create`

Method: Only Https **POST**

Required arguments: ***plankey*** , ***engine*** , ***engineversion*** , ***datacenterkey*** , ***name***

Optional arguments: ***allowlist***

Description: Create a new database instance.
        Use /database/listengines to get the valid values for `engine` and `engineversion`.

### database/delete

Url: `https://api.glesys.com/database/delete`

Method: Only Https **POST**

Required arguments: ***id***

Optional arguments: None

Description: Delete a database instance.

### database/restore

Url: `https://api.glesys.com/database/restore`

Method: Only Https **POST**

Required arguments: ***sourceid*** , ***name***

Optional arguments: ***targettime*** , ***plankey*** , ***datacenterkey***

Description: Restore a database instance to a point in time.
        Creates a new database instance from the backups of the source instance.
        Omit `targettime` to restore to the latest possible time.

### database/updateallowlist

Url: `https://api.glesys.com/database/updateallowlist`

Method: Only Https **POST**

Required arguments: ***id*** , ***allowlist***

Optional arguments: None

Description: Update the allow list for a database instance.
        Accepts an element in the `allowlist` array to be either a single IP address or a CIDR range.

### database/list

Url: `https://api.glesys.com/database/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of databases for a project.

### database/details

Url: `https://api.glesys.com/database/details`

Method: Both Https **POST** and **GET**

Required arguments: ***id***

Optional arguments: None

Description: Get details for a database instance.

### database/connectiondetails

Url: `https://api.glesys.com/database/connectiondetails`

Method: Both Https **POST** and **GET**

Required arguments: ***id***

Optional arguments: ***databasename*** , ***username***

Description: Get the connection string for a database instance.
        Pass both `username` and `databasename` together to get the connection string for a specific user and logical database,
        omit both for the default dbadmin user and defaultdb database.

### database/listplans

Url: `https://api.glesys.com/database/listplans`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of available databases plans.

### database/listengines

Url: `https://api.glesys.com/database/listengines`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of database engines
        and the versions that can be used to create a database.

### database/estimatedcost

Url: `https://api.glesys.com/database/estimatedcost`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***databaseid*** , ***plankey***

Description: Estimate cost for a database instance, new or existing.

### database/createdatabase

Url: `https://api.glesys.com/database/createdatabase`

Method: Only Https **POST**

Required arguments: ***instanceid*** , ***name***

Optional arguments: None

Description: Create a new logical database on a database instance.

### database/deletedatabase

Url: `https://api.glesys.com/database/deletedatabase`

Method: Only Https **POST**

Required arguments: ***databaseid***

Optional arguments: None

Description: Delete a logical database from a database instance.

### database/createuser

Url: `https://api.glesys.com/database/createuser`

Method: Only Https **POST**

Required arguments: ***instanceid*** , ***username***

Optional arguments: None

Description: Create a new user on a database instance.

### database/deleteuser

Url: `https://api.glesys.com/database/deleteuser`

Method: Only Https **POST**

Required arguments: ***userid***

Optional arguments: None

Description: Delete a user from a database instance.

### database/resetuserpassword

Url: `https://api.glesys.com/database/resetuserpassword`

Method: Only Https **POST**

Required arguments: ***userid***

Optional arguments: None

Description: Reset the password for a user on a database instance.

### database/setuserpermissions

Url: `https://api.glesys.com/database/setuserpermissions`

Method: Only Https **POST**

Required arguments: ***userid*** , ***permissions***

Optional arguments: None

Description: Set the full permission set for a user on a database instance. The passed permissions replace the existing set; anything not listed is revoked.

## Domain module

_Functions to manage domains and records, such as registrations, renewals or changes to the DNS zone._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### domain/list

Url: `https://api.glesys.com/domain/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of all domains on this account. The glesysnameserver-item in the returned
        data shows if this domain actually uses glesys nameservers or not. It looks in the domains NS-records for .namesystem.se

### domain/add

Url: `https://api.glesys.com/domain/add`

Method: Only Https **POST**

Required arguments: ***domainname***

Optional arguments: ***primarynameserver*** , ***responsibleperson*** , ***ttl*** , ***refresh*** , ***retry*** , ***expire*** , ***minimum*** , ***createrecords*** , ***stripwww***

Description: Add a domain to our DNS system. Some default records will be created on the domain. If the optional argument create_records is set to 0, only NS and SOA records will be created by default. A leading www. is removed from the domain name, so www.example.com adds example.com. Set the optional argument stripwww to no to add the name as sent, with www.example.com as its own zone.

### domain/register

Url: `https://api.glesys.com/domain/register`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***email*** , ***firstname*** , ***lastname*** , ***organization*** , ***nationalid*** , ***address*** , ***city*** , ***zipcode*** , ***country*** , ***phonenumber***

Optional arguments: ***fax*** , ***numyears***

Description: Register a domain. The domain has to be added to the account first by calling domain/add.
    Always send puny-coded domains to the api if you have international characters in it. The optional argument numyears decides
    how many years the domain in registered for. It defaults to the lowest number of years allowed for the tld.
    The nationalid-field replaces the previous organizationnumber-field, which is deprecated.

### domain/transfer

Url: `https://api.glesys.com/domain/transfer`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***authcode*** , ***email*** , ***firstname*** , ***lastname*** , ***nationalid*** , ***address*** , ***city*** , ***zipcode*** , ***country*** , ***phonenumber***

Optional arguments: ***organization*** , ***fax*** , ***numyears***

Description: Transfer a domain to glesys. The domain has to be added to the account first by calling domain/add.
    Always send puny-coded domains to the api if you have international characters in it. The optional argument numyears decides how many
    years the domain in registered for. It defaults to the lowest number of years allowed for the tld.
    The nationalid-field replaces the previous organizationnumber-field, which is deprecated.

### domain/renew

Url: `https://api.glesys.com/domain/renew`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***numyears***

Optional arguments: None

Description: Renew a domain. The domain has to be added to the account first by calling domain/add.

### domain/setautorenew

Url: `https://api.glesys.com/domain/setautorenew`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***autorenew***

Optional arguments: None

Description: Activate/deactivate autorenewal for a domain.

### domain/details

Url: `https://api.glesys.com/domain/details`

Method: Both Https **POST** and **GET**

Required arguments: ***domainname***

Optional arguments: None

Description: Gets detailed information about this domain. This is basically the information available in the domains SOA-record.

### domain/export

Url: `https://api.glesys.com/domain/export`

Method: Both Https **POST** and **GET**

Required arguments: ***domainname***

Optional arguments: None

Description: Fetch the zone file for a domain.

### domain/available

Url: `https://api.glesys.com/domain/available`

Method: Both Https **POST** and **GET**

Required arguments: ***search***

Optional arguments: None

Description: Checks if the domain is available for registration.
        You can either set search to the domain you are interested in or leave out the tld and search for all tlds that we offer for registration.
        Example: example.com or example.

### domain/pricelist

Url: `https://api.glesys.com/domain/pricelist`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all prices for all operations (registrations, transfers etc) for all TLDs supported by Glesys.

### domain/edit

Url: `https://api.glesys.com/domain/edit`

Method: Only Https **POST**

Required arguments: ***domainname***

Optional arguments: ***primarynameserver*** , ***responsibleperson*** , ***ttl*** , ***refresh*** , ***retry*** , ***expire*** , ***minimum***

Description: Edit SOA for a domain in our DNS system. Omitted fields keep their current values.

### domain/delete

Url: `https://api.glesys.com/domain/delete`

Method: Only Https **POST**

Required arguments: ***domainname***

Optional arguments: ***forcedeleteemail***

Description: Deletes a domain from the dns system. By default, you will get an error message if
        you try to delete a domain with active email accounts or active email aliases. To override this,
        and force the removal of all the emailaccounts on the domain, set the forcedeleteemail parameter to true.

### domain/updaterecord

Url: `https://api.glesys.com/domain/updaterecord`

Method: Only Https **POST**

Required arguments: ***recordid***

Optional arguments: ***ttl*** , ***host*** , ***type*** , ***data***

Description: Update a records dns information

### domain/listrecords

Url: `https://api.glesys.com/domain/listrecords`

Method: Both Https **POST** and **GET**

Required arguments: ***domainname***

Optional arguments: None

Description: List records for a given domain. This information includes the recordid.

### domain/addrecord

Url: `https://api.glesys.com/domain/addrecord`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***host*** , ***type*** , ***data***

Optional arguments: ***ttl***

Description: Adds a dns record to a domain. See https://docs.glesys.com/link/dns-records-description for the data format of each record type.

### domain/deleterecord

Url: `https://api.glesys.com/domain/deleterecord`

Method: Only Https **POST**

Required arguments: ***recordid***

Optional arguments: None

Description: Removes a dns record from a domain. Get the recordid from domain/listrecords

### domain/allowedarguments

Url: `https://api.glesys.com/domain/allowedarguments`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Lists the allowed arguments for some
        of the functions in this module such as register. Some tlds require that the registering part has connections to the country.

### domain/changenameservers

Url: `https://api.glesys.com/domain/changenameservers`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***ns1*** , ***ns2***

Optional arguments: ***ns3*** , ***ns4***

Description: Change nameservers for a domain. Check the registrarinfo field in domain/details to know if this can be done for a domain. Glue records currently only supported at .nu and .se.

### domain/generateauthcode

Url: `https://api.glesys.com/domain/generateauthcode`

Method: Only Https **POST**

Required arguments: ***domainname***

Optional arguments: None

Description: Generate auth-code for a domain.

### domain/enablednssec

Url: `https://api.glesys.com/domain/enablednssec`

Method: Only Https **POST**

Required arguments: ***domainname***

Optional arguments: None

Description: Enable DNSSEC on a domain. Signing keys are generated and the DNSSEC records of the domain are returned. If the domain is registered through Glesys the keys are published to the registry automatically. Otherwise, publish the returned records at your registrar.

### domain/disablednssec

Url: `https://api.glesys.com/domain/disablednssec`

Method: Only Https **POST**

Required arguments: ***domainname***

Optional arguments: None

Description: Disable DNSSEC on a domain. If the domain is registered through Glesys, the keys are removed from the registry automatically. Otherwise, remove the records at your registrar.

### domain/adddnssecrecord

Url: `https://api.glesys.com/domain/adddnssecrecord`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***dnskey*** , ***flags*** , ***algorithm***

Optional arguments: None

Description: Add a custom DNSSEC record to a domain. The domain must have an active registration through Glesys. The DNSKEY must be valid base64-encoded data. Flags must be 256 (ZSK) or 257 (KSK). Maximum 10 custom records per domain.

### domain/deletednssecrecord

Url: `https://api.glesys.com/domain/deletednssecrecord`

Method: Only Https **POST**

Required arguments: ***recordid***

Optional arguments: None

Description: Delete a custom DNSSEC record from a domain. Only user-added records can be deleted. System-managed records must be removed by disabling DNSSEC. Get the recordid from domain/details.

## Archive module

_Manage archive volumes. Get information about archive volumes and create or edit volumes._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### archive/details

Url: `https://api.glesys.com/archive/details`

Method: Both Https **POST** and **GET**

Required arguments: ***username***

Optional arguments: None

Description: Get detailed information about an archive volume.

### archive/delete

Url: `https://api.glesys.com/archive/delete`

Method: Only Https **POST**

Required arguments: ***username***

Optional arguments: None

Description: Delete a archive volume. All files on the volume are permanently destroyed.

### archive/list

Url: `https://api.glesys.com/archive/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Lists all active disks on this account.

### archive/create

Url: `https://api.glesys.com/archive/create`

Method: Only Https **POST**

Required arguments: ***username*** , ***password*** , ***size***

Optional arguments: None

Description: Create a new backup volume. Size is in gigabytes.

### archive/changepassword

Url: `https://api.glesys.com/archive/changepassword`

Method: Only Https **POST**

Required arguments: ***username*** , ***password***

Optional arguments: None

Description: Change the password for an archive user.

### archive/resize

Url: `https://api.glesys.com/archive/resize`

Method: Only Https **POST**

Required arguments: ***username*** , ***size***

Optional arguments: None

Description: Resize an archive volume. It is only
        possible to upgrade the size of the disk. Downgrading is currently
        not supported. If you need to downgrade, please create a new volume
        and transfer all data to the new volume. Then delete the old volume.

### archive/changedescription

Url: `https://api.glesys.com/archive/changedescription`

Method: Only Https **POST**

Required arguments: ***username*** , ***description***

Optional arguments: None

Description: Change the description of an archive.

### archive/allowedarguments

Url: `https://api.glesys.com/archive/allowedarguments`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Lists the allowed arguments for some
        of the functions in this module such as archivesize.

## Email module

_Functions for managing email account and email aliases on domains._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### email/overview

Url: `https://api.glesys.com/email/overview`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: ***filter*** , ***page***

Description: Returns an overview of all domains and the number of email accounts and aliases. The
        results can be paginated by passing the `page` parameter and the relevant pagination information will be available in the
        `meta` property of the response object. The results can be filtered using the `filter` parameter.
    

### email/list

Url: `https://api.glesys.com/email/list`

Method: Both Https **POST** and **GET**

Required arguments: ***domainname***

Optional arguments: ***filter***

Description: Gets a list of all accounts and aliases of a domain with full details. It is also
        possible to filter the results by setting the optional filter parameter to an existing alias or account. Example:
        user@example.com.
        Please note that if you are getting the list using HTTP GET, you need to escape the @ in the filter (@ == %40).
        DEPRECATION: The 'quota' field is deprecated and has been replaced with 'quotaingib'.

### email/editaccount

Url: `https://api.glesys.com/email/editaccount`

Method: Only Https **POST**

Required arguments: ***emailaccount***

Optional arguments: ***antispamlevel*** , ***antivirus*** , ***autorespond*** , ***autorespondmessage*** , ***quotaingib*** , ***rejectspam***

Description: Edit an email account and change things like quota, autoresponse and antispam level.
        Allowed values for antispam is 0-5. Set rejectspam to completely reject spam instead of just marking it as spam(defaults to false).
        DEPRECATION: The 'quota' parameter is deprecated and has been replaced with 'quotaingib'.

### email/delete

Url: `https://api.glesys.com/email/delete`

Method: Only Https **POST**

Required arguments: ***email***

Optional arguments: None

Description: Delete an email-account or alias.

### email/createaccount

Url: `https://api.glesys.com/email/createaccount`

Method: Only Https **POST**

Required arguments: ***emailaccount***

Optional arguments: ***antispamlevel*** , ***antivirus*** , ***autorespond*** , ***autorespondmessage*** , ***quotaingib*** , ***rejectspam***

Description: Create an email account. Allowed values for antispam is 0-5. Set rejectspam to completely reject spam instead of just marking it as spam (defaults to false).
        DEPRECATION: The 'quota' parameter is deprecated and has been replaced with 'quotaingib'.

### email/quota

Url: `https://api.glesys.com/email/quota`

Method: Both Https **POST** and **GET**

Required arguments: ***emailaccount***

Optional arguments: None

Description: Gets quota information about an account. How much is being used and how much is available.
        DEPRECATION: The 'quota' and 'used' fields are deprecated and have been replaced with 'quotaingib' and 'usedquotainmib'

### email/createalias

Url: `https://api.glesys.com/email/createalias`

Method: Only Https **POST**

Required arguments: ***emailalias*** , ***goto***

Optional arguments: None

Description: Create an email alias.

### email/editalias

Url: `https://api.glesys.com/email/editalias`

Method: Only Https **POST**

Required arguments: ***emailalias*** , ***goto***

Optional arguments: None

Description: Edit an email alias.

### email/costs

Url: `https://api.glesys.com/email/costs`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get email related costs and pricelists.

### email/resetpassword

Url: `https://api.glesys.com/email/resetpassword`

Method: Only Https **POST**

Required arguments: ***emailaccount***

Optional arguments: None

Description: Reset password for an email account.

## Invoice module

_List invoices and manage invoicing related settings._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: no
    * customernumber: yes
* anonymous: no

### invoice/list

Url: `https://api.glesys.com/invoice/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all invoices of the customer that own this account.

### invoice/next

Url: `https://api.glesys.com/invoice/next`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Shows an estimation of what the next invoice will look like.
        This shows costs for servers, changes, what has been changed and summaries.

### invoice/paybypaypal

Url: `https://api.glesys.com/invoice/paybypaypal`

Method: Only Https **POST**

Required arguments: ***invoiceids***

Optional arguments: None

Description: Pay one (or more) invoices with paypal

## Country module

_Information about available country data._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### country/list

Url: `https://api.glesys.com/country/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Fetch a list of all known countries and territories.

## Colocationrack module

_Colocation rack overview._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### colocationrack/list

Url: `https://api.glesys.com/colocationrack/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List the colocation racks tied to the project.

## Colocationsuite module

_Colocation suite overview. A suite is a cage or room that one customer rents and fills with its own racks._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### colocationsuite/list

Url: `https://api.glesys.com/colocationsuite/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List the active colocation suites of the project, with the space and site of each suite.

## Customer module

_Manage the current customer._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: no
    * customernumber: yes
* anonymous: no

### customer/settings

Url: `https://api.glesys.com/customer/settings`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***name*** , ***address*** , ***zipcode*** , ***city*** , ***nationalidnumber*** , ***invoicereference*** , ***phonenumber*** , ***email*** , ***invoiceaddress*** , ***invoicezipcode*** , ***invoicecity*** , ***separateinvoiceaddress*** , ***vatnumber*** , ***paymentmethod***

Description: Change settings for an organization. NOTE! The
        field canpayinvoicesmanuallyusingpaypal is deprecated and can be removed without notice.

### customer/listcollaborators

Url: `https://api.glesys.com/customer/listcollaborators`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Lists the collaborators for the organization. Collaborators can be
        given access to projects within the organization. Organization owners has full access to the organization,
        including billing.

### customer/listprojects

Url: `https://api.glesys.com/customer/listprojects`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all Projects for this Organization. This endpoint is not accessible with an API key.

### customer/editcollaborator

Url: `https://api.glesys.com/customer/editcollaborator`

Method: Only Https **POST**

Required arguments: ***collaboratorid***

Optional arguments: ***isowner*** , ***projectaccess***

Description: Edit a collaborator. Project should be specified in the format
        `cl21345:full,cl6789:read`.
    

### customer/removecollaborator

Url: `https://api.glesys.com/customer/removecollaborator`

Method: Only Https **POST**

Required arguments: ***collaboratorid***

Optional arguments: None

Description: Removes a collaborator from the organization.

### customer/createproject

Url: `https://api.glesys.com/customer/createproject`

Method: Only Https **POST**

Required arguments: ***name***

Optional arguments: None

Description: Create a new project. Requires authentication as a user.

## Account module

_Functions to manage the current account._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### account/info

Url: `https://api.glesys.com/account/info`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Provides information about the currently logged in account. PLEASE NOTE: maxnumemailaccount has been deprecated in favor of maxnumemailaccounts.

## Paymentcard module

_Manage and use a users payment cards._

*Authentication:*

* apikey: no
* user login
    * username: yes
    * cloudaccount: no
    * customernumber: no
* anonymous: no

### paymentcard/add

Url: `https://api.glesys.com/paymentcard/add`

Method: Only Https **POST**

Required arguments: ***language***

Optional arguments: ***cutomernumber***

Description: Get an url that needs to be visited to add a new payment card for an organization.
    The language parameter determines the language of the website the url points to. Can be EN or SV.

## Vpn module

_Set up and handle VPN-accounts._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### vpn/listusers

Url: `https://api.glesys.com/vpn/listusers`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all vpn-users on this account

### vpn/createuser

Url: `https://api.glesys.com/vpn/createuser`

Method: Only Https **POST**

Required arguments: ***username*** , ***password***

Optional arguments: None

Description: Create a new vpn-user. Usernames has to be prefixed with your accountname, ex: clxxxxx_vpnuser.

### vpn/deleteuser

Url: `https://api.glesys.com/vpn/deleteuser`

Method: Only Https **POST**

Required arguments: ***username***

Optional arguments: None

Description: Delete a vpn-user from this account.

### vpn/edituser

Url: `https://api.glesys.com/vpn/edituser`

Method: Only Https **POST**

Required arguments: ***username***

Optional arguments: ***password*** , ***enabled***

Description: Enable/disable and change password for an vpn-user.

## Loadbalancer module

_Create and manage loadbalander instances._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### loadbalancer/list

Url: `https://api.glesys.com/loadbalancer/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all loadbalancers on your account

### loadbalancer/details

Url: `https://api.glesys.com/loadbalancer/details`

Method: Both Https **POST** and **GET**

Required arguments: ***loadbalancerid***

Optional arguments: None

Description: Detailed information about a loadbalancer instance

### loadbalancer/create

Url: `https://api.glesys.com/loadbalancer/create`

Method: Only Https **POST**

Required arguments: ***name*** , ***datacenter***

Optional arguments: None

Description: Creates a new loadbalancer with the
    provided `name` in the specified `datacenter`.

### loadbalancer/edit

Url: `https://api.glesys.com/loadbalancer/edit`

Method: Only Https **POST**

Required arguments: ***loadbalancerid***

Optional arguments: ***name***

Description: Edit a loadbalancer

### loadbalancer/destroy

Url: `https://api.glesys.com/loadbalancer/destroy`

Method: Only Https **POST**

Required arguments: ***loadbalancerid***

Optional arguments: None

Description: Completly destroys a specified loadbalancer instance

### loadbalancer/addfrontend

Url: `https://api.glesys.com/loadbalancer/addfrontend`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***name*** , ***port*** , ***backendname***

Optional arguments: ***sslcertificate*** , ***maxconnections*** , ***clienttimeout***

Description: Creates a frontend on specified loadbalancer.
    It will bind to a port on the loadbalancer instance and forward it to the specified backend.

### loadbalancer/editfrontend

Url: `https://api.glesys.com/loadbalancer/editfrontend`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***frontendname***

Optional arguments: ***sslcertificate*** , ***port*** , ***maxconnections*** , ***clienttimeout***

Description: Edit a frontend on a loadbalancer.

### loadbalancer/removefrontend

Url: `https://api.glesys.com/loadbalancer/removefrontend`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***frontendname***

Optional arguments: None

Description: Remove a specifed fronted.

### loadbalancer/addbackend

Url: `https://api.glesys.com/loadbalancer/addbackend`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***name***

Optional arguments: ***mode*** , ***stickysession*** , ***connecttimeout*** , ***responsetimeout***

Description: Creates a backend on specified loadbalancer.
    It will forward traffic from related frontend to specified targets.
    Mode will default to TCP but HTTP mode can be used to get more HTTP specific functions as StickySessions
    which will route traffic from a specific client only to a specific target.

### loadbalancer/editbackend

Url: `https://api.glesys.com/loadbalancer/editbackend`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname***

Optional arguments: ***mode*** , ***stickysession*** , ***connecttimeout*** , ***responsetimeout***

Description: Edit a backend on a loadbalancer.

### loadbalancer/removebackend

Url: `https://api.glesys.com/loadbalancer/removebackend`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname***

Optional arguments: None

Description: Remove a specified backend.

### loadbalancer/addtarget

Url: `https://api.glesys.com/loadbalancer/addtarget`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname*** , ***ipaddress*** , ***port*** , ***name*** , ***weight***

Optional arguments: None

Description: Creates as target which will represent one of the servers related
    backends will forward traffic to.

### loadbalancer/edittarget

Url: `https://api.glesys.com/loadbalancer/edittarget`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname*** , ***targetname***

Optional arguments: ***ipaddress*** , ***port*** , ***weight***

Description: Edit the options for the specified target.

### loadbalancer/enabletarget

Url: `https://api.glesys.com/loadbalancer/enabletarget`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname*** , ***targetname***

Optional arguments: None

Description: Enables specified target.

### loadbalancer/disabletarget

Url: `https://api.glesys.com/loadbalancer/disabletarget`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname*** , ***targetname***

Optional arguments: None

Description: Disables specified target. A disabled target will NOT recive any traffic

### loadbalancer/removetarget

Url: `https://api.glesys.com/loadbalancer/removetarget`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname*** , ***name***

Optional arguments: None

Description: Removes specified target

### loadbalancer/addcertificate

Url: `https://api.glesys.com/loadbalancer/addcertificate`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***certificatename*** , ***certificate***

Optional arguments: None

Description: Add ssl certficate to loadbalancer instance. certificate should be a
    base64 encoded .pem file that contains a certificate and a private key.
    Note: ssl will not automatically be used, you will need to added it to a frontend.

### loadbalancer/listcertificate

Url: `https://api.glesys.com/loadbalancer/listcertificate`

Method: Both Https **POST** and **GET**

Required arguments: ***loadbalancerid***

Optional arguments: None

Description: List certificate attached to an loadbalancer instance.

### loadbalancer/removecertificate

Url: `https://api.glesys.com/loadbalancer/removecertificate`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***certificatename***

Optional arguments: None

Description: Removes ssl certificate from loadbalancer instance.

### loadbalancer/errors

Url: `https://api.glesys.com/loadbalancer/errors`

Method: Both Https **POST** and **GET**

Required arguments: ***loadbalancerid***

Optional arguments: None

Description: Show loadbalancer errors

### loadbalancer/addtoblocklist

Url: `https://api.glesys.com/loadbalancer/addtoblocklist`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***prefix***

Optional arguments: None

Description: Blocks ip or prefix from access any url on the loadbalancer

### loadbalancer/removefromblocklist

Url: `https://api.glesys.com/loadbalancer/removefromblocklist`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***prefix***

Optional arguments: None

Description: Removed an ip or prefix from loadbalancer blocklist

## User module

_Log in/out and manage the currently logged in user._

*Authentication:*

* apikey: no
* user login
    * username: yes
    * cloudaccount: no
    * customernumber: no
* anonymous: no

### user/createorganization

Url: `https://api.glesys.com/user/createorganization`

Method: Only Https **POST**

Required arguments: ***country*** , ***type*** , ***name***

Optional arguments: None

Description: Create an organization for the current user.

### user/details

Url: `https://api.glesys.com/user/details`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get information about the currently logged in user. Username, name, twofactor method and more.

### user/edit

Url: `https://api.glesys.com/user/edit`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***name***

Description: Update information about the current user.

### user/login

Url: `https://api.glesys.com/user/login`

Method: Only Https **POST**

Required arguments: ***username*** , ***password***

Optional arguments: ***otp*** , ***verificationcode***

Description: This function is used to login with an username and password.
    If twofactor authentication is enabled, an authentication token is required.
You will be provided with an temporary API key that can be used together with any of the organizations or projects that the user has access to.
One of these project keys or organization numbers and the API key can be used as authentication for subsequent API requests.
Script that needs to use the API should generally not use this. Using non-temporary API keys created through Glesys Cloud
is far better for that use case as they don't require you to share your password and OTP-devices and can be limited to accept
connections from just a few ip adresses and can limit which functions they can be used with.

### user/logout

Url: `https://api.glesys.com/user/logout`

Method: Only Https **POST**

Required arguments: None

Optional arguments: None

Description: Destroy the current user session.

### user/enabletwofactor

Url: `https://api.glesys.com/user/enabletwofactor`

Method: Only Https **POST**

Required arguments: ***method*** , ***secret*** , ***verification***

Optional arguments: None

Description: Set advanced Two-factor authentication method for the currently logged in user. By default the login procedure uses email based two-factor authentiication, it is possible to use a yubikey or TOTP as an advanced security measure beyond that.

### user/disabletwofactor

Url: `https://api.glesys.com/user/disabletwofactor`

Method: Only Https **POST**

Required arguments: ***password*** , ***otp***

Optional arguments: None

Description: Revert to use email based two-factor authentication for the currently logged in user.

### user/changepassword

Url: `https://api.glesys.com/user/changepassword`

Method: Only Https **POST**

Required arguments: ***currentpassword*** , ***newpassword***

Optional arguments: ***otp***

Description: Change password for the currently logged in user. This require otp-authentication if it is enabled for the user. All active sessions will be terminated.

### user/listorganizations

Url: `https://api.glesys.com/user/listorganizations`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Lists information about the organizations your user belongs to.

### user/listinvites

Url: `https://api.glesys.com/user/listinvites`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Lists pending invitations where the invite's recipient email exactly matches the authenticated user's username.

### user/searchdata

Url: `https://api.glesys.com/user/searchdata`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a dataset for service entites on the projects and organizations this user has access to. This dataset can be used for searches.

### user/signup

Url: `https://api.glesys.com/user/signup`

Method: Only Https **POST**

Required arguments: ***name*** , ***email*** , ***password*** , ***locale*** , ***useragent*** , ***termsofservice***

Optional arguments: None

Description: Signup to create a new user.
To proceed with a sign up you need to accept the Terms of Service and the Privacy Policy, they are available at https://glesys.com/terms-policies.

### user/supportchallenge

Url: `https://api.glesys.com/user/supportchallenge`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: TODO

### user/initiatesupportchallenge

Url: `https://api.glesys.com/user/initiatesupportchallenge`

Method: Only Https **POST**

Required arguments: None

Optional arguments: None

Description: TODO

### user/confirm

Url: `https://api.glesys.com/user/confirm`

Method: Only Https **POST**

Required arguments: ***token***

Optional arguments: None

Description: Confirm signup.

## Api module

_Information about the Glesys API, such as service information._

*Authentication:*

Not required. 

### api/maintenance

Url: `https://api.glesys.com/api/maintenance`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of Glesys services that are in maintenance mode.

### api/serviceinfo

Url: `https://api.glesys.com/api/serviceinfo`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Deprecated. Please use https://www.glesys-status.com/api/v1/status instead.

### api/listfunctions

Url: `https://api.glesys.com/api/listfunctions`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all functions in the api

## Sshkey module

_Module for managing SSH keys that can be used for Glesys servers._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### sshkey/add

Url: `https://api.glesys.com/sshkey/add`

Method: Only Https **POST**

Required arguments: ***sshkey*** , ***description***

Optional arguments: None

Description: Add public sshkey to your account which can be used when deploying new servers.

### sshkey/list

Url: `https://api.glesys.com/sshkey/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List your saved sshkeys.

### sshkey/remove

Url: `https://api.glesys.com/sshkey/remove`

Method: Only Https **POST**

Required arguments: ***sshkeyids***

Optional arguments: None

Description: Remove specified sshkey.

## Networkadapter module

_Set up and handle network adapters._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### networkadapter/create

Url: `https://api.glesys.com/networkadapter/create`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***bandwidth*** , ***adaptertype*** , ***networkid*** , ***name***

Description: Create a network adapter.

### networkadapter/details

Url: `https://api.glesys.com/networkadapter/details`

Method: Both Https **POST** and **GET**

Required arguments: ***networkadapterid***

Optional arguments: None

Description: Details for a network adapter.

### networkadapter/edit

Url: `https://api.glesys.com/networkadapter/edit`

Method: Only Https **POST**

Required arguments: ***networkadapterid***

Optional arguments: ***bandwidth*** , ***networkid*** , ***name***

Description: Edit a network adapter.

### networkadapter/delete

Url: `https://api.glesys.com/networkadapter/delete`

Method: Only Https **POST**

Required arguments: ***networkadapterid***

Optional arguments: None

Description: Delete a network adapter.

## Networkcircuit module

_View information about your network circuits._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### networkcircuit/details

Url: `https://api.glesys.com/networkcircuit/details`

Method: Both Https **POST** and **GET**

Required arguments: ***networkcircuitid***

Optional arguments: None

Description: Show information of a specific network circuit, including a verbose view of the billing.

### networkcircuit/list

Url: `https://api.glesys.com/networkcircuit/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of all network circuits in this project.

## Network module

_Set up and manage Networks._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### network/list

Url: `https://api.glesys.com/network/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List your networks.

### network/details

Url: `https://api.glesys.com/network/details`

Method: Both Https **POST** and **GET**

Required arguments: ***networkid***

Optional arguments: None

Description: Details for a specific network

### network/create

Url: `https://api.glesys.com/network/create`

Method: Only Https **POST**

Required arguments: ***datacenter*** , ***description***

Optional arguments: None

Description: Create a network

### network/delete

Url: `https://api.glesys.com/network/delete`

Method: Only Https **POST**

Required arguments: ***networkid***

Optional arguments: None

Description: Delete a network

### network/edit

Url: `https://api.glesys.com/network/edit`

Method: Only Https **POST**

Required arguments: ***networkid***

Optional arguments: ***description***

Description: Edit a network

## Filestorage module

_Manage file storages._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### filestorage/createvolume

Url: `https://api.glesys.com/filestorage/createvolume`

Method: Only Https **POST**

Required arguments: ***datacenter*** , ***planid***

Optional arguments: ***name*** , ***autopromotion***

Description: Create a new file storage.

### filestorage/listvolumes

Url: `https://api.glesys.com/filestorage/listvolumes`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List file storages.

### filestorage/volumedetails

Url: `https://api.glesys.com/filestorage/volumedetails`

Method: Both Https **POST** and **GET**

Required arguments: ***volumeid***

Optional arguments: None

Description: Details for a file storage.

### filestorage/editvolume

Url: `https://api.glesys.com/filestorage/editvolume`

Method: Only Https **POST**

Required arguments: ***volumeid***

Optional arguments: ***accesslist*** , ***planid*** , ***autopromotion***

Description: Edit a file storage

### filestorage/deletevolume

Url: `https://api.glesys.com/filestorage/deletevolume`

Method: Only Https **POST**

Required arguments: ***volumeid***

Optional arguments: None

Description: Delete a file storage.

### filestorage/resourceusage

Url: `https://api.glesys.com/filestorage/resourceusage`

Method: Both Https **POST** and **GET**

Required arguments: ***volumeid***

Optional arguments: None

Description: Resource usage for a file storage.

### filestorage/listplans

Url: `https://api.glesys.com/filestorage/listplans`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: ***volumeid***

Description: List all available plans.

## Project module

_Manage your projects._

*Authentication:*

* apikey: no
* user login
    * username: yes
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### project/edit

Url: `https://api.glesys.com/project/edit`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***name*** , ***color***

Description: Edit a project.

### project/rename

Url: `https://api.glesys.com/project/rename`

Method: Only Https **POST**

Required arguments: ***name***

Optional arguments: None

Description: Rename a project.

### project/delete

Url: `https://api.glesys.com/project/delete`

Method: Only Https **POST**

Required arguments: None

Optional arguments: None

Description: Request to delete a project.

## Objectstorage module

_Manage your Object Storage Instances_

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### objectstorage/instancedetails

Url: `https://api.glesys.com/objectstorage/instancedetails`

Method: Both Https **POST** and **GET**

Required arguments: ***instanceid***

Optional arguments: None

Description: Get detailed information of an Object Storage Instance such as datacenter, descriptions and associated credentials.

### objectstorage/listinstances

Url: `https://api.glesys.com/objectstorage/listinstances`

Method: Both Https **POST** and **GET**

Required arguments: ***projectkey***

Optional arguments: None

Description: Get a list of Object Storage Instances for a project

### objectstorage/createinstance

Url: `https://api.glesys.com/objectstorage/createinstance`

Method: Only Https **POST**

Required arguments: ***projectkey*** , ***datacenter***

Optional arguments: ***description*** , ***createinitialbucket***

Description: Create a new Object Storage Instance. Your first credentials will be created automatically

### objectstorage/editinstance

Url: `https://api.glesys.com/objectstorage/editinstance`

Method: Only Https **POST**

Required arguments: ***instanceid***

Optional arguments: ***description***

Description: Update the description of an Object Storage Instance.

### objectstorage/deleteinstance

Url: `https://api.glesys.com/objectstorage/deleteinstance`

Method: Only Https **POST**

Required arguments: ***instanceid***

Optional arguments: None

Description: Delete an Object Storage Instance together with credentials and all of your files. This change is final and cannot be undone. You will NOT be asked for confirmation.

### objectstorage/createcredential

Url: `https://api.glesys.com/objectstorage/createcredential`

Method: Only Https **POST**

Required arguments: ***instanceid***

Optional arguments: ***description***

Description: Create credentials for an Object Storage Instance.

### objectstorage/deletecredential

Url: `https://api.glesys.com/objectstorage/deletecredential`

Method: Only Https **POST**

Required arguments: ***credentialid*** , ***instanceid***

Optional arguments: None

Description: Delete credentials for an Object Storage Instance. This will not delete any associated files

### objectstorage/estimatedcost

Url: `https://api.glesys.com/objectstorage/estimatedcost`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***instanceid*** , ***averageUsageInGib***

Description: Get cost for new or existing Object Storage Instance.

### objectstorage/costs

Url: `https://api.glesys.com/objectstorage/costs`

Method: Both Https **POST** and **GET**

Required arguments: ***projectkey***

Optional arguments: ***instanceid*** , ***includelines***

Description: Get the current monthly cost per Object Storage Instance for a project. Pass includelines=yes for the per-line breakdown.

## Serverdisk module

_Manage additional disks for your servers. Currently only supported for the VMware platform._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### serverdisk/create

Url: `https://api.glesys.com/serverdisk/create`

Method: Only Https **POST**

Required arguments: ***serverid*** , ***name*** , ***sizeingib***

Optional arguments: ***type***

Description: Create a new disk for a server. Allowed disk types are gold and silver.

### serverdisk/reconfigure

Url: `https://api.glesys.com/serverdisk/reconfigure`

Method: Only Https **POST**

Required arguments: ***id*** , ***sizeingib***

Optional arguments: None

Description: Reconfigure a disk. Currently only supports reconfiguring the size of the
        disk. The new size cannot be lower or equal to the current size.

### serverdisk/updatename

Url: `https://api.glesys.com/serverdisk/updatename`

Method: Only Https **POST**

Required arguments: ***id*** , ***name***

Optional arguments: None

Description: Update the name for a disk.

### serverdisk/delete

Url: `https://api.glesys.com/serverdisk/delete`

Method: Only Https **POST**

Required arguments: ***id***

Optional arguments: None

Description: Delete a disk. This change is final and cannot be undone.

### serverdisk/limits

Url: `https://api.glesys.com/serverdisk/limits`

Method: Both Https **POST** and **GET**

Required arguments: ***serverid***

Optional arguments: None

Description: Show disk limits for a server. This includes the number of additional disks
        allowed per server as well as the minimum and maximum size per disk. Note that the minimum and maximum size
        allowed might vary depending on which data center the server belongs to.

### serverdisk/estimatedcost

Url: `https://api.glesys.com/serverdisk/estimatedcost`

Method: Only Https **POST**

Required arguments: ***serverid***

Optional arguments: ***additionaldiskingibdelta*** , ***additionalgolddiskingibdelta*** , ***additionalsilverdiskingibdelta***

Description: Estimate additional disk cost for a server. The
        `additionaldiskingibdelta` parameter can be used to calculate an estimate with an increased or decreased
        amount of addtitional disk space. For example, setting this parameter to 10 for a server with 20 GiB in
        additional disk space will result in an estimated cost for 30 GiB in addtional disk space. The `current` object
        in the response contains the current additional disk cost for the server. The `estimated` object in the response
        contains the estimated additional disk cost for the server including overrides. The `diff` object in the response
        contains the difference between the `estimated` and `current` object.

## Privatenetwork module

_Manage your private networks_

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### privatenetwork/details

Url: `https://api.glesys.com/privatenetwork/details`

Method: Both Https **POST** and **GET**

Required arguments: ***privatenetworkid***

Optional arguments: None

Description: Get detailed information of a private network.

### privatenetwork/list

Url: `https://api.glesys.com/privatenetwork/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of private networks for a project

### privatenetwork/create

Url: `https://api.glesys.com/privatenetwork/create`

Method: Only Https **POST**

Required arguments: ***name***

Optional arguments: None

Description: Create a new private network.

### privatenetwork/edit

Url: `https://api.glesys.com/privatenetwork/edit`

Method: Only Https **POST**

Required arguments: ***privatenetworkid***

Optional arguments: ***name***

Description: Update the name of a private network.

### privatenetwork/delete

Url: `https://api.glesys.com/privatenetwork/delete`

Method: Only Https **POST**

Required arguments: ***privatenetworkid***

Optional arguments: None

Description: Delete a private network.

### privatenetwork/listsegments

Url: `https://api.glesys.com/privatenetwork/listsegments`

Method: Both Https **POST** and **GET**

Required arguments: ***privatenetworkid***

Optional arguments: None

Description: Get a list of network segments for a private network

### privatenetwork/createsegment

Url: `https://api.glesys.com/privatenetwork/createsegment`

Method: Only Https **POST**

Required arguments: ***ipv4subnet*** , ***name*** , ***privatenetworkid*** , ***platform*** , ***datacenter***

Optional arguments: None

Description: Create a new network segment.

### privatenetwork/editsegment

Url: `https://api.glesys.com/privatenetwork/editsegment`

Method: Only Https **POST**

Required arguments: ***id***

Optional arguments: ***name*** , ***routable***

Description: Update the name or routing state of a private network segment.

### privatenetwork/deletesegment

Url: `https://api.glesys.com/privatenetwork/deletesegment`

Method: Only Https **POST**

Required arguments: ***id***

Optional arguments: None

Description: Delete a network segment.

### privatenetwork/estimatedcost

Url: `https://api.glesys.com/privatenetwork/estimatedcost`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***privatenetworkid*** , ***routablesegments***

Description: Estimate cost for a new or existing private network. The `current` object in the response contains the current
cost. The `estimated` object contains the estimated cost when overrides are applied. The `diff` object contains
the difference between `estimated` and `current`. The top-level `price`, `discount`, and `total` fields are
deprecated; for existing private networks they mirror `current`, for new private networks they mirror
`estimated`.

## Blockstorage module

_Manage your Block Storage volumes._

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### blockstorage/list

Url: `https://api.glesys.com/blockstorage/list`

Method: Both Https **POST** and **GET**

Required arguments: ***projectkey***

Optional arguments: None

Description: Get a list of Block Storage volumes for a project.

### blockstorage/details

Url: `https://api.glesys.com/blockstorage/details`

Method: Both Https **POST** and **GET**

Required arguments: ***volumeid***

Optional arguments: None

Description: Get details for a Block Storage volume.

### blockstorage/listtiers

Url: `https://api.glesys.com/blockstorage/listtiers`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of available Block Storage tiers.

### blockstorage/estimatedcost

Url: `https://api.glesys.com/blockstorage/estimatedcost`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***volumeid*** , ***projectkey*** , ***tier*** , ***sizeingib***

Description: Estimate cost for a Block Storage volume, new or existing.

### blockstorage/create

Url: `https://api.glesys.com/blockstorage/create`

Method: Only Https **POST**

Required arguments: ***projectkey*** , ***datacenter*** , ***tier*** , ***name*** , ***sizeingib***

Optional arguments: None

Description: Create a new Block Storage volume in a project.

### blockstorage/edit

Url: `https://api.glesys.com/blockstorage/edit`

Method: Only Https **POST**

Required arguments: ***volumeid*** , ***name***

Optional arguments: None

Description: Rename a Block Storage volume.

### blockstorage/resize

Url: `https://api.glesys.com/blockstorage/resize`

Method: Only Https **POST**

Required arguments: ***volumeid*** , ***sizeingib***

Optional arguments: None

Description: Grow a Block Storage volume. The volume must be attached to a server.

### blockstorage/attach

Url: `https://api.glesys.com/blockstorage/attach`

Method: Only Https **POST**

Required arguments: ***volumeid*** , ***serverid***

Optional arguments: None

Description: Attach a Block Storage volume to a server.

### blockstorage/detach

Url: `https://api.glesys.com/blockstorage/detach`

Method: Only Https **POST**

Required arguments: ***volumeid***

Optional arguments: None

Description: Detach a Block Storage volume from its server.

### blockstorage/delete

Url: `https://api.glesys.com/blockstorage/delete`

Method: Only Https **POST**

Required arguments: ***volumeid***

Optional arguments: None

Description: Delete a Block Storage volume. The volume must be detached first.

## Shipment module

_missing_

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### shipment/list

Url: `https://api.glesys.com/shipment/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: TODO

### shipment/create

Url: `https://api.glesys.com/shipment/create`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***site*** , ***datacenter*** , ***trackingid***

Description: Register a shipment to a Glesys site. Exactly one of site and datacenter is required. We recommend site. Use FAL4.SE, STO1.SE or OUL16.FI as site, in upper or lower case. Datacenter accepts dc-fbg1 and dc-sto1.

### shipment/edit

Url: `https://api.glesys.com/shipment/edit`

Method: Only Https **POST**

Required arguments: ***key*** , ***trackingid***

Optional arguments: None

Description: TODO

### shipment/cancel

Url: `https://api.glesys.com/shipment/cancel`

Method: Only Https **POST**

Required arguments: ***key***

Optional arguments: None

Description: TODO

## Remotehands module

_missing_

*Authentication:*

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

### remotehands/list

Url: `https://api.glesys.com/remotehands/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: TODO

### remotehands/details

Url: `https://api.glesys.com/remotehands/details`

Method: Both Https **POST** and **GET**

Required arguments: ***key***

Optional arguments: None

Description: TODO

### remotehands/downloadattachment

Url: `https://api.glesys.com/remotehands/downloadattachment`

Method: Both Https **POST** and **GET**

Required arguments: ***attachmentid***

Optional arguments: None

Description: Get a short-lived URL to download an attachment. Files still being scanned for malware, or that were blocked, can't be downloaded.

### remotehands/create

Url: `https://api.glesys.com/remotehands/create`

Method: Only Https **POST**

Required arguments: ***servicekeys*** , ***instructions*** , ***executionoption***

Optional arguments: ***trackingids*** , ***shipmentkeys*** , ***title***

Description: TODO

### remotehands/addattachment

Url: `https://api.glesys.com/remotehands/addattachment`

Method: Only Https **POST**

Required arguments: ***key*** , ***filename*** , ***contenttype*** , ***sizeinbytes***

Optional arguments: None

Description: Add a file to a pending or in-progress remote hands request. The response contains an uploadurl to PUT the file to before uploadurlexpiresat, with contenttype as its Content-Type. PNG, JPEG, PDF and XLSX, up to 10 MiB each and 10 per request.

### remotehands/cancel

Url: `https://api.glesys.com/remotehands/cancel`

Method: Only Https **POST**

Required arguments: ***key***

Optional arguments: None

Description: TODO

