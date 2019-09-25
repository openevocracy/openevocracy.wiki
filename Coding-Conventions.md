### Basis

coding convention from felixge: [https://github.com/felixge/node-style-guide](https://github.com/felixge/node-style-guide)

### Indentation

* Indentation is tab-based
* One tab indent equals 3 spaces

### Extensions/Variations

* Write key's in maps as **string** like `'name': 'foo'`, **not** `name: 'foo'`
* Always use **white space** in beginning and end of object, like `{ 'name': 'foo' }` or like `{ 'name': 'foo', 'color': 'red' }`

### Identification Numbers

* Id's are in camel case
* The last two letters are "Id" and the first part specifies the type
* Example: `userId`, `topicId`, etc.

### Variables

* **Variables** are in **camel case** notation, like `userName`
* **Promises** variables are in **underscore** notation, like `topic_promise` or `topicTitle_promise` (which then resolves to `topic` and `topicTitle` respectively)
* If a bluebird function (like `then`, `spread`, etc.) is written in a new line, the **dot is in the beginning** of that line (and not in the end of the last line) to indicate that this line belongs to a former promise

### Comments

* One line comments start with an **upper case** letter

```
// Some comment
code();
```

* Inline comments (after code) have **two white spaces** after the code and before `//` and start with a **lower case** letter

```
code();  // some comment
```

* **Every** function gets a multi line comment, where `@desc` is required, all other descriptive parts (like `@params` or `@return`) are optional.


```
/**
 * @desc: Describes the function
 */
function foo() {}
```

### Lambdas

* Always use lambdas, whenever a function is anonymous

### Responses

* Response variables are called `res`
