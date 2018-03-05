# Server Endpoints

The FIND server has been modified to provide additional endpoints to enable communication between the watch app and frontend and listen for automation triggers. These changes are not yet committed.

## GET /config
This gets the latest shared config for the Watch app and the website. The format of JSON is as follows:
```json
{
  "data": {
    "devices": [
      {
        "config": {
          "parameter 1": "argument 1",
          "parameter 2": "argument 2"
        },
        "name": "Sample Name",
        "type": "Device type (Java Class)",
        "uid": "Sample UID"
      }
    ],
    "people": [
      {
        "email": "name@domain.ext",
        "name": "Sample User Name",
        "uid": "Sample UID"
      }
    ],
    "rooms": [
      {
        "devices": [
          "UID 1"
        ],
        "name": "Sample Room Name",
        "uid": "Sample UID"
      }
    ],
    "server": "SERVER URL"
  }
}
```

## PUT /config
Updates the config.json on the server - BE CAREFUL! The server does no validation on the new config, so if it's badly formatted, the watch and website stops working and you should feel bad. The server operator accepts no responsibility for loss of data.

## GET /adduser
Registers a user for automations. This is required to get the Firebase Client ID to send push notifications to a Android Wear device. Without this key, automations cannot be triggered. Should be called by the app after every install.

## GET /automations
Optional query parameter: ?user=SAMPLE UID
Returns a map of all the automations with user UID as key
With the query parameter, returns a list of of automations
w/o query:
```json
{
  "User UID of creator": [
    {
      "Me": "User UID of creator",
      "Locations": {
        "Sample User UID": "Location Name"
      },
      "Actions": [
        {
          "device": "Sample Device UID",
          "method": "Method Name in Java Class",
          "parameters": [
            "Argument Type 1"
          ],
          "arguments": [
            "Argument Value 1"
          ]
        }
      ],
      "LeaveActions": []
        }
      ]
    }
  ]
}
```

w/ query:
```json
[
    {
      "Me": "User UID of creator",
      "Locations": {
        "Sample User UID": "Location Name"
      },
      "Actions": [
        {
          "device": "Sample Device UID",
          "method": "Method Name in Java Class",
          "parameters": [
            "Argument Type 1"
          ],
          "arguments": [
            "Argument Value 1"
          ]
        }
      ],
      "LeaveActions": []
        }
      ]
    }
  ]
```
## PUT /automations
Put automations to server. Works with and without the query parameter (described above). Same disclaimer applies as PUT /config