CRUD in json array with `fly-json-odm`.  

### Table of Contents
- [Example Data](#example-data)
- [Insert](#insert)
- [Update](#update)
- [Modify](#modify)
- [Delete](#delete)

### Example Data
Any CRUD below will use this example data json array.
```javascript
var data2 = [
    {id:1,address:'bandung',email:'a@b.com'},
    {id:2,address:'jakarta',email:'c@d.com'},
    {id:3,address:'solo',email:'e@f.com'},
    {id:4,address:'solo, balapan',email:'g@h.com'},
    {id:5,address:'surabaya',email:'i@j.com'}
];

var data2insert = [
    {id:6,address:'madiun',email:'madiun@yahoo.com'},
    {id:7,address:'malang',email:'malang@gmail.com'}
];

var data2update = [
    {id:3,address:'solo',email:'solo@yahoo.com'},
    {id:4,address:'solo, balapan',email:'balapan@gmail.com'}
];

var data2modify = [
    {id:3,email:'solo@yahoo.com',about:'I was born in solo'},
    {id:4,email:'balapan@gmail.com',about:'Balapan city is the best',located:'Central Java'}
];
```

> [Back to top](#table-of-contents)

### Insert
```javascript
var data = nosql.set(data2)
  .insert({
    id:6,
    address:'madiun',
    email:'i@j.com'
  })
  .exec();

// test output
console.log(data);
// result
data2 = nosql.shallowClone(data);
console.log(data2);
```

### Insert Multiple
```javascript
var data = nosql.set(data2)
  .insertMany(data2insert)
  .exec();

// test output
console.log(data);
// result
data2 = nosql.shallowClone(data);
console.log(data2);
```

> [Back to top](#table-of-contents)

### Update
```javascript
var data = nosql.set(data2)
  .update('id',5,{
    address:'ponorogo',
    email:'xxx@gmail.com'
  })
  .exec();

// test output
console.log(data);
// result
data2 = nosql.shallowClone(data);
console.log(data2);
```

### Update Multiple
```javascript
var data = nosql.set(data2)
  .updateMany('id',data2update)
  .exec();

// test output
console.log(data);
// result
data2 = nosql.shallowClone(data);
console.log(data2);
```

> [Back to top](#table-of-contents)

### Modify
```javascript
var data = nosql.set(data2)
  .modify('id',5,{
    address:'ponorogo',
    email:'xxx@gmail.com',
    about:'Just ordinary programmer'
  })
  .exec();

// test output
console.log(data);
// result
data2 = nosql.shallowClone(data);
console.log(data2);
```

### Modify Multiple
```javascript
var data = nosql.set(data2)
  .modifyMany('id',data2modify)
  .exec();

// test output
console.log(data);
// result
data2 = nosql.shallowClone(data);
console.log(data2);
```

> [Back to top](#table-of-contents)

### Delete
```javascript
var data = nosql.set(data2)
  .delete('id',5).exec();

// test output
console.log(data);
// result
data2 = nosql.shallowClone(data);
console.log(data2);
```

### Delete Multiple
```javascript
var data = nosql.set(data2)
  .deleteMany('id',[5,2])
  .exec();

// test output
console.log(data);
// result
data2 = nosql.shallowClone(data);
console.log(data2);
```

> [Back to top](#table-of-contents)

**Note**  
- `Update`, `Modify` and `Delete` operations in `fly-json-odm` is rely on `unique key` for performance speed reason.
- `insert()`, `update()`, `modify()` and `delete()` operations above is for single row data.
- `update()` and `modify()` will act like `append` so the order will be changed and make sure the id must be unique or your data table will be broken.
- `updateMany()` and `modifyMany()` for multiple row data (support for single row data) and the order will not changed.
- You are not allowed to use `setMode('shallow')` for `modifyMany()` because multiple modify process required the object reference to keep the old data object. If we don't disable it, this will going to break your original data array.