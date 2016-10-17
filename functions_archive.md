#archive module

[Back to module list](API-modules)

_Manage archive volumes. Get information about archive volumes and create or edit volumes._

##Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: no

##Functions

<a name='top'></a>

1. [details](#archivedetails)
1. [delete](#archivedelete)
1. [list](#archivelist)
1. [create](#archivecreate)
1. [changepassword](#archivechangepassword)
1. [resize](#archiveresize)
1. [changedescription](#archivechangedescription)
1. [allowedarguments](#archiveallowedarguments)


<a name='archivedetails'></a>
###archive/details

Url: `https://api.glesys.com/archive/details`

Method: Both Https **POST** and **GET**

Required arguments: ***username***

Optional arguments: None

Description: Get detailed information about an archive volume.

Example: 

    curl -X PATCH --data-urlencode "username=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/archive/details/

[Back to table of contents.](#top)

<a name='archivedelete'></a>
###archive/delete

Url: `https://api.glesys.com/archive/delete`

Method: Only Https **POST**

Required arguments: ***username***

Optional arguments: None

Description: Delete a archive volume. All files on the volume are permanently destroyed.

Example: 

    curl -X PATCH --data-urlencode "username=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/archive/delete/

[Back to table of contents.](#top)

<a name='archivelist'></a>
###archive/list

Url: `https://api.glesys.com/archive/list`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Lists all active disks on this account.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/archive/list/

[Back to table of contents.](#top)

<a name='archivecreate'></a>
###archive/create

Url: `https://api.glesys.com/archive/create`

Method: Only Https **POST**

Required arguments: ***username*** , ***password*** , ***size***

Optional arguments: None

Description: Create a new backup volume. Size is in gigabytes.

Example: 

    curl -X PATCH --data-urlencode "username=[data]" --data-urlencode "password=[data]" --data-urlencode "size=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/archive/create/

[Back to table of contents.](#top)

<a name='archivechangepassword'></a>
###archive/changepassword

Url: `https://api.glesys.com/archive/changepassword`

Method: Only Https **POST**

Required arguments: ***username*** , ***password***

Optional arguments: None

Description: Change the password for an archive user.

Example: 

    curl -X PATCH --data-urlencode "username=[data]" --data-urlencode "password=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/archive/changepassword/

[Back to table of contents.](#top)

<a name='archiveresize'></a>
###archive/resize

Url: `https://api.glesys.com/archive/resize`

Method: Only Https **POST**

Required arguments: ***username*** , ***size***

Optional arguments: None

Description: Resize an archive volume. It is only 
        possible to upgrade the size of the disk. Downgrading is currently
        not supported. If you need to downgrade, please create a new volume
        and transfer all data to the new volume. Then delete the old volume.

Example: 

    curl -X PATCH --data-urlencode "username=[data]" --data-urlencode "size=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/archive/resize/

[Back to table of contents.](#top)

<a name='archivechangedescription'></a>
###archive/changedescription

Url: `https://api.glesys.com/archive/changedescription`

Method: Only Https **POST**

Required arguments: ***username*** , ***description***

Optional arguments: None

Description: Change the description of an archive.

Example: 

    curl -X PATCH --data-urlencode "username=[data]" --data-urlencode "description=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/archive/changedescription/

[Back to table of contents.](#top)

<a name='archiveallowedarguments'></a>
###archive/allowedarguments

Url: `https://api.glesys.com/archive/allowedarguments`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Lists the allowed arguments for some
        of the functions in this module such as archivesize.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/archive/allowedarguments/

[Back to table of contents.](#top)

