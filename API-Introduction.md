#Introduction to GleSYS API

- [Background and introduction](#background)
- [Preparations](#preparations)
    - [API keys](#keys)
    - [API documentation](#documentation)
    - [Introduction to GleSYS API](#introduction)
    - [Examples](#examples)
- [RESTful (Not really)](#restful)
- [Construction of API calls](#apicalls)
    - [URL](#url)
    - [Arguments](#arguments)
    - [Formats](#formats)
- [Testing](#testing)
    - [cURL](#curl)
    - [Wiztools RESTClient](#wiztools)

<a name=background>
##Background and introduction
The purpose of GleSYS API (application programming interface) is to allow
our customers to access their services and make changes from any script. 
We don't want our API to be a limited subset  of functions compared to 
our control panel. If you can do it on customer.glesys.com,
you should be able to do it through api.glesys.com. We are not fully there yet but we
are working hard on getting there.

Please let us know if you find any bugs or if you have any
suggestions on how we can improve our API or our Control Panel.

We are also looking for examples that we can publish under 
<a href="https://github.com/GleSYS/API"> Examples</a>. It can be anything 
from a one-liner to an full-fledged control panel. Please send
any examples, feedback or suggestions to 
<a href="support@glesys.se">support@glesys.se</a>.
There might be some good discounts in it for you!

<a name=preparations>
##Preparations
The first thing you need in order to access GleSYS API is an user name and an 
API key. A new API key can be generated here in GleSYS Control Panel, 
by going to the <a href="https://customer.glesys.com/#api/keys">API keys page</a>. 
You should also go through the documentation available here on 
customer.glesys.com.

The API section of this Control Panel contains the following subsections.

<a name=keys>
###API keys
The <a href="https://customer.glesys.com/#api/keys">API keys page</a> is where you can create new 
        API keys. Each key has a list of allowed hosts. Only these hosts are allowed
        to use this key. You can supply an IP address, an IP range or a host name.

_Examples:_

    192.0.2.7 
    192.0.2.0/24
    workstation.example.com

You also have to specify which functions each API key is allowed to access.
This makes it possible to create an key that only has access to 
start/stop/restart server, for example. It is good practice to restrict 
your API keys as much as possible.

Please observe that the default settings for an API key is to not 
allow any hosts and deny access to all functions. You have to change 
this after you create the key in order for it to be useful.

<a name=documentation>
###API documentation
<a href="https://github.com/GleSYS/API/wiki/API-Documentation">Documentation for all API functions.</a> This is automatically generated
from an call to the API. That makes this documentation available 
directly from the API. More information on how to access the
documentation that way is available below in the 
<a href="#apicalls">Construction of API calls</a> section.
    
If you feel that anything is missing or unclear in 
this documentation, please let us know by sending an email
to <a href="mailto:support@glesys.se">support@glesys.se</a>
or by using the feedback form to the left on this page.


<a name=introduction>
###Introduction to GleSYS API
This document.

<a name=examples>
###Examples
<a href="https://github.com/GleSYS/API">On this page</a> we are trying to build a collection of examples that
you can use directly of modify to fit your needs. If you write a
script that uses our API, please consider sharing it. 
We reward examples with  discounts!

<a name=restful>
##RESTful (Not really)
All calls to GleSYS API are made through the HTTP protocol. 
The supported methods are POST and GET. All calls support POST but
not all support GET. It is insecure to send passwords and other
sensitive information in URLs so functions that need this type of
information doesn't support GET. For a full list of functions and
what methods they support go to the 
<a href="https://github.com/GleSYS/API/wiki/API-Documentation">API Documentation</a>.

RESTful APIs often use the GET, POST, PUT and DELETE methods of
the HTTP protocol. We think this would make our API overcomplicated.
Because of this we mainly use the POST method. We have also added
support for the GET method to some functions. If a function supports
both POST and GET, it doesn't matter what method you use, they are
functionally identical.

The reason for adding support for GET is that it is so simple to use. 
You could just use an web browser (or script) to visit
<i>https://CL12345:API-KEY@api.glesys.com/server/list</i> to list your servers.
If you use a web browser you can even leave out the user name and password,
visit <i>https://api.glesys.com/server/list</i> and let the browser ask
you for the information.

<a name=apicalls>
##Construction of API calls

<a name=url>
###URL
The URL of an API call is constructed in the following manner.

`https://api.glesys.com/module/function/`

You will always need to supply the name of the module and the name of the function that you want to call. 
If you request the URL `https://api.glesys.com/server/list` you make a call to the list function of the server module. This function will list all servers on your account.


If you make a request directly to `https://api.glesys.com/` without 
supplying a module or a function, you will get a list of all 
available modules. If you make an request to an existing module but
leave out the name of the function, you will get a list of all functions
that is available in this module (ex: `https://api.glesys.se/server` ).
The same information is also available on the 
<a href="https://github.com/GleSYS/API/wiki/API-Documentation">API Documentation page</a>.

<a name=arguments>
###Arguments
Many of the functions also take arguments. Some of the arguments are required and
some of them are optional. For a full list of arguments for each
function, and which are required or optional, take a look at the
<a href="https://github.com/GleSYS/API/wiki/API-Documentation">API Documentation</a>.
        
If you use the POST method the arguments should be provided in the body of
the request. It could look like this:

`serverid=vz123&type=reboot`

Together with the url `https://api.glesys.com/server/stop` , 
this call will reboot the server with serverid vz123.

If you use GET, all arguments is listed in the url in the following format:

`serverid/vz123/type/reboot`

The complete URL in this case will then become:

`https://api.glesys.com/server/stop/serverid/vz123/type/reboot`

This call will also reboot the server with serverid vz123.

If a function is called and the arguments doesn't pass validation, an error describing what went wrong is displayed. Be sure to escape any arguments passed to the API. For instance, replace spaces with + signs.
A call to the function server/create with the following arguments;

`disksize=five&template=Windows+3.11&platform=Xen`

will result in the following output.

    <?xml version=\"1.0\" encoding=\"utf-8\"?>
    <xml>
     <response>
      <status>
       <code>400</code>
       <text>The datacenter field is required.
        The hostname field is required.
        The template is not a template. Allowed: Ubuntu 11.04 x64, CentOS 5.5 x64, CentOS 5.5 x86, Debian 5.0.1 x64, Gentoo 10.1 x64, Ubuntu 10.10 x64, Ubuntu 8.04 x64, Windows Server 2008 x86 web, Windows Server 2008 x64 web, Debian-6 x64, Ubuntu 10.04 LTS 64-bit, Windows Server 2008 R2 x64 web
        The disksize is not a valid disksize. Allowed: 5, 10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 120, 140, 150, 200, 250, 300
        The memorysize field is required.
        The cpucores field is required.
        The rootpw field is required.
        The transfer field is required.
       </text>
       <transactionid/>
      </status>
      <arguments>
       <disksize>five</disksize>
       <template>Windows 3.11</template>
       <platform>Xen</platform>
      </arguments>
     </response>
    </xml>

This makes the API somewhat self documenting.

<a name=formats>
###Formats
You can also change the format of the output from the API. You do this by setting the format argument. This can be added to the URL both for GET and POST requests.

If you want to list all servers on your account in JSON format you can do so by using the following URL.

`https://CL12345:API-KEY@api.glesys.com/server/list/format/json`

At this moment we have support for the following formats:
`xml, rawxml, json, serialize, php`

We are open for suggestions so feel free to contact us if you think a format is missing.

XML is the standard format.

<a name=testing>
##Testing

<a name=curl>
###cURL
To use cURL is probably the easiest way to test our API. Just visit the 
<a href="https://github.com/GleSYS/API/wiki/API-Documentation">API documentation page</a> and copy the curl 
examples that are available for each of the functions. Just change 
the user name, API key and set the parameters to real values and 
run the command.

<a name=wiztools>
###Wiztools RESTClient
Another great way to test our API is to download the Wiztools RESTClient.
It is based on Java and should be able to run on most platforms.
It can be found here:
<a href="http://code.google.com/p/rest-client/">http://code.google.com/p/rest-client/</a>

For starters, download and run the application.

As the URL, type in `https://api.glesys.com` followed by the module
and the function. To list servers, you should type in 
`https://api.glesys.com/server/list`.

In the Method tab, set the HTTP Method to GET or POST. You can take a 
look at the documentation to see which functions support which method.
It is safe to select POST here as all functions support POST.

If you use POST, you first have to change the Content-Type. Click on the
button with the pencil and window in the Body tab. Select 
`application/x-www-form-urlencoded` as the content-type. 
Leave the charset as UTF-8.

The arguments can now be listed in the text-field in the body tab in
the following format:

`serverid=vz123&type=reboot`

The URL should just be set to reference the module and function. 
In this case: `https://api.glesys.com/server/stop`.

If you use GET, all arguments is listed in the URL in the following format:

`serverid/vz123/type/reboot`

The complete url in this case will then become:

`https://api.glesys.com/server/stop/serverid/vz123/type/reboot`

Last, but not least, you need to supply your user name and 
password (API key) in the Auth tab.
        
Execute the api call by clicking the button with arrows next to the
URL field.

Tip: Save your request by going to File->Save Request in the menu. 
This way you can just open the saved request the next time you start
the application and wont have to fill our user name, API key,
Content-Type etc.