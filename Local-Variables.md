# local variables

You can use #let API to declare local variables. The #let API takes an array as a paremeter, which has two elements:

The first parameter: the {{#let}} statement which assigns any value to a variable
The second parameter: the actual expression that will be evaluated

```js
const data = {
  families: [{
    location: "Wonderland",
    members: [{
      name: "Alice"
    }, {
      name: "Bob"
    }]
  }, {
    location: "Springfield",
    members: [{
      name: "Bart"
    }, {
      name: "Marge"
    }, {
      name: "Lisa"
    }, {
      name: "Homer"
    }, {
      name: "Maggie"
    }]
  }]
}
const template = {
  "rows": {
    "{{#each families}}": {
      "{{#let}}": [{
        "family_location": "{{location}}"
      }, {
        "{{#each members}}": {
          "type": "label",
          "text": "{{name}} in {{family_location}}"
        }
      }]
    }
  }
}
```
> Select and transform

```js
ST.select(template)
    .transform(data)
    .root();
```
> Get the result

```js
{
  "rows": [
    [
      {
        "type": "label",
        "text": "Alice in Wonderland"
      },
      {
        "type": "label",
        "text": "Bob in Wonderland"
      }
    ],
    [
      {
        "type": "label",
        "text": "Bart in Springfield"
      },
      {
        "type": "label",
        "text": "Marge in Springfield"
      },
      {
        "type": "label",
        "text": "Lisa in Springfield"
      },
      {
        "type": "label",
        "text": "Homer in Springfield"
      },
      {
        "type": "label",
        "text": "Maggie in Springfield"
      }
    ]
  ]
}
```

The local variable feature is important when you are using nested loops. You could use the $root variable to reach out of the current loop context, but this has limitations, because you can always only reach out to the root level.

By using the #let API, you can define a variable at any level of a loop and have it accessible from anywhere further down the loop WITHOUT using the $root variable.