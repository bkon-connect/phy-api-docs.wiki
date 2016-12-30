Microsite Content is created indirectly via the APIS to `microsites` and `microsite templates`.

The templating language exists to allow for more control over content from a user perspective but also for BKON to more easily create styled themes and set standards.

The format of an individual `content` piece is as follows:

```
{ contentType: 'Header', body: 'Hello World!' }
```

These `content` pieces are bound to either a `microsite` content property, `microsite template` content property OR a `content` piece with `contentType: 'Content'`.  An example of a populated `content` body:

`microsite` or `microsite template`:

```
content: [
    {
      contentType: "Header",
      body: "1st Header",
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
        { contentType: "Header", body: "Hello World!" }
    ]
}
```

The unique `contentType: 'Content'` allows for future dynamic templating and content structures (layouts, etc).

The current possibly content types are:

`'Paragraph', 'Header', 'SubHeader', 'ImageUrl', 'VideoUrl', 'AudioUrl', 'Content'`

All except `Content` should supply a `String` type as the `body` property.