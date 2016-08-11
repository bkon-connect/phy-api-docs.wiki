# API V2 Beacons

For access to the /api/v2/beacons endpoint you must be [Authenticated](https://github.com/bkon-connect/phy/wiki/API-Authentication)
<br><br>
#### GET `/api/v2/beacons`

Index endpoint for returning all beacons that belong to the user's account.  Example payload:

```
[
    {
        "_id" : "7FBDBb",
        "desc" : "example",
        "firmwareVersion" : "int",
        "urlTags" : {
            "custom" : [
                {
                    "key" : "",
                    "value" : "",
                    "active" : false
                },
                {
                    "key" : "",
                    "value" : "",
                    "active" : false
                }
            ],
            "phyTimeActive" : false,
            "phyIDActive" : false
        },
        "install" : {
            "brand" : "-1",
            "details" : "",
            "locationAddress" : "",
            "locationName" : "",
            "locationType" : "fixed",
            "photo" : {
                "close" : "",
                "far" : "",
                "immediate" : ""
            },
            "source" : "usb"
        },
        "disabled" : false,
        "name" : "Front Door",
        "thirdParty" : false,
        "proximity" : 2,
        "redirectUrl" : "https://bkon.com/next-steps/",
        "folder": ObjectId("example")
        "destination" : ObjectId("example"),
        "batteryLevel" : 0.1,
        "batteryVoltage" : 2.05,
        "advertisingRate" : 700,
        "advertisingMode": 257,
        "delimiter" : "?",
        "eddyType" : 16,
        "mode" : 257,
        "address": "DAC358A4E6B5",
        "rtkInterval" : 61200,
        "txPower" : -4,
         tlmInterval: 0,
        "uidNamespace" : "C48C6716C550CE582A22",
        "uuid" : "C48C6716-193F-477B-B73A-C550CE582A22"
        "major": 2000,
        "minor": 5823,
        "metaMessage": ObjectId("example"),
        "metaMessageActive": true
    },
    ...
]
```
<br><br>
#### GET `/api/v2/beacons/:id`

Show endpoint for returning a fully populated `Beacon`.  Example payload:

```
[
    {
        "_id" : "7FBDBb",
        "desc" : "example",
        "firmwareVersion" : "int",
        "urlTags" : {
            "custom" : [
                {
                    "key" : "",
                    "value" : "",
                    "active" : false
                },
                {
                    "key" : "",
                    "value" : "",
                    "active" : false
                }
            ],
            "phyTimeActive" : false,
            "phyIDActive" : false
        },
        "install" : {
            "brand" : "-1",
            "details" : "",
            "locationAddress" : "",
            "locationName" : "",
            "locationType" : "fixed",
            "photo" : {
                "close" : "",
                "far" : "",
                "immediate" : ""
            },
            "source" : "usb"
        },
        "disabled" : false,
        "name" : "Front Door",
        "thirdParty" : false,
        "proximity" : 2,
        "redirectUrl" : "https://bkon.com/next-steps/",
        "folder": ObjectId("example")
        "destination" : {
            _id: "5727baba2095629e622c2913",
            notes: "An individual destination with a meta message",
            url: "http://google.com",
            metaMessage: {
                _id: "573a372ba78feff835169137",
                title: "My Title",
                description: "My Description",
            },
            proximity: 2,
            metaMessageActive: true,
            name: "Destination woohoo"
        },
        "batteryLevel" : 0.1,
        "batteryVoltage" : 2.05,
        "advertisingRate" : 700,
        "advertisingMode": 257,
        "delimiter" : "?",
        "eddyType" : 16,
        "mode" : 257,
        "address": "DAC358A4E6B5",
        "rtkInterval" : 61200,
        "txPower" : -4,
         tlmInterval: 0,
        "uidNamespace" : "C48C6716C550CE582A22",
        "uuid" : "C48C6716-193F-477B-B73A-C550CE582A22"
        "major": 2000,
        "minor": 5823,
        "metaMessage": {
            _id: "573a372ba78feff835169137",
            title: "My Title",
            description: "My Description",
            faviconUrl: "http://example.com/image",
            imageUrl: "http://example.com/image"
        },
        "metaMessageActive": true
    }
]
```
<br><br>
#### PUT/PATCH `/api/v2/beacons`

Update endpoint for beacons.  Parameters are:
<table>
  <tr>
    <th>Parameter</th>
    <th>Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td>"redirectUrl"</td>
    <td>"https://google.com"</td>
    <td>`String` - Required.</td>
  </tr>
  <tr>
    <td>"desc"</td>
    <td>"Description of the beacon"</td>
    <td>`String` - Optional.</td>
  </tr>
  <tr>
    <td>"destination"</td>
    <td>"aefoiawe123"</td>
    <td>`ObjectId` of `Destination` instance - Optional.</td>
  </tr>
  <tr>
    <td>"disabled"</td>
    <td>true</td>
    <td>`Boolean` defaults to false.  Optional.</td>
  </tr>
  <tr>
    <td>"install"</td>
    <td><pre>{<br>  brand,<br>  source,<br>  locationType,<br>  locationName,<br>  locationAddress,<br>  details,<br>  photo: {<br>    immediate,<br>    close,<br>    far,<br>  }<br>}</pre></td>
    <td>All except `photo` are type `String` including the `photo` properties.  All are Optional.</td>
  </tr>
  <tr>
    <td>"urlTags"</td>
    <td><pre>{<br>  "custom": [<br>    {<br>      "key": "",<br>      "value: "",<br>      "active": false<br>    },<br>  "phyTimeActive": false,<br>  "phyIDActive": false<br>}<br></pre></td>
    <td>`custom` is an array of objects which contain:<br><br>(a) "key" - `String` optional<br>(b) "value" - `String` optional<br>(c) "active" - `Boolean` defaults to false.  Optional<br><br>"phyTimeActive" - `Boolean` defaults to false<br>"phyIDActive" - `Boolean` defaults to false</td>
  </tr>
  <tr>
    <td>"metaMessageActive"</td>
    <td>true</td>
    <td>`Boolean` - Optional.</td>
  </tr>
  <tr>
    <td>"metaMessage"</td>
    <td><pre>{<br>  "title": "example",<br>  "description": "example",<br>  "faviconUrl": "https://url.to.image",<br>  "imageUrl": "https://url.to.image"<br>}</pre></td>
    <td>See Meta Message API for properties and description</td>
  </tr>
</table>

Upon update, a the fully populated, updated document will be returned.  See `GET /api/v2/beacons/:id` example payload for example return.

<br><br>
#### PUT/PATCH `api/v2/beacons/bulk-update

Endpoint for updating multiple beacons.

Parameters:

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-yw4l{vertical-align:top}
</style>
<table class="tg">
  <tr>
    <th class="tg-yw4l">Parameter</th>
    <th class="tg-yw4l">Example</th>
    <th class="tg-yw4l">Notes</th>
  </tr>
  <tr>
    <td class="tg-yw4l">"redirectUrl"</td>
    <td class="tg-yw4l">"https://google.com"</td>
    <td class="tg-yw4l">`String` - Required.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">"desc"</td>
    <td class="tg-yw4l">"Description of the beacon"</td>
    <td class="tg-yw4l">`String` - Optional.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">"destination"</td>
    <td class="tg-yw4l">"aefoiawe123"</td>
    <td class="tg-yw4l">`ObjectId` of `Destination` instance - Optional.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">"disabled"</td>
    <td class="tg-yw4l">true</td>
    <td class="tg-yw4l">`Boolean` defaults to false.  Optional.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">"install"</td>
    <td class="tg-yw4l">```<br>{<br>  brand,<br>  source,<br>  locationType,<br>  locationName,<br>  locationAddress,<br>  details,<br>  photo: {<br>    immediate,<br>    close,<br>    far,<br>  }<br>}<br>```</td>
    <td class="tg-yw4l">All except `photo` are type `String` including the `photo` properties.  All are Optional.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">"urlTags"</td>
    <td class="tg-yw4l">&lt;pre&gt;<br>{<br>  "custom": [<br>    {<br>      "key": "",<br>      "value: "",<br>      "active": false<br>    },<br>  "phyTimeActive": false,<br>  "phyIDActive": false<br>}<br>&lt;/pre&gt;</td>
    <td class="tg-yw4l">`custom` is an array of objects which contain:<br><br>(a) "key" - `String` optional<br>(b) "value" - `String` optional<br>(c) "active" - `Boolean` defaults to false.  Optional<br><br>"phyTimeActive" - `Boolean` defaults to false<br>"phyIDActive" - `Boolean` defaults to false</td>
  </tr>
  <tr>
    <td class="tg-yw4l">"metaMessageActive"</td>
    <td class="tg-yw4l">true</td>
    <td class="tg-yw4l">`Boolean` - Optional.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">"metaMessage"</td>
    <td class="tg-yw4l">&lt;pre&gt;<br>{<br>  "title": "example",<br>  "description": "example",<br>  "faviconUrl": "https://url.to.image",<br>  "imageUrl": "https://url.to.image"<br>}<br>&lt;/pre&gt;</td>
    <td class="tg-yw4l">See Meta Message API for properties and description</td>
  </tr>
</table>

Example response:

`200` status code.  If the client requires an updated list, please re-fetch from `/api/v2/beacons` index.

<br><br>
#### PUT/PATCH `/api/v2/beacons/claim`

Claim a beacon.  Submit a PUT request with an array beacon IDs.  Example:

```
'{"beaconIds": ["abc123", "xyz456"]}'
```
Parameter Options:

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-yw4l{vertical-align:top}
</style>
<table class="tg">
  <tr>
    <th class="tg-yw4l">Parameter</th>
    <th class="tg-yw4l">Example</th>
    <th class="tg-yw4l">Notes</th>
  </tr>
  <tr>
    <td class="tg-yw4l">"redirectUrl"</td>
    <td class="tg-yw4l">"https://google.com"</td>
    <td class="tg-yw4l">`String` - Required.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">"desc"</td>
    <td class="tg-yw4l">"Description of the beacon"</td>
    <td class="tg-yw4l">`String` - Optional.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">"destination"</td>
    <td class="tg-yw4l">"aefoiawe123"</td>
    <td class="tg-yw4l">`ObjectId` of `Destination` instance - Optional.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">"disabled"</td>
    <td class="tg-yw4l">true</td>
    <td class="tg-yw4l">`Boolean` defaults to false.  Optional.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">"install"</td>
    <td class="tg-yw4l">```<br>{<br>  brand,<br>  source,<br>  locationType,<br>  locationName,<br>  locationAddress,<br>  details,<br>  photo: {<br>    immediate,<br>    close,<br>    far,<br>  }<br>}<br>```</td>
    <td class="tg-yw4l">All except `photo` are type `String` including the `photo` properties.  All are Optional.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">"urlTags"</td>
    <td class="tg-yw4l">&lt;pre&gt;<br>{<br>  "custom": [<br>    {<br>      "key": "",<br>      "value: "",<br>      "active": false<br>    },<br>  "phyTimeActive": false,<br>  "phyIDActive": false<br>}<br>&lt;/pre&gt;</td>
    <td class="tg-yw4l">`custom` is an array of objects which contain:<br><br>(a) "key" - `String` optional<br>(b) "value" - `String` optional<br>(c) "active" - `Boolean` defaults to false.  Optional<br><br>"phyTimeActive" - `Boolean` defaults to false<br>"phyIDActive" - `Boolean` defaults to false</td>
  </tr>
  <tr>
    <td class="tg-yw4l">"metaMessageActive"</td>
    <td class="tg-yw4l">true</td>
    <td class="tg-yw4l">`Boolean` - Optional.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">"metaMessage"</td>
    <td class="tg-yw4l">&lt;pre&gt;<br>{<br>  "title": "example",<br>  "description": "example",<br>  "faviconUrl": "https://url.to.image",<br>  "imageUrl": "https://url.to.image"<br>}<br>&lt;/pre&gt;</td>
    <td class="tg-yw4l">See Meta Message API for properties and description</td>
  </tr>
</table>

Example response:

`200` status code.  If the client requires a refresh of the beacons, do a fetch from the `/api/v2/beacons/ endpoint.

```
{
  "message": "Beacons assigned.",
  "validIds": ["abc123", "xyz456"],
  "invalidIds": []
}
```

`validIds` are Beacon IDs that have been successfully claimed.  `invalidIds` are ones that were not.  An example of an invalidId would be a phyId that does not exist.

Upon claim, a the fully populated, updated document will be returned.  See `GET /api/v2/beacons/:id` example payload for example return.
<br><br>
#### DELETE `/api/v2/beacons/:id/release`

Release a beacon.

Upon deletion a 200 status code will be returned.
<br><br>