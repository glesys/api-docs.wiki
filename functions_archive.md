#archive module

<a name='top'></a>
[Back to module list](apimodules)

1. [details](#archivedetails)
1. [delete](#archivedelete)
1. [list](#archivelist)
1. [create](#archivecreate)
1. [changepassword](#archivechangepassword)
1. [resize](#archiveresize)
1. [allowedarguments](#archiveallowedarguments)


<a name='archivedetails'></a>
[Back to table of contents.](#top)
##archive/details

Url: `https://api.glesys.com/archive/details`

Method: Both Https POST and GET

Required arguments: ***username***

Optional arguments: None

Description: Get detailed information about an archive volume.

Example: `curl -X POST -d username=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/details/`

<a name='archivedelete'></a>
[Back to table of contents.](#top)
##archive/delete

Url: `https://api.glesys.com/archive/delete`

Method: Only Https POST

Required arguments: ***username***

Optional arguments: None

Description: Delete a archive volume. All files on the volume 

Example: `curl -X POST -d username=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/delete/`

<a name='archivelist'></a>
[Back to table of contents.](#top)
##archive/list

Url: `https://api.glesys.com/archive/list`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: Lists all active disks on this account.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/archive/list/`

<a name='archivecreate'></a>
[Back to table of contents.](#top)
##archive/create

Url: `https://api.glesys.com/archive/create`

Method: Only Https POST

Required arguments: ***username*** , ***password*** , ***size***

Optional arguments: None

Description: Create a new backup volume. Size is in gigabytes.

Example: `curl -X POST -d username=[data]&password=[data]&size=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/create/`

<a name='archivechangepassword'></a>
[Back to table of contents.](#top)
##archive/changepassword

Url: `https://api.glesys.com/archive/changepassword`

Method: Only Https POST

Required arguments: ***username*** , ***password***

Optional arguments: None

Description: Change the password for an archive user.

Example: `curl -X POST -d username=[data]&password=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/changepassword/`

<a name='archiveresize'></a>
[Back to table of contents.](#top)
##archive/resize

Url: `https://api.glesys.com/archive/resize`

Method: Only Https POST

Required arguments: ***username*** , ***size***

Optional arguments: None

Description: Resize an archive volume. It is only 
        possible to upgrade the size of the disk. Downgrading is currently
        not supported. If you need to downgrade, please create a new volume
        and transfer all data to the new volume. Then delete the old volume.

Example: `curl -X POST -d username=[data]&size=[data] -k --basic -u :[API-KEY] https://api.glesys.com/archive/resize/`

<a name='archiveallowedarguments'></a>
[Back to table of contents.](#top)
##archive/allowedarguments

Url: `https://api.glesys.com/archive/allowedarguments`

Method: Both Https POST and GET

Required arguments: None

Optional arguments: None

Description: Lists the allowed arguments for some
        of the functions in this module such as archivesize.

Example: `curl -X POST -k --basic -u :[API-KEY] https://api.glesys.com/archive/allowedarguments/`

