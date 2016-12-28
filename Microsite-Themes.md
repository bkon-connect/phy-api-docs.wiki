For access to `/api/v2/microsite-themes` you must be [Authenticated](https://github.com/bkon-connect/phy-api-docs/wiki/Authentication) AND an `ADVANCED` account user.

### Summary/Overview

A `microsite theme` is a reusable set of styles and/or a link to a style file that can be used on `microsite templates` or directly on `microsites`.  Given a `microsite` that has both a `microsite template` and a `microsite theme`, the priority in which styles are applied is as follows:

a `microsite`'s ...

1) `microsite template`'s `microsite theme` -> `styleFile` property styles

2) `microsite template`'s `microsite theme` -> `styles` property styles

3) `microsite template`'s -> `styles` property styles

4) `microsite theme`'s -> `styleFile` property styles

5) `microsite theme`'s -> `styles` property styles

6) `styles` property styles

Where the 6 is highest priority and 1 is the lowest.

The process of using a theme would be as follows:

a) create a theme via `POST` to `/api/v2/microsite-themes` and receive the `_id`

b) do a `PUT`/`PATCH` to `/api/v2/microsites/:id` (microsite) or `/api/v2/microsite-templates/:id` (template) with `{"theme": <your new theme id>}`


### GET `/api/v2/microsite-themes`

The index endpoint returns all themes for a given account.  An example payload:

```
[
  {
    "_id": "5863ebb9542c1c00674d78ef",
    "description": "1st theme ever",
    "name": "1st Theme",
    "public": true,
    "styles": "text-align: left",
    "styleFile": "https://my.phy.net/_assets/app.css"
  },
  ...
]
```

### GET `/api/v2/microsite-themes/:id`

The show endpoint for an individual microsite theme. It requires the ID of the microsite theme.

```
{
  "_id": "5863ebb9542c1c00674d78ef",
  "description": "1st theme ever",
  "name": "1st Theme",
  "public": true,
  "styles": "text-align: left",
  "styleFile": "https://my.phy.net/_assets/app.css"
}
```

### POST `/api/v2/microsite-themes`

Create a new `theme` resource.  Valid Parameters:

<table>
  <tr>
    <th>Parameter</th>
    <th>Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td>description</td>
    <td>"1st theme ever"</td>
    <td>String - description of the theme</td>
  </tr>
  <tr>
    <td>name</td>
    <td>"1st Theme"</td>
    <td>String - name of the theme</td>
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
    <td>styleFile</td>
    <td>"https://my.phy.net/_assets/app.css"</td>
    <td>String - link to a css file</td>
  </tr>
</table>

example payload request:

```
{
  "description":"1st theme ever",
  "name": "1st Theme",
  "public": true,
  "styles": "text-align: left",
  "styleFile": "https://my.phy.net/_assets/app.css"
}
```

example payload response:
```
{
  "__v": 0,
  "updatedAt": "2016-12-28T16:43:37.000Z",
  "createdAt": "2016-12-28T16:43:37.000Z",
  "description": "1st theme ever",
  "name": "1st Theme",
  "public": true,
  "styles": "text-align: left",
  "styleFile": "https://my.phy.net/_assets/app.css",
  "account": {
    "_id": 1,
    "owner": 2,
    "name": "Demo's Account",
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
  "_id": "5863ebb9542c1c00674d78ef"
}
```


### PUT `api/v2/microsite-themes/:id`

Update an individual microsite `theme`.  Requires a valid `theme` id.  Valid parameters:

<table>
  <tr>
    <th>Parameter</th>
    <th>Example</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td>description</td>
    <td>"1st theme ever"</td>
    <td>String - description of the theme updated</td>
  </tr>
  <tr>
    <td>name</td>
    <td>"1st Theme"</td>
    <td>String - name of the theme updated</td>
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
    <td>styleFile</td>
    <td>"https://my.phy.net/_assets/app.css"</td>
    <td>String - link to a css file</td>
  </tr>
</table>


example payload request:
```
{
    "name": "1st Theme Updated",
    "description": "1st Theme Updated"
}
```

example response:
```
{
  "_id": "5863ebb9542c1c00674d78ef",
  "updatedAt": "2016-12-28T17:23:20.565Z",
  "createdAt": "2016-12-28T16:43:37.000Z",
  "description": "1st Theme Updated",
  "name": "1st Theme Updated",
  "public": true,
  "styles": "text-align: left",
  "styleFile": "https://my.phy.net/_assets/app.css",
  "account": {
    "_id": 1,
    "owner": 2,
    "name": "Demo's Account",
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
  "__v": 0
}
```

