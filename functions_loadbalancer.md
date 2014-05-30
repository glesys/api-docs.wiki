#loadbalancer module

<a name='top'></a>
[Back to module list](API-modules)

1. [list](#loadbalancerlist)
1. [details](#loadbalancerdetails)
1. [create](#loadbalancercreate)
1. [edit](#loadbalanceredit)
1. [addfrontend](#loadbalanceraddfrontend)
1. [editfrontend](#loadbalancereditfrontend)
1. [addbackend](#loadbalanceraddbackend)
1. [editbackend](#loadbalancereditbackend)
1. [addtarget](#loadbalanceraddtarget)
1. [removetarget](#loadbalancerremovetarget)
1. [enabletarget](#loadbalancerenabletarget)
1. [disabletarget](#loadbalancerdisabletarget)
1. [edittarget](#loadbalanceredittarget)
1. [removebackend](#loadbalancerremovebackend)
1. [removefrontend](#loadbalancerremovefrontend)
1. [destroy](#loadbalancerdestroy)


<a name='loadbalancerlist'></a>
##loadbalancer/list

Url: `https://api.glesys.com/loadbalancer/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all loadbalancers on your account

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/loadbalancer/list/

[Back to table of contents.](#top)

<a name='loadbalancerdetails'></a>
##loadbalancer/details

Url: `https://api.glesys.com/loadbalancer/details`

Method: Both Https **POST** and **GET**

Required arguments: ***loadbalancerid***

Optional arguments: None

Description: Detailed information about a loadbalancer instance

Example: 

    curl -X POST -d loadbalancerid=[data] -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/loadbalancer/details/

[Back to table of contents.](#top)

<a name='loadbalancercreate'></a>
##loadbalancer/create

Url: `https://api.glesys.com/loadbalancer/create`

Method: Only Https **POST**

Required arguments: ***name*** , ***datacenter*** , ***ipaddress***

Optional arguments: None

Description: Creates a new loadbalancer instance

Example: 

    curl -X POST -d name=[data]&datacenter=[data]&ipaddress=[data] -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/loadbalancer/create/

[Back to table of contents.](#top)

<a name='loadbalanceredit'></a>
##loadbalancer/edit

Url: `https://api.glesys.com/loadbalancer/edit`

Method: Only Https **POST**

Required arguments: ***loadbalancerid***

Optional arguments: ***name***

Description: Edit a loadbalancer

Example: 

    curl -X POST -d loadbalancerid=[data] -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/loadbalancer/edit/

[Back to table of contents.](#top)

<a name='loadbalanceraddfrontend'></a>
##loadbalancer/addfrontend

Url: `https://api.glesys.com/loadbalancer/addfrontend`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***name*** , ***port*** , ***backendname***

Optional arguments: None

Description: Creates a frontend on specified loadbalancer. It will bind to a port on the loadbalancer instance and forward it to the specified backend.

Example: 

    curl -X POST -d loadbalancerid=[data]&name=[data]&port=[data]&backendname=[data] -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/loadbalancer/addfrontend/

[Back to table of contents.](#top)

<a name='loadbalancereditfrontend'></a>
##loadbalancer/editfrontend

Url: `https://api.glesys.com/loadbalancer/editfrontend`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***frontendname***

Optional arguments: ***port***

Description: Edit a frontend on a loadbalancer.

Example: 

    curl -X POST -d loadbalancerid=[data]&frontendname=[data] -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/loadbalancer/editfrontend/

[Back to table of contents.](#top)

<a name='loadbalanceraddbackend'></a>
##loadbalancer/addbackend

Url: `https://api.glesys.com/loadbalancer/addbackend`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***name***

Optional arguments: ***mode*** , ***stickysession***

Description: Creates a backend on specified loadbalancer. It will forward traffic from related frontend to specified targets. 
Mode will default to TCP but HTTP mode can be used to get more HTTP specific functions as StickySessions which will route traffic from a specific client only to a specific target.

Example: 

    curl -X POST -d loadbalancerid=[data]&name=[data] -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/loadbalancer/addbackend/

[Back to table of contents.](#top)

<a name='loadbalancereditbackend'></a>
##loadbalancer/editbackend

Url: `https://api.glesys.com/loadbalancer/editbackend`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname***

Optional arguments: ***mode*** , ***stickysession***

Description: Edit a frontend on a loadbalancer.

Example: 

    curl -X POST -d loadbalancerid=[data]&backendname=[data] -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/loadbalancer/editbackend/

[Back to table of contents.](#top)

<a name='loadbalanceraddtarget'></a>
##loadbalancer/addtarget

Url: `https://api.glesys.com/loadbalancer/addtarget`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname*** , ***ipaddress*** , ***port*** , ***name*** , ***weight***

Optional arguments: None

Description: Creates as target which will represent one of the servers related backends will forward traffic to.

Example: 

    curl -X POST -d loadbalancerid=[data]&backendname=[data]&ipaddress=[data]&port=[data]&name=[data]&weight=[data] -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/loadbalancer/addtarget/

[Back to table of contents.](#top)

<a name='loadbalancerremovetarget'></a>
##loadbalancer/removetarget

Url: `https://api.glesys.com/loadbalancer/removetarget`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname*** , ***name***

Optional arguments: None

Description: Removes specified target

Example: 

    curl -X POST -d loadbalancerid=[data]&backendname=[data]&name=[data] -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/loadbalancer/removetarget/

[Back to table of contents.](#top)

<a name='loadbalancerenabletarget'></a>
##loadbalancer/enabletarget

Url: `https://api.glesys.com/loadbalancer/enabletarget`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname*** , ***targetname***

Optional arguments: None

Description: Enables specified target.

Example: 

    curl -X POST -d loadbalancerid=[data]&backendname=[data]&targetname=[data] -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/loadbalancer/enabletarget/

[Back to table of contents.](#top)

<a name='loadbalancerdisabletarget'></a>
##loadbalancer/disabletarget

Url: `https://api.glesys.com/loadbalancer/disabletarget`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname*** , ***targetname***

Optional arguments: None

Description: Disables specified target. A disabled target will NOT recive any traffic

Example: 

    curl -X POST -d loadbalancerid=[data]&backendname=[data]&targetname=[data] -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/loadbalancer/disabletarget/

[Back to table of contents.](#top)

<a name='loadbalanceredittarget'></a>
##loadbalancer/edittarget

Url: `https://api.glesys.com/loadbalancer/edittarget`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname*** , ***targetname***

Optional arguments: ***ipaddress*** , ***port*** , ***weight***

Description: Edit the options for the specified target.

Example: 

    curl -X POST -d loadbalancerid=[data]&backendname=[data]&targetname=[data] -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/loadbalancer/edittarget/

[Back to table of contents.](#top)

<a name='loadbalancerremovebackend'></a>
##loadbalancer/removebackend

Url: `https://api.glesys.com/loadbalancer/removebackend`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***backendname***

Optional arguments: None

Description: Remove a specified backend.

Example: 

    curl -X POST -d loadbalancerid=[data]&backendname=[data] -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/loadbalancer/removebackend/

[Back to table of contents.](#top)

<a name='loadbalancerremovefrontend'></a>
##loadbalancer/removefrontend

Url: `https://api.glesys.com/loadbalancer/removefrontend`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***frontendname***

Optional arguments: None

Description: Remove a specifed fronted.

Example: 

    curl -X POST -d loadbalancerid=[data]&frontendname=[data] -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/loadbalancer/removefrontend/

[Back to table of contents.](#top)

<a name='loadbalancerdestroy'></a>
##loadbalancer/destroy

Url: `https://api.glesys.com/loadbalancer/destroy`

Method: Only Https **POST**

Required arguments: ***loadbalancerid*** , ***keepip***

Optional arguments: None

Description: Completly destroys a specified loadbalancer instance

Example: 

    curl -X POST -d loadbalancerid=[data]&keepip=[data] -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/loadbalancer/destroy/

[Back to table of contents.](#top)

