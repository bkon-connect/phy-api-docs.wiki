For access to `/api/v2/microsite-templates` you must be [Authenticated](https://github.com/bkon-connect/phy-api-docs/wiki/Authentication) AND an `ADVANCED` account user.

### Summary Overview

A `microsite template` is a reusable set of properties, metadata, content and styles for a `microsite`.  When a `microsite` has a `microsite template`, it's content will only appear if no content is specified on the `microsite` itself.  When one edits the `microsite`'s content, which will be the default content until doing so, the default content is copied into the `microsite`'s content and THAT is edited (not the content directly on the template).  This is to avoid messing up the default content used by other `microsite`s using the same `microsite template`.

The process of using a template is:

a) create the template via this API

b) take the ID returned from creating the template and bind it to a `microsite`'s `template` property.

It follows the same style priorities as described in the [Themes API](https://github.com/bkon-connect/phy-api-docs/wiki/Microsite-Themes)
 
### GET `/api/v2/microsite-templates`

The index endpoint returns all templates for a given account.  An example payload:

```
[
  {
    "_id": "5865572f5cd7220993e431ad",
    "name": "First Template",
    "public": true,
    "content": [
      "5865588d5cd7220993e431b8",
      "5865588d5cd7220993e431ba"
    ]
  }
]
```

### GET `/api/v2/microsite-templates/:id`

The show endpoint for an individual microsite template. It requires the ID of the microsite template.

```
{
  "_id": "5865572f5cd7220993e431ad",
  "name": "First Template",
  "public": true,
  "content": [
    {
      "_id": "5865588d5cd7220993e431b8",
      "updatedAt": "2016-12-29T18:40:13.000Z",
      "createdAt": "2016-12-29T18:40:13.000Z",
      "contentType": "Paragraph",
      "body": "1st Template Paragraph",
      "__v": 0
    },
    {
      "_id": "5865588d5cd7220993e431ba",
      "updatedAt": "2016-12-29T18:40:13.000Z",
      "createdAt": "2016-12-29T18:40:13.000Z",
      "contentType": "Content",
      "body": [
        {
          "_id": "5865588d5cd7220993e431b9",
          "updatedAt": "2016-12-29T18:40:13.000Z",
          "createdAt": "2016-12-29T18:40:13.000Z",
          "contentType": "Paragraph",
          "body": "1st Template Nested Paragraph",
          "__v": 0
        }
      ],
      "__v": 0
    }
  ]
}
```


### POST `/api/v2/microsite-templates`

Create a new `template` resource.  Valid Parameters:

<table>
  <tr>
    <th>Parameter</th>
    <th>Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td>content</td>
    <td>[<br>  {contentType: 'Paragraph', body: 'Hello Paragraph'},<br>  {contentType: 'Header', body: 'Hello Header'}<br>]</td>
    <td>Array of Microsite Content Objects - see Microsite Content wiki for more</td>
  </tr>
  <tr>
    <td>description</td>
    <td>"1st template ever"</td>
    <td>String - description of the template</td>
  </tr>
  <tr>
    <td>name</td>
    <td>"1st template"</td>
    <td>String - name of the template</td>
  </tr>
  <tr>
    <td>public</td>
    <td>true</td>
    <td>Boolean - whether or not the theme can be used by non account users</td>
  </tr>
  <tr>
    <td>styles</td>
    <td>"text-align: left"</td>
    <td>String - css styles</td>
  </tr>
  <tr>
    <td>theme</td>
    <td>"abc123"</td>
    <td>String - ref id to a microsite theme</td>
  </tr>
</table>

Example Request:

```
{
  "micrositeTemplate": {
    "content": [
      {"contentType":"Header", "body": "1st Template Header"},
      {
        "contentType":"Paragraph", 
        "body": "1st Template Paragraph"
      },
      {
        "contentType":"Content", 
        "body": [
          {"contentType":"Paragraph", "body": "1st Template Nested Paragraph"}
        ]
      }
    ],
    "name": "1st Template",
    "public": true
  }
}
```

Example Response:

```
{
  "__v": 0,
  "updatedAt": "2016-12-29T18:34:23.000Z",
  "createdAt": "2016-12-29T18:34:23.000Z",
  "name": "1st Template",
  "public": true,
  "account": {
    "_id": 509,
    "owner": 562,
    "name": "Dan Demo's Account",
    "email": "testing.demo@phy.net",
    "__v": 0,
    "timezone": "",
    "defaultUrl": "",
    "customer": "cus_9RTHGGZPJheOGd",
    "notify": false,
    "subscription": "ADVANCED",
    "beta": true,
    "apiKeys": []
  },
  "_id": "5865572f5cd7220993e431ad",
  "content": [
    "5865572f5cd7220993e431ae",
    "5865572f5cd7220993e431af",
    "5865572f5cd7220993e431b1"
  ]
}
```

### PUT `/api/v2/microsite-templates/:id`

Modify a `template` resource.  Valid Parameters:

<table>
  <tr>
    <th>Parameter</th>
    <th>Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td>content</td>
    <td>[<br>  {contentType: 'Paragraph', body: 'Hello Paragraph'},<br>  {contentType: 'Header', body: 'Hello Header'}<br>]</td>
    <td>Array of Microsite Content Objects - see Microsite Content wiki for more</td>
  </tr>
  <tr>
    <td>description</td>
    <td>"1st template updated"</td>
    <td>String - description of the template</td>
  </tr>
  <tr>
    <td>name</td>
    <td>"1st template updated"</td>
    <td>String - name of the template</td>
  </tr>
  <tr>
    <td>public</td>
    <td>true</td>
    <td>Boolean - whether or not the theme can be used by non account users</td>
  </tr>
  <tr>
    <td>styles</td>
    <td>"text-align: left"</td>
    <td>String - css styles</td>
  </tr>
  <tr>
    <td>theme</td>
    <td>"abc123"</td>
    <td>String - ref id to a microsite theme</td>
  </tr>
</table>


example request:

    {
        "name": "First Template Updated",
        "content": [
          {
            "contentType":"Paragraph", 
            "body": "1st Template Paragraph Updated"
          },
          {
            "contentType":"Content", 
            "body": [
              {"contentType":"Paragraph", "body": "1st Template Nested Paragraph Updated"}
            ]
          }
        ]
    }

example response:

    {
      "_id": "5865572f5cd7220993e431ad",
      "updatedAt": "2016-12-29T18:40:13.688Z",
      "createdAt": "2016-12-29T18:34:23.000Z",
      "name": "First Template Updated",
      "public": true,
      "account": {
        "_id": 509,
        "owner": 562,
        "name": "Dan Demo's Account",
        "email": "testing.demo@phy.net",
        "__v": 0,
        "timezone": "",
        "defaultUrl": "",
        "customer": "cus_9RTHGGZPJheOGd",
        "notify": false,
        "subscription": "ADVANCED",
        "beta": true,
        "apiKeys": []
      },
      "__v": 1,
      "content": [
        "5865588d5cd7220993e431b8",
        "5865588d5cd7220993e431ba"
      ]
    }

### DELETE `/api/v2/microsite-templates/:id`

Remove a microsite template.  Requires the microsite templates ID.

No response other than 204.
