GET https://json.schedulesdirect.org/20141201/status

**Token: Required**

Response:

```
{
    "account": {
        "expires": "2015-06-27T22:16:29Z",
        "messages": [],
        "maxLineups": 255
    },
    "lineups": [
        {
            "lineup": "USA-IL57303-X",
            "modified": "2015-04-11T21:30:27Z",
            "uri": "/20141201/lineups/USA-IL57303-X"
        },
        {
            "lineup": "USA-NY67791-X",
            "modified": "2015-04-17T02:45:44Z",
            "uri": "/20141201/lineups/USA-NY67791-X"
        },
        {
            "ID": "USA-WI61859-DEFAULT",
            "modified": "1970-01-01T00:00:00Z",
            "uri": "/20140530/lineups/USA-WI61859-DEFAULT",
            "isDeleted": true
        }
    ],
    "lastDataUpdate": "2015-04-17T03:36:24Z",
    "notifications": [],
    "systemStatus": [
        {
            "date": "2015-03-23T18:47:00Z",
            "status": "Online",
            "message": "Lineup responses updated. See http://forums.schedulesdirect.org/viewtopic.php?f=17&t=2645&p=8379 for details."
        }
    ],
    "serverID": "20141201.web.1",
    "code": 0
}
```

**NOTE**: If a lineup has been marked as deleted at the headend, then your code may wish to notify the user.
