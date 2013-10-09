<h1>Notes</h1>
Page originally copied from [Derek Battams' java grabber](http://sdjson.googlecode.com) with his permission.

NOTE: As of 2013-02-21, the API is now in open beta. Any user with a valid Schedules Direct login may use the API. Developers may send email to mailto:grabber@schedulesdirect.org for assistance, but the [Developers Corner](http://forums.schedulesdirect.org/viewforum.php?f=8) should be your first stop.

This page describes API version 20130709.

As of 2012-12-30, the "baseurl" is "https://data2.schedulesdirect.org"

Requests are sent to the "$baseurl/handleRequest.php" page as JSON.

DateTime responses are in "Z" / UTC time. There are no Daylight Saving Time adjustments made in any DateTime values.

When a client wishes to obtain data from the server, it should first connect to "$baseurl/handleRequest.php" and provide login credentials.

<code>
{"request":{"password":"{sha1_hexpassword}","username":"user@example.com"},"object":"randhash","action":"get","api":20130512}
</code>

The password field is the sha1_hex hash of the user's password, resulting in a 40-character string being passed to the server. The hash must be sent in lowercase.

The server will respond with one of the following:

<code>
{"response":"OK","code":0,"randhash":"f43948ea193d3b3bad987d9443da4441"}
</code>

<code>
{"response":"INVALID_USER","code":4003,"serverID":"AWS-micro.1","message":"Invalid user.","datetime":"2013-10-09T04:46:55Z"}
</code>

<code>
{"response":"ACCOUNT_EXPIRED","code":4001,"serverID":"AWS-micro.1","message":"Account expired.","datetime":"2013-10-09T04:50:39Z"}
</code>

The "randhash" response must be passed to the server for all requests.

In the following examples, where you see the string "{randhash}", it is the literal randhash from the response, such as "f43948ea193d3b3bad987d9443da4441" from the example above. In a real request, the randhash will be a random value.

The server supports various commands.

A typical request will contain the following fields:
<table><tr><th>Field Name</th><th>Optional</th><th>Description</th><th>Notes</th></tr>
<tr>
<td>api</td>
<td>N</td>
<td>The current API version is 20130709 - if not provided, then the server will reject the request.</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>action</td>
<td>N</td>
<td>"get", "add", "delete", "update"</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>object</td>
<td>N</td>
<td>Valid "get" objects are: "status", "headends", "lineups", "programs", "schedules". Valid "add" objects are "headends". Valid "delete" objects are "headends", "message". Valid "update" objects are "metadata"</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>randhash</td>
<td>N</td>
<td>randhash obtained after logging in and providing proper credentials. Used to authenticate user requests.</td>
<td>A randhash is valid for 24 hours, unless a new valid randhash is generated.</td>
</tr>
</table>

A client process flow during initial configuration would be:
- Using a web browser, configure an account at the Schedules Direct website. Accept the Terms of Service, etc.

Using a grabber client:
- Obtain the randhash for this session.
- Obtain the current status.
- If the system status is "OFFLINE" then disconnect; all further processing will be rejected at the server. A client should not attempt to reconnect for 1 hour.
- Obtain the list of headends for the postal code.
- Allow the user to select which headends they want data for. Use the "add" function to add that headend to their account at Schedules Direct. A user may have 4 headends in their account, but this can be modified by sending a request through the Schedules Direct ticket service. You may perform 6 adds in a 24 hour period.
- Download the lineups for the headends. This will provide the user the mapping of channels, callsigns and station ids.
- Allow the user to select which stations they wish to receive data for.
- Send a request for the schedules for those station id's to the server.
- Process the schedules; each schedule for each station id will contain two weeks of data.
- Determine which program id's need to be downloaded. During an initial download, the client will have an empty cache of program id's / MD5 hashes, so the client will need to download all relevant program id's.

NOTE: the server has been successfully tested with over 30,000 program id requests, but the response may overload the client. You are strongly encouraged to chunk your requests to prevent your client from running out of memory. In addition, there is a 10 minute timeout on the server side. Requesting 30,000 program IDs over a 33.6Kbps modem will result in a failed download. You must ensure that the number of programs requested can be serviced within 10 minutes.

Once the client is in a steady state:
- Obtain the randhash for this session.
- Obtain the current status.
- If the system status is "OFFLINE" then disconnect; all further processing will be rejected at the server. A client should not attempt to reconnect for 1 hour.
- Check the status object and determine if any headends on the server have newer "modified" dates than the one that is on the client. If yes, download the updated lineup for that headend.
- If there are no changes to the headends, check the last data update in the status object. If the last data update on the server is the same as what the user has saved, then there are no updated schedules, and the client should disconnect.
- If the last update data is newer, then download the schedules for the station id's that the user has selected.
- Parse the schedule, determine if the md5 of the program for a particular timeslot has changed. If the program ID for a timeslot is the same, but the md5 has changed, this means that some sort of metadata for that program has been updated.
- Request the "delta" program id's as determined through the md5 values.

Requesting only station id's and program id's that the user is interested in will minimize the time and data required in each download.

Data updates occur six days a week, Monday through Saturday and are usually complete by 10:00 Central Standard Time.

Error Codes:

The system may respond to a request and send back an error code.

<style type="text/css">
.tg-left { text-align: left; } .tg-right { text-align: right; } .tg-center { text-align: center; }
.tg-bf { font-weight: bold; } .tg-it { font-style: italic; }
.tg-table-plain { border-collapse: collapse; border-spacing: 0; font-size: 100%; font: inherit; }
.tg-table-plain td { border: 1px #555 solid; padding: 10px; vertical-align: top; }
</style>
<table class="tg-table-plain">
  <tr>
    <th>Response</th>
    <th>Internal Code</th>
    <th>Error</th>
  </tr>
  <tr class="tg-even">
    <td>OK</td>
    <td>0</td>
    <td></td>
  </tr>
  <tr>
    <td>INVALID_JSON</td>
    <td>1001</td>
    <td>JSON decode error</td>
  </tr>
  <tr class="tg-even">
    <td>API_VERSION_MISSING</td>
    <td>1002</td>
    <td>No API sent</td>
  </tr>
  <tr>
    <td>INVALID_API_VERSION</td>
    <td>1003</td>
    <td>Wrong API</td>
  </tr>
  <tr class="tg-even">
    <td>HASH_MISSING</td>
    <td>1004</td>
    <td>randhash wasn't sent</td>
  </tr>
  <tr>
    <td>UNSUPPORTED_COMMAND</td>
    <td>2000</td>
    <td>Unsupported action</td>
  </tr>
  <tr class="tg-even">
    <td>REQUIRED_ACTION_MISSING</td>
    <td>2001</td>
    <td>No action</td>
  </tr>
  <tr>
    <td>REQUIRED_OBJECT_MISSING</td>
    <td>2002</td>
    <td>No object</td>
  </tr>
  <tr class="tg-even">
    <td>REQUIRED_PARAMETER_INVALID</td>
    <td>2003</td>
    <td>Returned error text will contain specific information</td>
  </tr>
  <tr>
    <td>DUPLICATE_HEADEND</td>
    <td>2100</td>
    <td>Adding a headend which is already in account</td>
  </tr>
  <tr class="tg-even">
    <td>INVALID_HEADEND</td>
    <td>2101</td>
    <td>Requested a headend which isn't in the system</td>
  </tr>
  <tr>
    <td>INVALID_HEADEND_DELETE</td>
    <td>2102</td>
    <td>Deleting a headend not in account</td>
  </tr>
  <tr class="tg-even">
    <td>SERVICE_OFFLINE</td>
    <td>3000</td>
    <td>Service offline for maintenance</td>
  </tr>
  <tr>
    <td>ACCOUNT_EXPIRED</td>
    <td>4001</td>
    <td>Account Expired</td>
  </tr>
  <tr class="tg-even">
    <td>INVALID_HASH</td>
    <td>4002</td>
    <td>Wrong hash</td>
  </tr>
  <tr>
    <td>INVALID_USER</td>
    <td>4003</td>
    <td>User account doesn't exist</td>
  </tr>
  <tr class="tg-even">
    <td>ACCOUNT_LOCKOUT</td>
    <td>4004</td>
    <td>To many failed attempts to login</td>
  </tr>
  <tr>
    <td>MAX_HEADEND_CHANGES_REACHED</td>
    <td>4100</td>
    <td>Max changes for lineup</td>
  </tr>
  <tr class="tg-even">
    <td>MAX_HEADENDS</td>
    <td>4101</td>
    <td>Max headends in account reached</td>
  </tr>
  <tr>
    <td>NO_HEADENDS</td>
    <td>4102</td>
    <td>User doesn't have headends in account</td>
  </tr>
  <tr class="tg-even">
    <td>HCF</td>
    <td>9999</td>
    <td>Unknown error</td>
  </tr>
</table>

<h1>GET</h1>
<h2>status</h2>

Send:

<code>
{"randhash":"f43948ea193d3b3bad987d9443da4441","object":"status","action":"get","api":20130709}
</code>

The response from the server:

{
    "account": {
        "expires": "2013-06-28T05:16:29Z",
        "messages": [
            {
                "msgID": "1234567890123456789012",
                "date": "2013-02-21T20:42:09Z",
                "message": "This is a test of the message function."
            }
        ],
        "maxHeadends": 9999,
        "nextSuggestedConnectTime": "2013-02-25T09:57:46Z"
    },
    "headend": [
        {
            "ID": "4DTV",
            "modified": "2013-02-19T18:45:31Z"
        },
        {
            "ID": "AFN",
            "modified": "2013-02-19T18:45:03Z"
        },
        {
            "ID": "C-BAND",
            "modified": "2013-02-19T18:44:42Z"
        },
        {
            "ID": "DISH561",
            "modified": "2013-02-19T18:45:38Z"
        },
        {
            "ID": "DITV561",
            "modified": "2013-02-19T18:45:38Z"
        },
        {
            "ID": "DITV602",
            "modified": "2013-02-19T18:45:38Z"
        },
        {
            "ID": "FAVE",
            "modified": "2013-02-19T18:45:37Z"
        },
        {
            "ID": "FTA",
            "modified": "2013-02-19T19:22:54Z"
        },
        {
            "ID": "IL57303",
            "modified": "2013-02-19T18:45:38Z"
        },
        {
            "ID": "NY55858",
            "modified": "2013-02-19T18:45:38Z"
        },
        {
            "ID": "NY65256",
            "modified": "2013-02-19T18:45:38Z"
        },
        {
            "ID": "PC:60030",
            "modified": "2013-02-19T18:55:02Z"
        },
        {
            "ID": "PC:K1K0R3",
            "modified": "2013-02-19T18:57:27Z"
        }
    ],
    "lastDataUpdate": "2013-02-19T20:03:33Z",
    "lastMetaDataUpdate": "2013-02-23T06:29:22Z",
    "notifications": [
        {
            "msgID": "82879dda4f97981b154fb0",
            "date": "2013-02-25T04:24:59Z",
            "message": "2013-02-22: New data temporarily paused while import routine re-written."
        }
    ],
    "systemStatus": [
        {
            "date": "2012-12-17T16:24:47Z",
            "status": "Online",
            "details": "All servers running normally."
        }
    ],
    "response": "OK",
    "code": 200,
    "serverID": "AWS-micro.1"
}

The status response contains the following information:
* "account" - specific details about the account. "expires" is the "Z" date when the account will expire.
* "messages" will be a string array with any specific messages for _this_ user. 
* "maxHeadends" - the maximum number of lineups headends for this user. A standard user account will have a maximum of 4 headends.
* "nextSuggestedConnectTime" - the "Z" time when the client should next connect to check for data. Used to load balance access to the servers. "Prime time" hours in the United States are blocked out; you should not see a suggested connection time that falls between 6PM Eastern Time and 11PM Pacific time.
* "headend" - information about the headends this user has configured. "ID" is the headend designation. The "modified" field indicates the last update. This field may be used by a client to determine whether it should download a new copy of the lineup so that the local copy reflects any channel moves / adds / changes from the provider.
* "lastDataUpdate" / "lastMetaDataUpdate" - This field indicates when the last data update was made to the database. The client should cache this field. If the locally cached last data update is the same as the server date, then there is no new information and the client should disconnect. If the "lastMetaDataUpdate" date is the same as locally cached, then there are no metadata changes for any programs.
* "notifications" - String array of global notifications, including system downtime and system status.
* "systemStatus" - contains an array of last updated system status. The "date" field is the "as-of".
* "response" and "code" - indicates whether the request was valid. The client should look for response codes.
* "serverID" - the backend server which processed the request. Used for troubleshooting.

<h2>headends</h2>
Send:

<code>
{"randhash":"2c7b081e291651dac615cd38df6eca40","request":{"country":"US","postalcode":"PC:11358"},"object":"headends","action":"get","api":20130709}
</code>

The response from the server:

{"response":"OK","code":0,"serverID":"AWS-micro.1","datetime":"2013-10-09T04:50:50Z","data":[{"headend":"FTA","name":"Free-to-air satellite","location":"Global"},{"headend":"4DTV","name":"4DTV","location":"USA"},{"headend":"AFN","name":"AFN Satellite","location":"USA"},{"headend":"C-BAND","name":"C-Band","location":"USA"},{"headend":"DITV","name":"DIRECTV","location":"USA"},{"headend":"ECHOST","name":"Dish Network","location":"USA"},{"headend":"FAVE","name":"FAVE","location":"USA"},{"headend":"GLOBCST","name":"Globecast World TV","location":"USA"},{"headend":"GLOBETV","name":"MyGlobeTV","location":"USA"},{"headend":"SKYANGL","name":"Sky Angel Faith TV","location":"USA"},{"headend":"RELAYTV","name":"RELAYTV","location":"USA"},{"headend":"DISH501","name":"DISH New York","location":"New York"},{"headend":"DITV501","name":"DIRECTV New York","location":"New York"},{"headend":"NY54362","name":"Time Warner Cable","location":"Brooklyn"},{"headend":"NY55858","name":"Time Warner Cable","location":"Jamaica"},{"headend":"NY65256","name":"Verizon Fios New York Plus","location":"New York"},{"headend":"NY67791","name":"Verizon Fios Queens","location":"Fresh Meadows"},{"headend":"PC:11358","name":"Antenna","location":"Over-the-air"}]}

The "data" field provides the headend ID and name for the headends that are valid for a location.

If the randhash is included in the request, the server will reply with only the headends that the user has configured:

Send:

<code>
{"randhash":"{randhash}","object":"headends","action":"get","api":20130512}
</code>

The response from the server:

{"response":"OK","code":200,"datetime":"2012-12-17T20:16:24Z","data":[{"headend":"0005995","Name":"Shaw
Direct","Location":"Canada (East)
Classic"},{"headend":"DISH561","Name":"DISH
Jacksonville","Location":"Jacksonville"},{"headend":"DITV561","Name":"DIRECTV
Jacksonville","Location":"Jacksonville"},{"headend":"IL57303","Name":"Comcast
Lake Forest\/Waukegan","Location":"Lake Forest"}]}

<h2>lineups</h2>
Provides the mapping of channels for a particular headend. Once initial configuration has been completed, unless the "modified" date in the status request indicates that there has been a change, the client does not need to re-download the lineup.

Send:

<code>
{"randhash":"{randhash}","object":"lineups","action":"get","api":20130512,"request":["IL57303","ECHOST"]}
</code>

The response from the server:

The server sends you a zip file. Each lineup is a separate file in the zip container.

The file will be named {headendID}.json.zip

<h3>Cable</h3>
The entry will look like:

{"name":"Comcast Lake Forest\/Waukegan","location":"Lake Forest","deviceTypes":["X","Analog"],"X":{"map":[{"stationID":74348,"channel":"001"},{"stationID":11299,"channel":"002"}
...
,{"stationID":58912,"channel":"962"},{"stationID":58911,"channel":"963"}]},"Analog":{"map":[{"stationID":11299,
"channel":"002"},{"stationID":11848,"channel":"004"},{"stationID":11670,"channel":"005"}
...
},{"stationID":16715,"channel":"099"}]},"stationID":[{"name":"AMC","callsign":"AMC","affiliate":"Satellite","broadcaster":{"city":"Jericho","state":"NY","zipcode":"1
1753","country":"United States"},"language":"English","stationID":10021},{"name":"A & E Network","callsign":"AETV","affiliate":"Satellite","broadcaster":{"city":"New York","state":"NY","zipcode":"10017","country":"United States"},"language":"English","stationID":10035}
...
,{"name":"beIN Sport En Espanol","callsign":"BEIN2","affiliate":"Satellite","broadcaster":{"city":"Unknown","state":"","zipcode":"00000","country":"Unknown"},"language":"Spanish","stationID":76943}],"metadata":[{"device":"X","modified":"2012-12-11T22:46:03Z"},{"device":"Analog","modified":"2012-12-11T22:02:21Z"}],"QAM":{"map":[{"virtualChannel":"NULL","channel":"950","qamType":"QAM256","qamFreq":103750000,"qamProgram":201,"stationID":0},{"virtualChannel":"NULL","channel":"951","qamType":"QAM256","qamFreq":103750000,"qamProgram":202,"stationID":0}

The lineup file provides specific information about this particular lineup. The major categories are:

* "name" - The name of the headend.
* "location" - the geolocation of the headend as defined by the provider.
* "devicetypes" - On this headend, what kinds of devices are present? For a cable lineup, "Analog" is any signals which can be received without a set-top-box. "X" is the standard digital cable lineup. If a provider is transitioning from one channel lineup to another, there may be others, such as "L", "R", "D", etc. Each of these are typically used as a "Rebuild" lineup; the provider often can not "flash cut" all subscribers at once, so a phased approach is typically used.
* {devicetypename} -> "map". The correlation of stationID to channel number for this particular device.
* stationID - metadata about a particular provider. In a cable lineup, the "broadcaster" data is used to provide information about the source, which may not be local. The "language" field indicates the primary language used for programs on this station.
* "metadata" - Information about each {devicetype}; provides a "last modified" field indicating when the last channel move / add / change was performed to this device.
* QAM - if available, will provide a mapping of QAM tuning information for cable TV. As of 2013-01-13, WORK IN PROGRESS.

<h3>Free-to-air satellite lineup</h3>

Because free-to-air has a number of parameters that don't map exactly into the cable and over-the-air format, it will look like this:

{"name":"Free-to-air satellite","location":"Global","satellites":[{"name":"AMC-1","location":"103.0 W"},{"name":"AMC-10","location":"135.0 W"}, ... {"name":"Simon Bolivar","location":"78.0 W"}]

The "satellites" object will be an array of name and location strings, indicating which satellites are described in the response.

"AMC-1":[{"frequency":3840000,"polarization":"h","symbolrate":26681000,"fec":"3\/4","videoPid":"0100","apidAnalog":"0101","stationID":18774},{"frequency":3840000,"polarization":"h","symbolrate":26681000,"fec":"3\/4","videoPid":"0200","apidAnalog":"0201","stationID":29117},{"frequency":3840000,"polarization":"h","symbolrate":26681000,"fec":"3\/4","videoPid":"0300","apidAnalog":"0301","stationID":21596}, ... ,{"frequency":4195000,"polarization":"v","symbolrate":2900000,"fec":"1\/2","videoPid":"1110","apidAnalog":"1211","apidDigital":"1212","stationID":15223}],"AMC-10":[{"frequency":3723000,"polarization":"h","symbolrate":1559000,"fec":"3\/4","videoPid":"0257","apidAnalog":"0258"},{"frequency":3820000,"polarization":"h","symbolrate":29270000,"fec":"3\/4","videoPid":"1260","apidDigital":"1220","stationID":14755},

Next will be a number of entries for each satellite, describing the services available on each.

* "frequency" - kHz.
* "polarization" - l, r, c, h, v. "left", "right", "circular", "horizontal", "vertical".
* "symbolrate"
* "fec" - Forward Error Correction.
* "videoPid"
* "apidAnalog" and "apidDigital".
* stationID

If a value is not provided, then the client should assume that it is false / null / unknown.

After all of the satellite content on the transponders has been defined, the file will contain the stationID definitions:

"stationID":[{"name":"KUSMDT (KUSM-DT)","callsign":"KUSMDT","affiliate":"PBS Affiliate","broadcaster":{"city":"Bozeman","state":"MT","zipcode":"59717","country":"United States"},"stationID":43025},{"name":"KETADT (KETA-DT)","callsign":"KETADT","affiliate":"PBS Affiliate","broadcaster":{"city":"Oklahoma City","state":"OK","zipcode":"73111","country":"United States"},"stationID":43184}, ... {"name":"Abu Dhabi TV","callsign":"ABUDHAB","affiliate":"Satellite","broadcaster":{"city":"Abu Dhabi","state":"","zipcode":"00000","country":"United Arab Emi"},"stationID":49606}]

This will allow the client to correlate the transponder information with the name of the provider to determine what needs to be requested from the server.

The final part of the file will contain:

"metadata":[{"device":"FTA","modified":"2013-01-18T19:55:36Z"}]}

NOTE: If you are a free-to-air user / developer, and the information in the FTA.json.txt file is either incomplete, or _too_ complete, please contact mailto:grabber@schedulesdirect.org so that the format of the FTA lineup can be modified.

<h3>Antenna / Over-the-air lineup</h3>

Requesting an Over-the-air lineup will result in a file called PC_{postalcode}.json.zip being sent.

{"deviceTypes":["Antenna"],"name":"Antenna","location":"Over-the-air","Antenna":{"map":[{"stationID":19633,"channel":"10.1"},{"stationID":20361,"channel":"32.1"},{"stationID":20452,"channel":"5.1"},{"stationID":20454,"channel":"2.1"},{"stationID":36111,"channel":"11.2"},{"stationID":42635,"channel":"66.1"},{"stationID":45702,"channel":"48"} ... ,{"stationID":74567,"channel":"44.3"}]},

The "map" will correlate a stationID with the channel number; digital ATSC stations will be in "atscMajor.atscMinor" format; an analog station will have only the channel number, as in the {"stationID":45702,"channel":"48"} example.

The file will contain a stationID object:

,"stationID":[{"name":"WMVSDT (WMVS-DT)","callsign":"WMVSDT","affiliate":"PBS Affiliate","broadcaster":{"city":"Milwaukee","state":"WI","zipcode":"53233","country":"United States"},"stationID":19633,"uhfVhf":8,"atscMajor":10,"atscMinor":1}

Which provides frequency information for tuning in the "uhfVhf" field, the ATSC major and minor, and broadcaster metadata.

An analog station will have the following:

{"name":"WMEUCA (WMEU-CA)","callsign":"WMEUCA","affiliate":"Low Power","broadcaster":{"city":"Chicago","state":"IL","zipcode":"60661","country":"United States"},"stationID":45702,"uhfVhf":48,"atscMajor":0,"atscMinor":0}

The atscMajor and Minor being "0" indicate that this is an analog-only station.

<h2>schedules</h2>

Provides the schedules for requested station id's for the next two weeks.

Send:

<code>
{"randhash":"{randhash}","object":"schedules","action":"get","api":20130512,"request":["10090","21249"]}
</code>

In the above example, the client has requested the schedules for two stationIDs - 10090 and 21249. The server has been tested with thousands of stationIDs in a single request, but you are encouraged to chunk your requests if the client is not able to handle it because of network or CPU/memory considerations.

The client should determine the minimum unique number of stationIDs which it needs to request. For example, if a user has an over-the-air lineup and a cable lineup in their account, then there will be an overlap between those two lineups, because most if not all over-the-air stations will be present in the local cable lineup.

The response from the server:

The server sends you a zip file. Each schedule is a separate file in the zip container.
Any zip files received from the server will now include a file called "serverID.txt" indicating which backend server assembled the file.

A schedule file will be named sched_{stationID}.json.txt

Requesting a stationID which is not in any of the user's configured headends will result in a file which contains:

{"response":"ERROR","code":404,"serverID":"AWS-micro.1","message":"This stationID is not in any of your headends.","datetime":"2013-01-09T06:50:34Z"}

A valid schedule file will look like:

{"programID":"EP000044440691","md5":"orJ/LbyODX/+HOuKNAQ4YQ","airDateTime":"2013-01-19T11:30:00Z","duration":1800,"cc":true,"stereo":true,"tvRating":"
TVG","netSyndicationSource":"SYND","netSyndicationType":"Off Network"},{"programID":"EP016306630015","md5":"AH0tyG/GCz+5m30pTmCrag","airDateTime":"2013-01-19T12:00:00Z"
,"duration":7200,"cc":true,"stereo":true,"netSyndicationSource":"CBS","netSyndicationType":"Broadcast Network"},{"programID":"SH016033340000","md5":"7U02L4FaGxuMC8/rj/B
g8w","airDateTime":"2013-01-19T14:00:00Z","duration":3600,"new":true}

The client should parse the schedule file for each stationID in the .zip file and determine which programs need to be downloaded. If the client has already cached a programID from a previous download and the MD5 of the local programID is the same as what is on the server, then the client does not need to re-download the program.

For certain stationIDs, where there is static or near-static content it is possible that each airDateTime "slot" all point to the same programID.

Consult the table later in this document for a description of the various fields in the schedule.

<h2>programs</h2>

Once the client has downloaded the schedule and determined which programs it needs to update locally, either because it has not already cached that program, or the MD5 hash of the program has changed (indicating that metadata about the program has changed) the client should make the following request:

Send:

<code>
{"randhash":"{randhash}","object":"programs","action":"get","api":20130512,"request":["EP000000060008","EP000000060015", etc]}
</code>

NOTE: The server has been tested with over 30,000 programID requests as a single transaction. This may overload the client, so you are encouraged to chunk your requests if necessary.

The client should only request the minimum number of programs required. A program which is being shown on multiple stationIDs will have the same programID and only needs to be downloaded once.

The response from the server:

The server sends you a zip file. Each program id is a separate file in the zip container.
Any zip files received from the server will now include a file called "serverID.txt" indicating which backend server assembled the file.

Each individual file will be named {programID}.json.txt

The file will contain information like this:

{"castAndCrew":["Actor:Gorden Kaye","Actor:Carmen Silvera","Actor:Rose Hill","Actor:Vicki Michelle","Actor:Kirsten Cooke"],"seriesDescription":"A cafe owner attempts to repatriate escapees during World War II.","titles":{"title40":"'Allo 'Allo!","title120":"'Allo 'Allo!","title10":"'Allo!","title20":"'Allo 'Allo!","title70":"'Allo 'Allo!"},"genres":["Sitcom"],"originalAirDate":"1987-12-05","descriptions":{"description60":"Von Klink arrests Flick; the men hide batteries in sausages.","descriptionLanguage":"English","alternateDescription255":"Flick is placed under arrest; everyone searches for missing submarine batteries.","alternateDescription100":"Flick is placed under arrest; everyone searches for missing submarine batteries.","description100":"Flick is placed under arrest; everyone searches for missing submarine batteries.","description255":"Flick is placed under arrest; everyone searches for missing submarine batteries.","description40":"Batteries in sausages."},"showType":"Series","metadata":[{"dataSource":"thetvdb","episode":"5","seriesID":"73940","season":"4"}],"programID":"EP000000060020","syndicatedEpisodeNumber":"405","alternateSyndicatedEpisodeNumber":"27","sourceType":"Syndicated","colorCode":"Color","md5":"b+dPVPEDsECNil0kXrCzaA","episodeTitle150":"The Sausages in the Trousers"}

Note that a program object does not contain information such as "HDTV" - that is contained in the schedule object, because the same program may be shown in high definition on one particular stationID, but transcoded by the provider into standard definition on another stationID.

Any field names which contain a number indicate the max length of that field and may be used by the client to truncate various fields when being displayed on devices with limited screen space.

The "metadata" field is used as an alternate data source to the "syndicatedEpisodeNumber" and "alternateSyndicatedEpisodeNumber" fields in the data. Those values are provided by the production company for the program, and may or may not correlate to typical season / episode values which most users are accustomed to.

NOTE: As of 2013-02-21, the metadata field will be removed in the next API; clients will need to run the "get"->"metadata" function to download metadata.

NOTE: As of API 20130709, the "get"->"metadata" function will be deprecated; metadata will be located within the program object.

<h2>metadata</h2>

Send:
{"randhash":"60610a5d8d41de88450a4196a0f7b9dd","object":"metadata","action":"get","api":20130512}

The response from the server:

{"response":"OK","code":200,"serverID":"AWS-micro.1","message":"file available at URL.","filename":"1361807245.metadata.json.txt.zip","URL":"https:\/\/s3.amazonaws.com\/schedulesdirect\/8f09d0c474199449ca2397fdb30b0d5c.zip","datetime":"2013-02-25T16:23:07Z"}

The client should follow the URL link to the file and save it locally with the suggested filename.

Each program id that has metadata on the Schedules Direct server will be included in the file. The metadata file is generated once per day, and the time that the metadata file was generated is located in the status object.

The .zip file will contain a metadata file; inside the file will be entries that look like this:

{"programID":"EP000000060001","data":[{"season":"1","episode":"1","datasource":"thetvdb"}]}
{"programID":"EP000000060007","data":[{"season":"3","episode":"1","datasource":"thetvdb"}]}

<h1>add</h1>
<h2>headends</h2>
Send:

<code>
{"randhash":"{randhash","object":"headends","action":"add","api":20130512,"request":"ECHOST"}
</code>

The response from the server:

<code>
{"response":"OK","code":200,"serverID":"AWS-micro.1","message":"Added
headend.","changesRemaining":3,"datetime":"2013-01-17T17:45:01Z"}
</code>

or

<code>
{"response":"ERROR","code":401,"message":"Exceeded number of headends for this account.","datetime":"2012-12-18T20:16:05Z"}
</code>

<h1>delete</h1>
<h2>headends</h2>

Send:

<code>
{"randhash":"{randhash}","object":"headends","action":"delete","api":20130512,"request":"ECHOST"}
</code>

The response from the server:

<code>
{"response":"OK","code":200,"serverID":"AWS-micro.1","message":"Deleted
headend.","changesRemaining":3,"datetime":"2013-01-17T17:45:06Z"}
</code>

<h2>message</h2>

Send:

<code>
{"request":["82879dda4f97981b154fb0"],"randhash":"becc0c226b1c261246d4a5871eba7f3c","object":"message","action":"delete","api":20130512}
</code>

The response from the server:

<code>
{"response":"OK","code":200,"serverID":"AWS-micro.1","message":"Deleted message.","datetime":"2013-02-25T05:08:55Z"}
</code>

<h1>update</h1>
<h2>password</h2>

<bf>NOTE</bf>: As of 2013-02-05 this function is temporarily disabled. If you wish to change passwords, you must do it at the Schedules Direct website.

Send:

<code>
{"request":{"newpassword":"{sha1_hex of new password}"},"randhash":"fed8ac3d1d14cf3b2e8948393c9f0b73","object":"password","action":"update","api":20130512}
</code>

The response from the server:
<code>
{"response":"OK","code":200,"serverID":"AWS-micro.1","message":"Password updated.","datetime":"2013-01-08T00:10:34Z"}
</code>

The new password field must be passed as the sha1_hex of the user's password.

<h2>metadata</h2>

The update -> metadata request is used when the provided metadata for a program is incorrect.

The relevant fields in the request:
* "programID" - what program are we talking about?
* "current" - what is the current seriesID. If "0", that means that the program _should_ have a seriesID, but doesn't.
* "suggested" - if set to anything other than "0", that means that the program should be changed to "this" value. If suggested is set to "0", that means that the seriesID as presented is totally wrong, and there is no replacement.
* "seriesid". What is the thing that needs to be changed? At this time, "seriesid" is the only thing that is being looked at.
* "source" - what is the source. At this time, "thetvdb" is the only thing being looked at. In the future this may be other things, like URLs.
* "comment" - Up to 1024 characters. Text comment to the reviewer in case additional information is required.

Send:
<code>
{"request":{"source":"thetvdb","comment":"Please update as soon as possible.","suggested":"71256","current":"0","programID":"EP002930532006","field":"seriesid"},"randhash":"f0bb3abd4145942b76b316c5d654047e","object":"metadata","action":"update","api":20130512}
</code>

Response from server:

<code>
{"response":"OK","code":200,"serverID":"AWS-micro.1","message":"Stored change request.","datetime":"2013-01-08T00:17:01Z"}
</code>


The following tables will provide additional information about the various responses from the server. As of 2012-12-31 they are being edited and are in a state of flux.

<table><tr><th>Field Name</th><th>Optional</th><th>Description</th><th>Notes</th></tr>
<tr>
	<td>Location</td>
	<td>N</td>
	<td>The headend's geographical location</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>Name</td>
	<td>N</td>
	<td>The headend's name</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>headend</td>
	<td>N</td>
	<td>The unique id for the headend</td>
	<td>&nbsp;</td>
</tr>
</table>
<h1>Metadata</h1>
<h4>This data is obtained via URL: <code>get/lineup/&lt;id&gt;</code>; response is GZIP encoded!</h4>
<table><tr><th>Field Name</th><th>Optional</th><th>Description</th><th>Notes</th></tr>
<tr>
	<td>device</td>
	<td>N</td>
	<td>The name/id of a specific device of a headend</td>
	<td>The value here is contained in the DeviceTypes array of a lineup</td>
</tr>
<tr>
	<td>modified</td>
	<td>N</td>
	<td>The date this device was last modified upstream</td>
	<td>The lineup URL for this device will not have changed since this date; caching possibility</td>
</tr>
</table>
<h1>Lineup</h1>

Retrieving a lineup will provide a file which contains the following objects:

baselevel:

name: String containing the name of the headend.

location: String containing the geo location of the headend.

deviceTypes: array of strings containing the device designations. Possible values are "Analog" (for a cable lineup, these are the stations which can be tuned without a set top box) and others such as "D", "L", "R", "X". "X" is the typical "set-top-box" lineup / "Digital". If a provider is going to implement a lineup change and can not get all subscribers cut over at once, then they may create a "Rebuild" lineup, and that would then receive a new letter designation.

"metadata": a container which holds a key "modified" with a value which specifies when the last update occurred.

Example:
"metadata":[{"device":"X","modified":"2012-12-11T22:46:03Z"},{"device":"Analog","modified":"2012-12-11T22:02:21Z"}]

This information may be used by a client to determine if it should refresh the local copy of a lineup.

"{deviceType}" - provides a container for an object called "map". The map object is an array containing key/value pairs to correlate a stationID and a channel. Example:

"X":{"map":[{"stationID":74348,"channel":"001"},{"stationID":11299,"channel":"002"}]}

deviceType "X" contains a map with two channels. stationID is an integer value. Channel 001 is a string (which can be numerified by the client; string values are used to accommodate satellite channels.)

stationID: a container containing an array of strings which correlates broadcaster metadata to a stationID. A stationID is only specified once, even if the station appears multiple times in the lineup.

Example:

"stationID":[{"name":"AMC","callsign":"AMC","affiliate":"Satellite","broadcaster":{"city":"Jericho","state":"NY","zipcode":"11753","country":"United States"},"stationID":10021}]

stationID 10021 has a name of "AMC", a callsign of "AMC". "broadcaster" contains key/value pairs providing information about this specific broadcaster and where their corporate offices are located.

"QAM": a container holding a map object. The "map" object is an array of key/value pairs.

Example:

"QAM":{"map":[{"virtualChannel":"NULL","channel":"950","qamType":"QAM256","qamFreq":103750000,"qamProgram":201,"stationID":0}

NOTE: Not all lineups will have a QAM object.
NOTE: As of 2013-01-15, QAM is still being revised to include the fields which are currently shown as "0".

<table><tr><th>Field Name</th><th>Optional</th><th>Description</th><th>Notes</th></tr>
<tr>
	<td>DeviceTypes</td>
	<td>N</td>
	<td>An array of device names contained in this headend's lineup. Example values would be Analog, D, F, L, X, etc. "Analog" would be the list of channels which can be accessed without a set-top-box, "X" is typically a Digital Set Top Box lineup, the others are various Rebuild/Overlay lineups if a provider is not able to flash cut all subscribers to a new headend.</td>
	<td>Values here can be used as keys to the channel maps, when necessary (i.e. cable/sat headends)</td>
</tr>
<tr>
	<td>StationID</td>
	<td>N</td>
	<td>An array of Station objects, each representing a channel available on this headend</td>
	<td>A Station object will appear in each headend to which it belongs, but should only be downloaded once and then shared amongst each headend that needs it</td>
</tr>
<tr>
	<td>X</td>
	<td>Y</td>
	<td>A key found in DeviceTypes; this is an object containing various useful info, such as the channel mappings for a headend; typically only found for cable/sat headends and not for OTA; **The actual name of this field will differ based on the keys found in DeviceTypes**For Free-to-air satellite listings, it will contain a list of satellite names.</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>location</td>
	<td>Y</td>
	<td>The lineup's location (i.e. city)</td>
	<td>Not provided for OTA lineups. For free-to-air satellite, contains the location of the satellite, such as "125.0 W"</td>
</tr>
<tr>
	<td>metadata</td>
	<td>N</td>
	<td>An array of objects where each object is a description of specific device in the headend</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>name</td>
	<td>Y</td>
	<td>The name of the lineup</td>
	<td>Not provided for OTA lineups</td>
</tr>
</table>
<h1>Station</h1>

<table><tr><th>Field Name</th><th>Optional</th><th>Description</th><th>Notes</th></tr>
<tr>
	<td>affiliate</td>
	<td>N</td>
	<td>A station's parent affiliate</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>atsc_major</td>
	<td>Y</td>
	<td>The ATSC major number for OTA tuning of this station. An analog-only station will have atsc_major and atsc_minor as "0"</td>
	<td>Only provided for OTA channels; absent for others (i.e. cable only/pay channels)</td>
</tr>
<tr>
	<td>atsc_minor</td>
	<td>Y</td>
	<td>The ATSC minor number for OTA tuning of this station at the headend's location</td>
	<td>Only provided for OTA channels; absent for others</td>
</tr>
<tr>
	<td>broadcaster-city</td>
	<td>N</td>
	<td>The city this station broadcasts from</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>broadcaster-country</td>
	<td>N</td>
	<td>The country this station broadcast's from</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>broadcaster-state</td>
	<td>N</td>
	<td>The state/province this station broadcasts from</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>broadcaster-zipcode</td>
	<td>N</td>
	<td>The zip/postal code of the station's broadcast location</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>callsign</td>
	<td>N</td>
	<td>The station's uniquely assigned callsign</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>name</td>
	<td>N</td>
	<td>The station's full name</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>qam_frequency</td>
	<td>Y</td>
	<td>&nbsp;</td>
	<td>"559750000"</td>
</tr>
<tr>
	<td>qam_modulation</td>
	<td>Y</td>
	<td>Modulation type</td>
	<td>"QAM256"</td>
</tr>
<tr>
	<td>qam_program</td>
	<td>Y</td>
	<td>Used to select a particular stream.</td>
	<td>"23"</td>
</tr>
<tr>
	<td>qam_virtualchannel</td>
	<td>Y</td>
	<td>What the station display's to users.</td>
	<td>"2.1"</td>
</tr>
<tr>
	<td>stationid</td>
	<td>N</td>
	<td>The station's unique (listings) id; i.e. data direct unique id</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>uhf_vhf</td>
	<td>Y</td>
	<td>The station's physical UHF/VHF channel number</td>
	<td>Only present for stations who broadcast OTA</td>
</tr>
</table>

<h1>Schedule</h1>

Fields are only included if they are relevant. Any fields not in the resulting file should be assumed to be boolean "false".

<table><tr><th>Field Name</th><th>Optional</th><th>Description</th><th>Notes</th></tr>
<tr>
	<td>3d</td>
	<td>N</td>
	<td>Is this airing in 3D?</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>air_datetime</td>
	<td>N</td>
	<td>ISO-8601 formatted GMT start time and date.</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>cable_in_the_classroom</td>
	<td>N</td>
	<td>Is this airing available on CitC?</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>cc</td>
	<td>N</td>
	<td>Is this airing closed captioned?</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>datatype</td>
	<td>N</td>
	<td>Type of object; always 'schedule'</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>dialog_rating</td>
	<td>N</td>
	<td>Does this airing contain strong dialog?</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>dolby</td>
	<td>N</td>
	<td>Type of HD sound for this airing.</td>
	<td> "Dolby", "DD" - Dolby Digital, "DD5.1" - Dolby Digital 5.1, "DSS" - Dolby Surround</td>
</tr>
<tr>
	<td>dubbed</td>
	<td>N</td>
	<td>Is the program dubbed?</td>
	<td>&nbsp;</td>
</tr><tr>
	<td>dubbed_language</td>
	<td>N</td>
	<td>&nbsp;</td>
	<td>Example: "Spanish"</td>
</tr>
<tr>
	<td>duration</td>
	<td>N</td>
	<td>The length of this airing, in seconds; currently encoded as a string</td>
	<td>End time must be calculated: start + duration = end_time</td>
</tr>
<tr>
	<td>dvs</td>
	<td>N</td>
	<td>Does this airing provide descriptive video?</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>educational</td>
	<td>N</td>
	<td>Broadcaster designated program as Educational / Informative</td>
	<td></td>
</tr>
<tr>
	<td>enhanced</td>
	<td>N</td>
	<td>&nbsp;</td>
	<td></td>
</tr>
<tr>
	<td>fv_rating</td>
	<td>N</td>
	<td>Does this airing contain fantasy violence?</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>hdtv</td>
	<td>N</td>
	<td>Is this airing in HD?</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>joined_in_progress</td>
	<td>N</td>
	<td>Was this airing joined in progress?</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>lang_rating</td>
	<td>N</td>
	<td>Does this airing contain suggestive language?</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>left_in_progress</td>
	<td>N</td>
	<td>Will this airing be left in progress?</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>letterbox</td>
	<td>N</td>
	<td>Is this airing letterboxed?</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>live_tape_delay</td>
	<td>N</td>
	<td>Is this airing live or on a tape delay?</td>
	<td>Empty string for none or one of 'Live|Tape|Delay'</td>
</tr>
<tr>
	<td>net_syn_source</td>
	<td>N</td>
	<td>Originating Source</td>
	<td>Example: FOX</td>
</tr>
<tr>
	<td>net_syn_type</td>
	<td>N</td>
	<td>Broadcast Network, First Run Syndication, Off Network</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>new</td>
	<td>N</td>
	<td>Is this airing new?</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>num_parts</td>
	<td>N</td>
	<td>Total number of parts; currently encoded as string</td>
	<td>Will be 0 if not necessary for any given airing</td>
</tr>
<tr>
	<td>part_num</td>
	<td>N</td>
	<td>Which part number is this? encoded as a string</td>
	<td>Will be 0 if not necessary for any given airing</td>
</tr>
<tr>
	<td>premiere_finale</td>
	<td>N</td>
	<td>Is this airing a premiere or finale?</td>
	<td>Empty string if neither else one of Premiere|Season Premiere|Season Finale|Series Premiere|Series Finale</td>
</tr>
<tr>
	<td>prog_id</td>
	<td>N</td>
	<td>Unique id to obtain program object for this airing</td>
	<td>EP*, SP*, SH*, MV*</td>
</tr>
<tr>
	<td>sap</td>
	<td>Y</td>
	<td>Is SAP available for this airing?</td>
	<td>Only present if there is SAP available</td>
</tr>
<tr>
	<td>sap_language</td>
	<td>Y</td>
	<td>Which alternate language is available?</td>
	<td>Example: "Spanish"</td>
</tr>
<tr>
	<td>sex_rating</td>
	<td>N</td>
	<td>Does airing contain sexually suggestive content?</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>stereo</td>
	<td>N</td>
	<td>Is this airing in stereo sound?</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>subject_to_blackout</td>
	<td>N</td>
	<td>Is this airing subject to blackout?</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>subtitled</td>
	<td>Y</td>
	<td>Is this airing subtitled?</td>
	<td>Not always present</td>
</tr>
<tr>
	<td>subtitled_language</td>
	<td>Y</td>
	<td>What language are the subtitles in?</td>
	<td>Example: "English"</td>
</tr>
<tr>
	<td>time_approximate</td>
	<td>N</td>
	<td>Is the duration approximate?</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>tv_rating</td>
	<td>N</td>
	<td>TV rating for this airing</td>
	<td>TVY, TVY7, TVG, TVPG, TV14, TVMA</td>
</tr>
<tr>
	<td>violence_rating</td>
	<td>N</td>
	<td>Does this airing contain violence?</td>
	<td>&nbsp;</td>
</tr>
</table>
<h1>Program</h1>

Any fields not present in the resulting data should be assumed to be boolean "false" or not applicable.

<table><tr><th>Field Name</th><th>Optional</th><th>Description</th><th>Notes</th></tr>
<tr>
	<td>advisories</td>
	<td>Y</td>
	<td>Array of advisories which may not fit other categories.</td>
	<td>"Adult Situations", "Brief Nudity"</td>
</tr>
<tr>
	<td>alt_syn_epi_num</td>
	<td>N</td>
	<td>Alternate syndicated episode number</td>
	<td>Sometimes it is a production code, or some other internal code designated by the provider. Use the "metadata" array for true season / episode information.</td>
</tr>
<tr>
	<td>alt_title</td>
	<td>N</td>
	<td>Alternate title</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>cast_and_crew</td>
	<td>Y</td>
	<td>Array of cast &amp; crew members for this program</td>
	<td>Only present when there is data available</td>
</tr>
<tr>
	<td>color_code</td>
	<td>N</td>
	<td>Color code for this program</td>
	<td>B&W, Color, Colorized, Color and B&W</td>
</tr>
<tr>
	<td>datatype</td>
	<td>N</td>
	<td>The type of this object; always 'program'</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>descr</td>
	<td>N</td>
	<td>The program's full description</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>descr_[70/40/20/10]</td>
	<td>N</td>
	<td>Shorter forms of the description.</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>descr_lang_id</td>
	<td>N</td>
	<td>The language used in the description texts</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>epi_title</td>
	<td>N</td>
	<td>aka the subtitle of the episode.</td>
	<td>May contain team vs. team information for sport events.</td>
</tr>
<tr>
	<td>game_datetime</td>
	<td>Y</td>
	<td>ISO 8601 formatted original game date and time as reported by the league / station (in GMT).</td>
	<td>"2012-10-13T01:00:00Z". Only present for SP* events.</td>
</tr>
<tr>
	<td>genres</td>
	<td>Y</td>
	<td>Array of genres for this program</td>
	<td>Only present when there is data available. Example: "Anime", "Comedy", "Horror"</td>
</tr>
<tr>
	<td>holiday</td>
	<td>Y</td>
	<td>Is this program associated with a holiday?</td>
	<td>"Christmas", "Can. Thanksgiving"</td>
</tr>
<tr>
	<td>made_for_tv</td>
	<td>N</td>
	<td>Is this a made for tv movie?</td>
	<td></td>
</tr>
<tr>
	<td>md5</td>
	<td>N</td>
	<td>An MD5 hash of the object</td>
	<td>Computed based on the raw data import. The client should maintain a local mapping of program id and md5 to make determinations if a particular program needs to be updated. Each schedule object will provide a program id and md5.</td>
</tr>
<tr>
	<td>metadata</td>
	<td>Y</td>
	<td>An array of values which specify metadata about this program.</td>
	<td>[{"seriesid":"73940","episode":"1","datasource":"thetvdb","season":"3"},{"url":"http://en.wikipedia.org/wiki/%27Allo_%27Allo!_(series_2)","datasource":"wikipedia"}]<br \><br \>See table below for additional information.</td>
</tr>

<tr>
	<td>modified</td>
	<td>N</td>
	<td>The date and time this object was last modified upstream; yyyy-MM-dd HH:mm:ss</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>mpaa_rating</td>
	<td>Y</td>
	<td>The MPAA rating for this program</td>
	<td>Only present for movie type programs (MV*)</td>
</tr>
<tr>
	<td>orig_air_date</td>
	<td>N</td>
	<td>The original air date for this program</td>
	<td>Always present but is 0000-00-00 if not available/applicable; use this for "new" determination typically</td>
</tr>
<tr>
	<td>orig_country</td>
	<td>N</td>
	<td>The program's country of origin</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>orig_studio</td>
	<td>Y</td>
	<td>The program's originating studio</td>
	<td>For MV* only??</td>
</tr>
<tr>
	<td>prog_id</td>
	<td>N</td>
	<td>The unique id</td>
	<td>Use this to map programs with schedule objects, etc.</td>
</tr>
<tr>
	<td>run_time</td>
	<td>Y</td>
	<td>Runtime; hh:mm:ss</td>
	<td>Only present for MV* objects; a movie's run time may be different than its duration due to commercials.</td>
</tr>
<tr>
	<td>series_description</td>
	<td>Y</td>
	<td>The generic description for the series.</td>
	<td>"Homer and Marge Simpson raise Bart, Lisa and baby Maggie."</td>
</tr>
<tr>
	<td>show_type</td>
	<td>N</td>
	<td>Type of show</td>
	<td>Series, Paid Programming, Serial, Special, Miniseries</td>
</tr>
<tr>
	<td>source_type</td>
	<td>N</td>
	<td>Source type</td>
	<td>Block, Local, Network, Syndicated</td>
</tr>
<tr>
	<td>star_rating</td>
	<td>Y</td>
	<td>Star rating of a movie</td>
	<td>Only present for MV*; empty-0 stars/not available, "*", "*+", "**", "**+", "***", "***+", "****"</td>
</tr>
<tr>
	<td>syn_epi_num</td>
	<td>N</td>
	<td>Episode number</td>
	<td>Sometimes it is a production code, or some other internal code designated by the provider. Use the "metadata" array for true season / episode information.</td>
</tr>
<tr>
	<td>title</td>
	<td>N</td>
	<td>Program's full title</td>
	<td>&nbsp;</td>
</tr>
<tr>
	<td>title_[70/40/20/10]</td>
	<td>N</td>
	<td>Shorter versions of the program's title.</td>
	<td>&nbsp;</td>
</tr>

<tr>
	<td>year</td>
	<td>Y</td>
	<td>A movie's year of release</td>
	<td>Will only be present for MV*</td>
</tr>
</table>

<h1>Program Metadata</h1>
<h4>Contained within the program data.</h4>
datasource:thetvdb
<table><tr><th>Field</th><th>Description</th><th>Notes</th></tr>
<tr>
	<td>season</td>
	<td>Season number</td>
	<td>Optional</td>
</tr>
<tr>
	<td>episode</td>
	<td>&nbsp;</td>
	<td>Optional</td>
</tr>
<tr>
	<td>seriesid</td>
	<td>&nbsp;</td>
	<td>If an exact match between a particular episode and metadata can't be made, but the seriesid is known, then it will be provided.</td>
</tr>
</table>