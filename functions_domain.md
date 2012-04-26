#domain module

<a name='top'></a>
[Back to module list](apimodules)

1. [list](#domainlist)
1. [add](#domainadd)
1. [details](#domaindetails)
1. [edit](#domainedit)
1. [delete](#domaindelete)
1. [updaterecord](#domainupdaterecord)
1. [listrecords](#domainlistrecords)
1. [addrecord](#domainaddrecord)
1. [deleterecord](#domaindeleterecord)


<a name='domainlist'></a>
[Back to table of contents.](#top)
##domain/list

Url: `https://api.glesys.com/domain/list`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: Get a list of all domains on this account. The glesysnameserver-item in the returned 
        data shows if this domain actually uses glesys nameservers or not. It looks in the domains NS-records for .namesystem.se

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/domain/list/`

<a name='domainadd'></a>
[Back to table of contents.](#top)
##domain/add

Url: `https://api.glesys.com/domain/add`

Method: Only Https POST

Required arguments: ***domainname***

Optional arguments: ***primarynameserver*** , ***responsibleperson*** , ***ttl*** , ***refresh*** , ***retry*** , ***expire*** , ***minimum*** , ***createrecords***

Description: Add a domain to our dns-system. Some default records will be created on the domain.
        If the optional argument create_records is set to 0, only NS and SOA records will be created by default.

Example: `curl -X POST -d domainname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/add/`

<a name='domaindetails'></a>
[Back to table of contents.](#top)
##domain/details

Url: `https://api.glesys.com/domain/details`

Method: Both Https POST and GET

Required arguments: ***domainname***

Optional arguments: None

Description: TODO

Example: `curl -X POST -d domainname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/details/`

<a name='domainedit'></a>
[Back to table of contents.](#top)
##domain/edit

Url: `https://api.glesys.com/domain/edit`

Method: Only Https POST

Required arguments: ***domainname***

Optional arguments: ***primarynameserver*** , ***responsibleperson*** , ***ttl*** , ***refresh*** , ***retry*** , ***expire*** , ***minimum***

Description: edit soa for a domain in our dns-system

Example: `curl -X POST -d domainname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/edit/`

<a name='domaindelete'></a>
[Back to table of contents.](#top)
##domain/delete

Url: `https://api.glesys.com/domain/delete`

Method: Only Https POST

Required arguments: ***domainname***

Optional arguments: None

Description: Delete a domain from the dns system

Example: `curl -X POST -d domainname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/delete/`

<a name='domainupdaterecord'></a>
[Back to table of contents.](#top)
##domain/updaterecord

Url: `https://api.glesys.com/domain/updaterecord`

Method: Only Https POST

Required arguments: ***recordid***

Optional arguments: ***ttl*** , ***host*** , ***type*** , ***data***

Description: Update a records dns information

Example: `curl -X POST -d recordid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/updaterecord/`

<a name='domainlistrecords'></a>
[Back to table of contents.](#top)
##domain/listrecords

Url: `https://api.glesys.com/domain/listrecords`

Method: Only Https POST

Required arguments: ***domainname***

Optional arguments: None

Description: List records for a given domain.

Example: `curl -X POST -d domainname=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/listrecords/`

<a name='domainaddrecord'></a>
[Back to table of contents.](#top)
##domain/addrecord

Url: `https://api.glesys.com/domain/addrecord`

Method: Only Https POST

Required arguments: ***domainname*** , ***host*** , ***type*** , ***data***

Optional arguments: ***ttl***

Description: TODO

Example: `curl -X POST -d domainname=[data]&host=[data]&type=[data]&data=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/addrecord/`

<a name='domaindeleterecord'></a>
[Back to table of contents.](#top)
##domain/deleterecord

Url: `https://api.glesys.com/domain/deleterecord`

Method: Only Https POST

Required arguments: ***recordid***

Optional arguments: None

Description: removes a dns record from a domain

Example: `curl -X POST -d recordid=[data] -k --basic -u :[API-KEY] https://api.glesys.com/domain/deleterecord/`

