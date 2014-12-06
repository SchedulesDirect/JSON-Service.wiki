The JSON service has support for QAM lineups. There are various techniques that your code may use to either correlate an existing QAM scan your user has already performed, or to use the frequency / serviceID information to directly create the lineup for your user.

A lineup for QAM will have the following format. Note that the primary difference between a QAM mapping and a cable station mapping is that the QAM JSON has the ability to encode multiple maps.

```
{
    "qamMappings": [
        "1"
    ],
    "map": {
        "1": [
            {
                "channel": "24-131",
                "virtualChannel": "131",
                "modulation": "qam_256",
                "frequency": 225000000,
                "serviceID": 131,
                "stationID": "35451",
                "atscMajor": 1008,
                "atscMinor": 131,
                "providerCallsign": "MVIES",
                "matchType": "providerCallsign"
            },
            {
                "channel": "24-202",
                "virtualChannel": "202",
                "modulation": "qam_256",
                "frequency": 225000000,
                "serviceID": 202,
                "stationID": "19600",
                "atscMajor": 1008,
                "atscMinor": 202,
                "providerCallsign": "FOXHD",
                "matchType": "providerCallsign"
            },
            {
                "channel": "24-203",
                "virtualChannel": "203",
                "modulation": "qam_256",
                "frequency": 225000000,
                "serviceID": 203,
                "stationID": "20359",
                "atscMajor": 1008,
                "atscMinor": 203,
                "providerCallsign": "NBCHD",
                "matchType": "providerCallsign"
            },

(etc)

"stations": [
        {
            "callsign": "WJBKDT2",
            "name": "WJBKDT2 (WJBK-DT2)",
            "broadcastLanguage": "en",
            "stationID": "35451"
        },
        {
            "callsign": "WJBKDT",
            "name": "WJBKDT (WJBK-DT)",
            "broadcastLanguage": "en",
            "logo": {
                "URL": "https://s3.amazonaws.com/schedulesdirect-API20140530/assets/s10212_h3_aa.png",
                "height": 270,
                "width": 360,
                "md5": "ec9bf15a796eca21c9f3ec"
            },
            "stationID": "19600"
        },
        {
            "callsign": "WDIVDT",
            "name": "WDIVDT (WDIV-DT)",
            "broadcastLanguage": "en",
            "logo": {
                "URL": "https://s3.amazonaws.com/schedulesdirect-API20140530/assets/s10991_h3_aa.png",
                "height": 270,
                "width": 360,
                "md5": "c6e49b57eea92bcf874ccb"
            },
            "stationID": "20359"
        },

(etc)

"metadata": {
        "lineup": "USA-MI58783-QAM",
        "modified": "2014-12-01T15:55:02Z",
        "transport": "QAM",
        "mapping": [
            {
                "mapping": "1",
                "modified": "2014-12-01T15:55:02Z"
            }
        ]
    }

```

The other matchType would look like this:

```
{
    "qamMappings": [
        "1"
    ],
    "map": {
        "1": [
            {
                "channel": "97-2",
                "virtualChannel": "818",
                "modulation": "qam_256",
                "frequency": 105000000,
                "serviceID": 2,
                "stationID": "35515",
                "atscMajor": 0,
                "atscMinor": 0,
                "providerCallsign": "1972",
                "matchType": "channel"
            },
            {
                "channel": "98-1",
                "virtualChannel": "16",
                "modulation": "qam_256",
                "frequency": 111000000,
                "serviceID": 1,
                "stationID": "12013",
                "atscMajor": 0,
                "atscMinor": 0,
                "providerCallsign": "1981",
                "matchType": "channel"
            },
```

The "matchType" is a hint to your code on which of the fields is considered most accurate. In the "channel" example, you can see that the provider callsign is generic, so it is not a suitable source.

The "virtual channel" field will use the channel number from the "X" lineup to provide some consistency where possible. If a channel exists on the QAM lineup but not on the "X" lineup, then the channel number will start at "9991" and increment from there.
