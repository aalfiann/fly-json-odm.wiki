## Install using NPM
```bash
$ npm install fly-json-odm
```

### Usage
```javascript
const FlyJson = require('fly-json-odm');

var nosql = new FlyJson();

var data = [
    {user_id:1,name:'budi',age:10},
    {user_id:5,name:'wawan',age:20},
    {user_id:3,name:'tono',age:30}
];

// Synchronous
var result = nosql.set(data)
  .where('id',5)
  .exec();
console.log(result);

// Asynchronous
nosql.promisify((builder) => {return builder}).then((table) => {
  var result = table.set(data)
    .where('id',5)
    .exec();
  console.log(result);
});
```