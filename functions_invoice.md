#invoice module

<a name='top'></a>
[Back to module list](API-modules)

1. [allowedarguments](#invoiceallowedarguments)
1. [billingperiod](#invoicebillingperiod)
1. [settings](#invoicesettings)
1. [list](#invoicelist)
1. [next](#invoicenext)
1. [paymenthistory](#invoicepaymenthistory)
1. [paybycard](#invoicepaybycard)
1. [paybypaypal](#invoicepaybypaypal)


<a name='invoiceallowedarguments'></a>
##invoice/allowedarguments

Url: `https://api.glesys.com/invoice/allowedarguments`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Gets a list of the values that the invoice functions allow.

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/invoice/allowedarguments/

[Back to table of contents.](#top)

<a name='invoicebillingperiod'></a>
##invoice/billingperiod

Url: `https://api.glesys.com/invoice/billingperiod`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***account*** , ***interval***

Description: Change the billing period of this account or another account on this customer. 
        You can choose between 1 or 3 months. Not all customers are allowed to change their billing period. 
        The limit mainly applies to new customers.

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/invoice/billingperiod/

[Back to table of contents.](#top)

<a name='invoicesettings'></a>
##invoice/settings

Url: `https://api.glesys.com/invoice/settings`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***invoicemethod*** , ***invoiceemailaddress*** , ***vatnumber*** , ***paymentdays***

Description: Change invoice method and invoice email address.

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/invoice/settings/

[Back to table of contents.](#top)

<a name='invoicelist'></a>
##invoice/list

Url: `https://api.glesys.com/invoice/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List all invoices of the customer that own this account.

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/invoice/list/

[Back to table of contents.](#top)

<a name='invoicenext'></a>
##invoice/next

Url: `https://api.glesys.com/invoice/next`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Shows an estimation of what the next invoice will look like.
        This shows costs for servers, changes, what has been changed and summaries.

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/invoice/next/

[Back to table of contents.](#top)

<a name='invoicepaymenthistory'></a>
##invoice/paymenthistory

Url: `https://api.glesys.com/invoice/paymenthistory`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: List payments made by this customer.

Example: 

    curl -X POST -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/invoice/paymenthistory/

[Back to table of contents.](#top)

<a name='invoicepaybycard'></a>
##invoice/paybycard

Url: `https://api.glesys.com/invoice/paybycard`

Method: Only Https **POST**

Required arguments: ***invoicenumbers*** , ***paymentcardid***

Optional arguments: None

Description: Pay one (or more) invoices with an payment card

Example: 

    curl -X POST -d "invoicenumbers=[data]&paymentcardid=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/invoice/paybycard/

[Back to table of contents.](#top)

<a name='invoicepaybypaypal'></a>
##invoice/paybypaypal

Url: `https://api.glesys.com/invoice/paybypaypal`

Method: Only Https **POST**

Required arguments: ***invoicenumbers***

Optional arguments: None

Description: Pay one (or more) invoices with paypal

Example: 

    curl -X POST -d "invoicenumbers=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/invoice/paybypaypal/

[Back to table of contents.](#top)

