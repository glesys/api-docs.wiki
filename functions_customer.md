#customer module

[Back to module list](API-modules)

_Manage the current customer._

##Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: no
    * customernumber: yes
* anonymous: no

##Functions

<a name='top'></a>

1. [info](#customerinfo)
1. [contactinfo](#customercontactinfo)


<a name='customerinfo'></a>
###customer/info

Url: `https://api.glesys.com/customer/info`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Show basic information about the customer. This includes customernumber, contactinfo and sla-information.
        The sla levels are called base, bronze, gold and platinum. All customers have at least base level.
        If base level is active for this customer, the pincode, phonenumber and cost.amount-fields will be null.
        

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/customer/info/

[Back to table of contents.](#top)

<a name='customercontactinfo'></a>
###customer/contactinfo

Url: `https://api.glesys.com/customer/contactinfo`

Method: Only Https **POST**

Required arguments: None

Optional arguments: ***companyname*** , ***contactperson*** , ***invoicereference*** , ***address*** , ***zipcode*** , ***city*** , ***country*** , ***nationalidnumber*** , ***phonenumber*** , ***email*** , ***invoiceaddress*** , ***invoicezipcode*** , ***invoicecity*** , ***invoicecountry*** , ***separateinvoiceaddress***

Description: List and change contact and invoicing information about this customer.
        You can also set if you want an separate invoice address or not.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/customer/contactinfo/

[Back to table of contents.](#top)

