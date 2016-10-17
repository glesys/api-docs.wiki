#ip module

[Back to module list](API-modules)

_Functions for managing IP adresses, and their PTR records._

##Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

##Functions

<a name='top'></a>

1. [listfree](#iplistfree)
1. [listown](#iplistown)
1. [details](#ipdetails)
1. [take](#iptake)
1. [release](#iprelease)
1. [add](#ipadd)
1. [remove](#ipremove)
1. [setptr](#ipsetptr)
1. [resetptr](#ipresetptr)


<a name='iplistfree'></a>
###ip/listfree

Url: `https://api.glesys.com/ip/listfree`

Method: Both Https **POST** and **GET**

Required arguments: ***ipversion*** , ***datacenter*** , ***platform***

Optional arguments: None

Description: Get a list of all ip adresses that are
        available and not used on any account or server.

Example: 

    curl -X PATCH --data-urlencode "ipversion=[data]" --data-urlencode "datacenter=[data]" --data-urlencode "platform=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/ip/listfree/

[Back to table of contents.](#top)

<a name='iplistown'></a>
###ip/listown

Url: `https://api.glesys.com/ip/listown`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: ***used*** , ***serverid*** , ***ipversion*** , ***datacenter*** , ***platform***

Description: List all ip adresses that are reserved
        on this account. This is both ip-adresses that are beeing used by
        servers and those that are free, on this account. You are able to filter
        the results using the optional arguments.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/ip/listown/

[Back to table of contents.](#top)

<a name='ipdetails'></a>
###ip/details

Url: `https://api.glesys.com/ip/details`

Method: Both Https **POST** and **GET**

Required arguments: ***ipaddress***

Optional arguments: None

Description: Get detailed information about an
        ip-address such as gateway and netmask. This information is not
        available, or needed, on all platforms.

Example: 

    curl -X PATCH --data-urlencode "ipaddress=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/ip/details/

[Back to table of contents.](#top)

<a name='iptake'></a>
###ip/take

Url: `https://api.glesys.com/ip/take`

Method: Only Https **POST**

Required arguments: ***ipaddress***

Optional arguments: None

Description: Take an free ip and add it to this account.
        You can list free ips with the function ip/listfree. Once you have
        reserved an free ip on this account you can add it to a server with
        the ip/add function.

Example: 

    curl -X PATCH --data-urlencode "ipaddress=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/ip/take/

[Back to table of contents.](#top)

<a name='iprelease'></a>
###ip/release

Url: `https://api.glesys.com/ip/release`

Method: Only Https **POST**

Required arguments: ***ipaddress***

Optional arguments: None

Description: Return an unused ip-address to the pool
        of free ips. This ip cannot be allocated to an server.
        If it is, you have to remove it first with the ip/remove
        function before you can release it with ip/release.

Example: 

    curl -X PATCH --data-urlencode "ipaddress=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/ip/release/

[Back to table of contents.](#top)

<a name='ipadd'></a>
###ip/add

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

    curl -X PATCH --data-urlencode "ipaddress=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/ip/add/

[Back to table of contents.](#top)

<a name='ipremove'></a>
###ip/remove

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

    curl -X PATCH --data-urlencode "ipaddress=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/ip/remove/

[Back to table of contents.](#top)

<a name='ipsetptr'></a>
###ip/setptr

Url: `https://api.glesys.com/ip/setptr`

Method: Only Https **POST**

Required arguments: ***ipaddress*** , ***data***

Optional arguments: None

Description: Sets PTR data for an IP. Use ip/listown or ip/details to get current PTR data

Example: 

    curl -X PATCH --data-urlencode "ipaddress=[data]" --data-urlencode "data=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/ip/setptr/

[Back to table of contents.](#top)

<a name='ipresetptr'></a>
###ip/resetptr

Url: `https://api.glesys.com/ip/resetptr`

Method: Only Https **POST**

Required arguments: ***ipaddress***

Optional arguments: None

Description: Resets PTR to default value

Example: 

    curl -X PATCH --data-urlencode "ipaddress=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/ip/resetptr/

[Back to table of contents.](#top)

