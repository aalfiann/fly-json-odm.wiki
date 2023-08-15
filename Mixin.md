You can create your own function to work with fly-json-odm to extend its features.

**What is Mixin by definitions ?**  
In [object-oriented programming languages](https://en.wikipedia.org/wiki/Object-oriented_programming_language), a mixin (or mix-in)[[1]](https://en.wikipedia.org/wiki/Mixin#cite_note-:0-1)[[2]](https://en.wikipedia.org/wiki/Mixin#cite_note-:1-2)[[3]](https://en.wikipedia.org/wiki/Mixin#cite_note-:2-3)[[4]](https://en.wikipedia.org/wiki/Mixin#cite_note-:3-4) is a [class](https://en.wikipedia.org/wiki/Class_(computer_science)) that contains methods for use by other classes without having to be the parent class of those other classes. How those other classes gain access to the mixin's methods depends on the language. Mixins are sometimes described as being "included" rather than "inherited".

## Usage
- [Basic Example](#basic-example)
- [Advanced Example](#advanced-example)

### Basic Example
```js
const data = [{ name: 'abc' }, { name: 'def' }];

function removeFirstElement (self) {
  // get current list from nosql
  const data = self.list();
  // remove first element
  data.shift();
  // return with this new modified data;
  self.set(data);
}

const nosql = new FlyJson({
  // inject a new "test()" function
  test: () => {
    // which is execute your custom function above
    removeFirstElement(nosql);
  }
});

// Now you can use your custom function "test()" inside fly-json-odm.
const result = nosql.set(data).test().exec();

// output result
[{ name: 'def' }]
```