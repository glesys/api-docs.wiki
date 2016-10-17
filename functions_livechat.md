#livechat module

[Back to module list](API-modules)

_Livechat with GleSYS support team._

##Authentication

* apikey: yes
* user login
    * username: no
    * cloudaccount: yes
    * customernumber: no
* anonymous: yes

##Functions

<a name='top'></a>

1. [newsession](#livechatnewsession)
1. [getmessages](#livechatgetmessages)
1. [closesession](#livechatclosesession)
1. [postmessage](#livechatpostmessage)
1. [status](#livechatstatus)
1. [sessioninfo](#livechatsessioninfo)


<a name='livechatnewsession'></a>
###livechat/newsession

Url: `https://api.glesys.com/livechat/newsession`

Method: Only Https **POST**

Required arguments: ***name***

Optional arguments: None

Description: Creates a new livechat session. You will get a sessionid and a sessionkey back,
                                           that will used by all other functions in this module.
                                           This function (and all other functions in this module) can be used without
                                           authenticating with an accountname and an api-key. If you dont authenticate the
                                           account field in the output will be null. If you authenticate, this field will
                                           contain your current account. This is used by GleSYS to verify that you have the
                                           right to make changes on your account.

Example: 

    curl -X PATCH --data-urlencode "name=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/livechat/newsession/

[Back to table of contents.](#top)

<a name='livechatgetmessages'></a>
###livechat/getmessages

Url: `https://api.glesys.com/livechat/getmessages`

Method: Both Https **POST** and **GET**

Required arguments: ***sessionid*** , ***sessionkey***

Optional arguments: ***onlynew***

Description: Gets all messages in the current chat session. If you set the optional parameter
                                           onlynew to true, you will only get new messages. All calls to getmessages marks
                                           all messages in the current session as old.

Example: 

    curl -X PATCH --data-urlencode "sessionid=[data]" --data-urlencode "sessionkey=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/livechat/getmessages/

[Back to table of contents.](#top)

<a name='livechatclosesession'></a>
###livechat/closesession

Url: `https://api.glesys.com/livechat/closesession`

Method: Only Https **POST**

Required arguments: ***sessionid*** , ***sessionkey***

Optional arguments: None

Description: Closes the current session.

Example: 

    curl -X PATCH --data-urlencode "sessionid=[data]" --data-urlencode "sessionkey=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/livechat/closesession/

[Back to table of contents.](#top)

<a name='livechatpostmessage'></a>
###livechat/postmessage

Url: `https://api.glesys.com/livechat/postmessage`

Method: Only Https **POST**

Required arguments: ***sessionid*** , ***sessionkey*** , ***message***

Optional arguments: None

Description: Posts a message to the current session.

Example: 

    curl -X PATCH --data-urlencode "sessionid=[data]" --data-urlencode "sessionkey=[data]" --data-urlencode "message=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/livechat/postmessage/

[Back to table of contents.](#top)

<a name='livechatstatus'></a>
###livechat/status

Url: `https://api.glesys.com/livechat/status`

Method: Both Https **POST** and **GET**

Required arguments: None

Optional arguments: None

Description: Get information about if the livechat is opened or closed.

Example: 

    curl -X PATCH -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/livechat/status/

[Back to table of contents.](#top)

<a name='livechatsessioninfo'></a>
###livechat/sessioninfo

Url: `https://api.glesys.com/livechat/sessioninfo`

Method: Only Https **POST**

Required arguments: ***sessionid*** , ***sessionkey***

Optional arguments: None

Description: This function can be used to know if the current session is active or not.

Example: 

    curl -X PATCH --data-urlencode "sessionid=[data]" --data-urlencode "sessionkey=[data]" -k --basic -u [API-USER]:[API-KEY] https://api.glesys.com/livechat/sessioninfo/

[Back to table of contents.](#top)

