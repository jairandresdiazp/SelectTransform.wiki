# transform

Select a template or its subtree, and transform data with the selected template.

```js
ST.select(TEMPLATE).transform(DATA)

ST.select({
      "{{#each items}}": {
        "type": "label",
        "text": "{{name}}"
      }
    })
    .transform({
      items: [
        { id: 1, name: "Ja" },
        { id: 2, name: "Ka" },
        { id: 3, name: "La" }
      ]
    })
    .root();
```