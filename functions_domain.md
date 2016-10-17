#domain module

[Back to module list](API-modules)

_Functions to manage domains and records, such as registrations, renewals or changes to the DNS zone._

##Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

##Functions

<a name='top'></a>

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


<a name='domainlist'></a>
###domain/list

Url: `https://api.glesys.com/domain/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get a list of all domains on this account. The glesysnameserver-item in the returned
        data shows if this domain actually uses glesys nameservers or not. It looks in the domains NS-records for .namesystem.se

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/list/

[Back to table of contents.](#top)

<a name='domainadd'></a>
###domain/add

Url: `https://api.glesys.com/domain/add`

Method: Only Https **POST**

Required arguments: ***domainname***

Optional arguments: ***primarynameserver*** , ***responsibleperson*** , ***ttl*** , ***refresh*** , ***retry*** , ***expire*** , ***minimum*** , ***createrecords***

Description: Add a domain to our dns-system. Some default records will be created on the domain.
        If the optional argument create_records is set to 0, only NS and SOA records will be created by default.

Example: 

    curl -X PATCH --data-urlencode "domainname=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/add/

[Back to table of contents.](#top)

<a name='domainregister'></a>
###domain/register

Url: `https://api.glesys.com/domain/register`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***email*** , ***firstname*** , ***lastname*** , ***organization*** , ***organizationnumber*** , ***address*** , ***city*** , ***zipcode*** , ***country*** , ***phonenumber***

Optional arguments: ***fax*** , ***numyears***

Description: Register a domain. The domain has to be added to the account first by calling domain/add. Always send puny-coded domains to the api if you have international characters in it. The optional argument numyears decides how many years the domain in registered for. It defaults to the lowest number of years allowed for the tld.

Example: 

    curl -X PATCH --data-urlencode "domainname=[data]" --data-urlencode "email=[data]" --data-urlencode "firstname=[data]" --data-urlencode "lastname=[data]" --data-urlencode "organization=[data]" --data-urlencode "organizationnumber=[data]" --data-urlencode "address=[data]" --data-urlencode "city=[data]" --data-urlencode "zipcode=[data]" --data-urlencode "country=[data]" --data-urlencode "phonenumber=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/register/

[Back to table of contents.](#top)

<a name='domaintransfer'></a>
###domain/transfer

Url: `https://api.glesys.com/domain/transfer`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***authcode*** , ***email*** , ***firstname*** , ***lastname*** , ***organization*** , ***organizationnumber*** , ***address*** , ***city*** , ***zipcode*** , ***country*** , ***phonenumber***

Optional arguments: ***fax*** , ***numyears***

Description: Transfer a domain to glesys. The domain has to be added to the account first by calling domain/add. Always send puny-coded domains to the api if you have international characters in it. The optional argument numyears decides how many years the domain in registered for. It defaults to the lowest number of years allowed for the tld.

Example: 

    curl -X PATCH --data-urlencode "domainname=[data]" --data-urlencode "authcode=[data]" --data-urlencode "email=[data]" --data-urlencode "firstname=[data]" --data-urlencode "lastname=[data]" --data-urlencode "organization=[data]" --data-urlencode "organizationnumber=[data]" --data-urlencode "address=[data]" --data-urlencode "city=[data]" --data-urlencode "zipcode=[data]" --data-urlencode "country=[data]" --data-urlencode "phonenumber=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/transfer/

[Back to table of contents.](#top)

<a name='domainrenew'></a>
###domain/renew

Url: `https://api.glesys.com/domain/renew`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***numyears***

Optional arguments: None

Description: Renew a domain. The domain has to be added to the account first by calling domain/add. 

Example: 

    curl -X PATCH --data-urlencode "domainname=[data]" --data-urlencode "numyears=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/renew/

[Back to table of contents.](#top)

<a name='domainsetautorenew'></a>
###domain/setautorenew

Url: `https://api.glesys.com/domain/setautorenew`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***autorenew***

Optional arguments: None

Description: Activate/deactivate autorenewal for a domain.

Example: 

    curl -X PATCH --data-urlencode "domainname=[data]" --data-urlencode "autorenew=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/setautorenew/

[Back to table of contents.](#top)

<a name='domaindetails'></a>
###domain/details

Url: `https://api.glesys.com/domain/details`

Method: Both Https **POST** and **GET**

Required arguments: ***domainname***

Optional arguments: None

Description: Gets detailed information about this domain. This is basically the information available in the domains SOA-record.

Example: 

    curl -X PATCH --data-urlencode "domainname=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/details/

[Back to table of contents.](#top)

<a name='domainavailable'></a>
###domain/available

Url: `https://api.glesys.com/domain/available`

Method: Both Https **POST** and **GET**

Required arguments: ***search***

Optional arguments: None

Description: Checks if the domain is available for registration.
        You can either set search to the domain you are interested in or leave out the tld and search for all tlds that we offer for registration.
        Example: example.com or example.

Example: 

    curl -X PATCH --data-urlencode "search=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/available/

[Back to table of contents.](#top)

<a name='domainpricelist'></a>
###domain/pricelist

Url: `https://api.glesys.com/domain/pricelist`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all prices for all operations (registrations, transfers etc) for all TLDs supported by GleSYS.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/pricelist/

[Back to table of contents.](#top)

<a name='domainedit'></a>
###domain/edit

Url: `https://api.glesys.com/domain/edit`

Method: Only Https **POST**

Required arguments: ***domainname***

Optional arguments: ***primarynameserver*** , ***responsibleperson*** , ***ttl*** , ***refresh*** , ***retry*** , ***expire*** , ***minimum***

Description: Edit soa for a domain in our dns-system

Example: 

    curl -X PATCH --data-urlencode "domainname=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/edit/

[Back to table of contents.](#top)

<a name='domaindelete'></a>
###domain/delete

Url: `https://api.glesys.com/domain/delete`

Method: Only Https **POST**

Required arguments: ***domainname***

Optional arguments: ***forcedeleteemail***

Description: Deletes a domain from the dns system. By default, you will get an error message if
        you try to delete a domain with active email accounts or active email aliases. To override this,
        and force the removal of all the emailaccounts on the domain, set the forcedeleteemail parameter to true.

Example: 

    curl -X PATCH --data-urlencode "domainname=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/delete/

[Back to table of contents.](#top)

<a name='domainupdaterecord'></a>
###domain/updaterecord

Url: `https://api.glesys.com/domain/updaterecord`

Method: Only Https **POST**

Required arguments: ***recordid***

Optional arguments: ***ttl*** , ***host*** , ***type*** , ***data***

Description: Update a records dns information

Example: 

    curl -X PATCH --data-urlencode "recordid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/updaterecord/

[Back to table of contents.](#top)

<a name='domainlistrecords'></a>
###domain/listrecords

Url: `https://api.glesys.com/domain/listrecords`

Method: Only Https **POST**

Required arguments: ***domainname***

Optional arguments: None

Description: List records for a given domain. This information includes the recordid.

Example: 

    curl -X PATCH --data-urlencode "domainname=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/listrecords/

[Back to table of contents.](#top)

<a name='domainaddrecord'></a>
###domain/addrecord

Url: `https://api.glesys.com/domain/addrecord`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***host*** , ***type*** , ***data***

Optional arguments: ***ttl***

Description: Adds a dns record to a domain

Example: 

    curl -X PATCH --data-urlencode "domainname=[data]" --data-urlencode "host=[data]" --data-urlencode "type=[data]" --data-urlencode "data=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/addrecord/

[Back to table of contents.](#top)

<a name='domaindeleterecord'></a>
###domain/deleterecord

Url: `https://api.glesys.com/domain/deleterecord`

Method: Only Https **POST**

Required arguments: ***recordid***

Optional arguments: None

Description: Removes a dns record from a domain. Get the recordid from domain/listrecords

Example: 

    curl -X PATCH --data-urlencode "recordid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/deleterecord/

[Back to table of contents.](#top)

<a name='domainallowedarguments'></a>
###domain/allowedarguments

Url: `https://api.glesys.com/domain/allowedarguments`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Lists the allowed arguments for some
        of the functions in this module such as register. Some tlds require that the registering part has connections to the country.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/allowedarguments/

[Back to table of contents.](#top)

<a name='domainchangenameservers'></a>
###domain/changenameservers

Url: `https://api.glesys.com/domain/changenameservers`

Method: Only Https **POST**

Required arguments: ***domainname*** , ***ns1*** , ***ns2***

Optional arguments: ***ns3*** , ***ns4***

Description: Change nameservers for a domain. Check the registrarinfo field in domain/details to know if this can be done for a domain.

Example: 

    curl -X PATCH --data-urlencode "domainname=[data]" --data-urlencode "ns1=[data]" --data-urlencode "ns2=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/changenameservers/

[Back to table of contents.](#top)

<a name='domainlegacywebhosting'></a>
###domain/legacywebhosting

Url: `https://api.glesys.com/domain/legacywebhosting`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List domains on the account that have been migrated from web hosting accounts.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/domain/legacywebhosting/

[Back to table of contents.](#top)

