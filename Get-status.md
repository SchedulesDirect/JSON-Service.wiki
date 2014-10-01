GET https://data2.schedulesdirect.org/20140530/status

**Token: Required**

Response:

```
{
    "account": {
        "expires": "2014-06-28T05:16:29Z",
        "messages": [],
        "maxLineups": 16,
        "nextSuggestedConnectTime": "2014-05-20T16:32:12Z"
    },
    "lineups": [
        {
            "ID": "USA-OTA-60030",
            "modified": "2014-05-17T15:47:42Z",
            "uri": "/20140530/lineups/USA-OTA-60030"
        },
        {
            "ID": "USA-OTA-60654",
            "modified": "2014-05-15T17:41:11Z",
            "uri": "/20140530/lineups/USA-OTA-60654"
        },
        {
            "ID": "USA-PA37765-QAM",
            "modified": "2014-05-06T14:50:02Z",
            "uri": "/20140530/lineups/USA-PA37765-QAM"
        }
    ],
    "lastDataUpdate": "2014-05-19T14:44:34Z",
    "notifications": [],
    "systemStatus": [
        {
            "date": "2012-12-17T16:24:47Z",
            "status": "Online",
            "details": "All servers running normally."
        }
    ],
    "serverID": "AWS-SD-web.1",
    "code": 0
}
```
