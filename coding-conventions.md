### Basis

coding convention from felixge: [https://github.com/felixge/node-style-guide](https://github.com/felixge/node-style-guide)

### Extensions/Variations

* Write key's in maps as string like `'name': 'foo'`, not `name: 'foo'`
* If an object contains one element only, **skip** white space in beginning and end, like `{'name': 'foo'}`
* If an object contains multiple elements, **use** white space in beginning and end, like `{ 'name': 'foo', 'color': 'red' }`

### Identification Numbers

* Id's are in camel case
* The last two letters are "Id" and the first part specifies the type
* Example: `userId`, `topicId`, etc.

### Variables

* Variables are in camel case notation, like `userName`

### Promises

* Promises variables are in underscore notation, like `topic_promise`
* If a bluebird function (like `then`, `spread`, etc.) is written in a new line, the dot is in the beginning of that line (and not in the end of the last line) to indicate that this line belongs to a former promise

### Responses

* Response variables are called `res`
