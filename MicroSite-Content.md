### Overview

MicroSite Content is created indirectly via the API to `microsites`.

<table>
  <tr>
    <th>parameters</th>
    <th>example</th>
    <th>notes</th>
  </tr>
  <tr>
    <td>contentType</td>
    <td>'Paragraph'</td>
    <td>Enum - can be 'Paragraph', 'Header', 'SubHeader', 'ImageUrl', 'Content'</td>
  </tr>
  <tr>
    <td>body</td>
    <td>'Hello World'</td>
    <td>String or `Content` - either the string, or an array of Content objects</td>
  </tr>
  <tr>
    <td>meta</td>
    <td>{className: 'my-paragraph', title: 'hello title'}</td>
    <td>Object - optional and contains 2 optional properties of className and title</td>
  </tr>
  <tr>
    <td>meta.className</td>
    <td>'my-paragraph'</td>
    <td>String - name of a class to put on this piece of content</td>
  </tr>
  <tr>
    <td>meta.title</td>
    <td>'hello title'</td>
    <td>String - content of the html title attribute</td>
  </tr>
</table>

The format of an individual `content` piece is as follows:

```
{ contentType: 'Header', body: 'Hello World!' }
```

These `content` pieces are bound to either a `microsite` content property OR a `content` piece with `contentType: 'Content'`.  An example of a populated `content` body:

`microsite` or `microsite template`:

```
content: [
    {
      contentType: "Header",
      body: "1st Header",
      meta: { className: "header", title: "header" } 
    },
    {
      contentType: "Content",
      body: [
        {
          contentType: "Paragraph",
          body: "1st Paragraph"
        }
      ]
    }
]
```

`content`:

```
{
    contentType: "Content",
    body: [
        { contentType: "ImageUrl", body: "https://bkon.com/wp-content/themes/bkon/img/BKON_CONNECT-LOGO-R-WHITE.svg", meta: { className: "logo-image", title: "bkon-logo" } }
    ]
}
```

The unique `contentType: 'Content'` allows for future dynamic templating and content structures (layouts, etc).

The current possibly content types are:

`'Paragraph', 'Header', 'SubHeader', 'ImageUrl', 'Content'`

All except `Content` should supply a `String` type as the `body` property.

---

### Styles and Structure

When the content types above are rendered to the page each of the types receive their own class:

<table>
  <tr>
    <th>contentType</th>
    <th>class</th>
  </tr>
  <tr>
    <td>Paragraph</td>
    <td>.phy-microsite__paragraph</td>
  </tr>
  <tr>
    <td>Header</td>
    <td>.phy-microsite__header</td>
  </tr>
  <tr>
    <td>SubHeader</td>
    <td>.phy-microsite__sub-header</td>
  </tr>
  <tr>
    <td>ImageUrl</td>
    <td>.phy-microsite__image</td>
  </tr>
  <tr>
    <td>Content</td>
    <td>.phy-microsite__container</td>
  </tr>
</table>
