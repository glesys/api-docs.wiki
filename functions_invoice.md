#invoice module

<a name='top'></a>
[Back to module list](apimodules)

1. [settings](#invoicesettings)
1. [billingperiod](#invoicebillingperiod)
1. [list](#invoicelist)
1. [next](#invoicenext)
1. [paymenthistory](#invoicepaymenthistory)


<a name='invoicesettings'></a>
[Back to table of contents.](#top)
##invoice/settings

Url: `https://api.glesys.com/invoice/settings`

Method: Only Https POST

Required arguments: None

Optional arguments: ***invoicemethod*** , ***invoiceemailaddress*** , ***vatnumber***

Description: Change invoice method and invoice email address.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/invoice/settings/`

<a name='invoicebillingperiod'></a>
[Back to table of contents.](#top)
##invoice/billingperiod

Url: `https://api.glesys.com/invoice/billingperiod`

Method: Only Https POST

Required arguments: None

Optional arguments: ***account*** , ***interval***

Description: TODO

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/invoice/billingperiod/`

<a name='invoicelist'></a>
[Back to table of contents.](#top)
##invoice/list

Url: `https://api.glesys.com/invoice/list`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: List all invoices of the customer that own this account.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/invoice/list/`

<a name='invoicenext'></a>
[Back to table of contents.](#top)
##invoice/next

Url: `https://api.glesys.com/invoice/next`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: Shows an estimation of what the next invoice will look like.
        This shows costs for servers, changes, what has been changed and summaries.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/invoice/next/`

<a name='invoicepaymenthistory'></a>
[Back to table of contents.](#top)
##invoice/paymenthistory

Url: `https://api.glesys.com/invoice/paymenthistory`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: TODO

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/invoice/paymenthistory/`

