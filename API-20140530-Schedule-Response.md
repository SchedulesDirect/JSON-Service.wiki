Your program must be able to process UTF-8 characters.

stationID - max 12 characters. Mandatory. This is a stringified number, but your code **must not** treat it as an integer.
Provides information to the grabber regarding the stationID that this schedule is for.

***

programs - an array of program data. Mandatory. Must contain at least one element.

Each element of the programs array will contain:

programID - 14 characters. Mandatory. What programID will the data be for.

airDateTime - 20 characters. Mandatory. "2014-10-03T00:00:00Z". This will always be in "Z" time; your grabber must make any adjustments to localtime if it does not natively work in "Z" time internally.

duration - integer. Mandatory. Duration of the program in seconds.

md5 - 22 characters. Mandatory. The MD5 hash value of the JSON data on the server for the programID. If your application has cached the JSON for the program, but the cached MD5 isn't the same as what is in the schedule, that should trigger your grabber to refresh the JSON for the programID because it's changed.

The following program elements are booleans and are optional. If a boolean is not in the schedule, then assume "FALSE". If a boolean is in the schedule, do not assume "TRUE".

* new - is this showing new?
* cableInTheClassroom
* catchup - typically only found outside of North America
* continued - typically only found outside of North America
* educational
* joinedInProgress
* leftInProgress
* premiere - Should only be found in Miniseries and Movie program types.
* programBreak - Program stops and will restart later (frequently followed by a continued). Typically only found outside of North America.
* repeat - An encore presentation. Repeat should only be found on a second telecast of sporting events.
* signed - Program has an on-screen person providing sign-language translation.
* subjectToBlackout
* timeApproximate

The following are optional, but can be used to indicate additional information.

* liveTapeDelay - is this showing Live, or Tape Delayed?. Possible values: "Live", "Tape", "Delay".
* isPremiereOrFinale - Values are: "Season Premiere", "Season Finale", "Series Premiere", "Series Finale"
* ratings - an array of ratings values.
    - body: what classification body is providing the rating?
    - code: what rating was assigned?

Example:
```
"ratings": [
                {
                    "body": "USA Parental Rating",
                    "code": "TVPG"
                }
            ]
```

Programs may be rated by various bodies, so your code should iterate through the bodies and use the one appropriate for your locale.

* multipart - indicates whether the program is one of a series.

```
"multipart": {
                "partNumber": 1,
                "totalParts": 3
            }
```

audioProperties - optional. An array of audio properties.
* cc - Close Captioned
* DD
* DD 5.1
* Dolby
* dubbed
* dvs - Descriptive Video Service
* stereo
* subtitled
* surround

videoProperties - optional. An array of video properties.
* 3d - is this showing in 3d
* enhanced - Enhanced is better video quality than Standard Definition, but not true High Definition. (720p / 1080i)
* hdtv - the content is in High Definition
* letterbox
* sdtv

***

The following metadata is associated with the schedule (it is not inside the programs array)

* modified - 20 characters. Mandatory. What is the timestamp for the creation time of this schedule on the server.
* md5 - 22 characters. Mandatory. What is the MD5 for this schedule (stationID and programs elements) - metadata is not included in the MD5 calculation.
* startDate - the start date of the JSON schedule. Mandatory. "YYYY-MM-DD"
* endDate - the end date of the JSON schedule. Mandatory. "YYYY-MM-DD"
* days - integer. The number of days of data. Mandatory. Typically will be either 2, 4, or 14. If there is less than 14 days of data upstream, the days parameter will indicate the actual number of days of schedule data.


***

## Errors

You may receive the following as a response element:

```
{
    "stationID": "17021",
    "response": "ERROR",
    "serverID": "20140530.1",
    "code": 2201,
    "message": "The stationID you requested has been marked as deleted and will be purged.",
    "datetime": "2014-11-09T13:18:52Z"
}
```

This occurs if the lineup has not yet been updated to reflect that a stationID has been deleted, so requesting data for the stationID will result in an error. This may also occur if the lineup has been updated on the server side, but the client hasn't downloaded an updated lineup map.

```
{
    "response": "SCHEDULE_QUEUED",
    "code": 7000,
    "serverID": "20140530.1",
    "message": "The schedule you requested has been queued for generation but is not yet ready for download. Retry.",
    "datetime": "2014-12-04T20:38:15Z",
    "stationID": "50475",
    "retryTime": "2014-12-04T20:48:15Z"
}
```

The server creates schedules just-in-time based on user requests and channels which are active. If you receive the above response, your code should honor the "retryTime" parameter and wait at least this long before retrying to download the schedule. This will give the backend system enough time to generate the schedule for you.
