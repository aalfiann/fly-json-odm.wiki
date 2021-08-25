Below here is the example how you can use your logic as similar when you created `SQL Query` with `fly-json-odm`.

Most of query in below example is case sensitive. To make it case insensitive you have to set **false**.  
Ex: `.where('address', 'like', 'a', false)`.  
For more detail please see [Comparison Operators](https://github.com/aalfiann/fly-json-odm/wiki#comparison-operators).

### Table of Contents
- [Example Data](#example-data)
- [Basic Query](#basic-query)
- |-- [Select + Where](#select--where)
- |-- [Select + Where Between](#select--where-between)
- |-- [Select + Where Date Between](#select--where-date-between)
- |-- [Select + Where To Remove Empty Array](#select--where-to-remove-empty-array)
- |-- [Select + Where To Remove Empty Object](#select--where-to-remove-empty-object)
- |-- [Select + Where + And](#select--where--and)
- |-- [Select + Where + Or](#select--where--or)
- |-- [Select + Where + Multiple Or](#select--where--multiple-or)
- |-- [Select + Where + Or + Order By](#select--where--or--order-by)
- |-- [Select + Where + Or + Order By + Limit](#select--where--or--order-by--limit)
- |-- [Select + Where + Or + Order By + Limit + Offset](#select--where--or--order-by--limit--offset)
- |-- [Select + Where + Or + Order By + Pagination](#select--where--or--order-by--pagination)
- [Group Query](#group-query)
- |-- [Group By or with SUM](#group-by-or-with-sum)
- |-- [Select + Group By + SUM(stock) + Order By](#select--group-by--sumstock--order-by)
- |-- [Group Detail Nested](#group-detail-nested)
- [Join Query](#join-query)
- |-- [Join Merge Two Data Table](#join-merge-two-data-table)
- |-- [Join Merge Multiple Data Table](#join-merge-multiple-data-table)
- |-- [Join On Two Data Table](#join-on-two-data-table)
- |-- [Join On Two Data Table as Array](#join-on-two-data-table-as-array)
- |-- [Join On Multiple Data Table](#join-on-multiple-data-table)
- |-- [Join On Multiple Nested Data Table](#join-on-multiple-nested-data-table)
- [Advanced Query](#advanced-query)

### Example Data
Any queries below will use this example data json array.
```javascript
var data1 = [
    {user_id:1,name:'budi',age:10},
    {user_id:5,name:'wawan',age:20},
    {user_id:3,name:'tono',age:30}
];

var data2 = [
    {id:1,address:'bandung',email:'a@b.com'},
    {id:2,address:'jakarta',email:'c@d.com'},
    {id:3,address:'solo',email:'e@f.com'},
    {id:4,address:'solo, balapan',email:'g@h.com'},
    {id:5,address:'surabaya',email:'i@j.com'}
];

var data3 = [
    {id:1,bio:'I was born in bandung',phone:'a@b.com'},
    {id:2,bio:'I was born in jakarta',phone:'c@d.com'},
    {id:3,bio:'I was born in solo',phone:'e@f.com'},
    {id:4,bio:'I was born in semarang',phone:'g@h.com'},
    {id:5,bio:'I was born in surabaya',phone:'i@j.com'}
];

var data4 = [
    {brand:'Audi',color:'black',stock:32},
    {brand:'Audi',color:'white',stock:76},
    {brand:'Ferarri',color:'red',stock:8},
    {brand:'Ford',color:'white',stock:49},
    {brand:'Peugot',color:'white',stock:23}
];

var rangedata = [
    {id:1,name:'AAA',created:'2019-10-01 00:02:33'},
    {id:2,name:'BBB',created:'2019-10-02 01:52:53'},
    {id:3,name:'CCC',created:'2019-10-03 02:42:43'},
    {id:4,name:'DDD',created:'2019-10-04 03:32:13'},
    {id:5,name:'EEE',created:'2019-10-05 04:22:13'},
    {id:6,name:'FFF',created:'2019-10-06 05:12:33'},
    {id:7,name:'GGG',created:'2019-10-07 06:02:03'}
];

var dataEmptyArray = [
  { id: 1, level: 'medium', group: [{ category: 'Arcade' }] },
  { id: 3, level: 'hard', group: [] },
  { id: 5, level: 'easy', group: [{ category: 'Strategy' }] }
];

var dataEmptyObject = [
  { id: 1, level: 'medium', group: { category: 'Arcade' } },
  { id: 3, level: 'hard', group: {} },
  { id: 5, level: 'easy', group: { category: 'Strategy' } }
];
```

> [Back to top](#table-of-contents)

### Basic Query

#### Select + Where
```javascript
var data = nosql.set(data2)
  .select(['id','address'])
  .where('address','jakarta')
  .exec();
console.log(data);
```
similar in SQL Query
```sql
SELECT id, address 
FROM data2 
WHERE address = 'jakarta';
```

> [Back to top](#table-of-contents)

#### Select + Where Between
```javascript
var data = nosql.set(data1)
  .select(['user_id','name','age'])
  .where('age','>=','10')
  .where('age','<=','30')
  .exec();
console.log(data);
```
similar in SQL Query
```sql
SELECT user_id, name, age 
FROM data1 
WHERE age BETWEEN '10' AND '30';
```

#### Select + Where Date Between
It's recommended if your date is use number as Unix format. But if your date is string, you can make between with `where + function` like below this.
```javascript
var startDate = new Date("2019-10-01");
var endDate = new Date("2019-10-04");
var data = nosql.set(rangedata)
  .select(['id','name','created'])
  .where('created','function',function(value) {
    aDate = new Date(value);
    return aDate >= startDate && aDate <= endDate;
  })
  .exec();
console.log(data);
```
similar in SQL Query
```sql
SELECT id, name, created 
FROM rangedata 
WHERE date(created) BETWEEN '2019-10-01' AND '2019-10-04';
```

> [Back to top](#table-of-contents)


#### Select + Where to Remove Empty Array
Sometimes we want to get rid of any empty array.
```javascript
var data = nosql.set(dataEmptyArray)
  .select(['id','level','group'])
  .where('group','function',function(value) {
    return !nosql.isEmptyArray(value);
  })
  .exec();
console.log(data);
```

> [Back to top](#table-of-contents)

#### Select + Where to Remove Empty Object
Sometimes we want to get rid of any empty object.
```javascript
var data = nosql.set(dataEmptyObject)
  .select(['id','level','group'])
  .where('group','function',function(value) {
    return !nosql.isEmptyObject(value);
  })
  .exec();
console.log(data);
```

> [Back to top](#table-of-contents)

#### Select + Where + And
```javascript
var data = nosql.set(data2)
  .select(['id','address'])
  .where('address','like','a')
  .where('address','like','ba')
  .exec();
console.log(data);
```
similar in SQL Query
```sql
SELECT id, address 
FROM data2 
WHERE address LIKE '%a%' 
AND address LIKE '%ba%';
```

> [Back to top](#table-of-contents)

#### Select + Where + Or
```javascript
var data = nosql.set(data2)
  .select(['id','address'])
  .begin()
  .where('address','like','u')
  .or()
  .where('address','===','solo')
  .end()
  .exec();
console.log(data);
```
similar in SQL Query
```sql
SELECT id, address 
FROM data2 
WHERE address LIKE '%u%' 
OR address = 'solo';
```

> [Back to top](#table-of-contents)

#### Select + Where + Multiple Or
```javascript
var data = nosql.set(data2)
  .select(['id','address','email'])
  .begin()
  .where('address','like','u')
  .or()
  .where('address','===','solo')
  .or()
  .where('email','like','@')
  .end()
  .distinct()
  .exec();
console.log(data);
```
similar in SQL Query
```sql
SELECT id, address 
FROM data2 
WHERE address LIKE '%u%' 
OR address = 'solo'
OR email LIKE '%@%';
```

Note:
- Multiple OR in many different field could lead you many duplicate data result so you have to use `.distinct()`.
- Using `.distinct()` is slower because it will check all object values. If you know the unique field (ex. field **id** should be unique) then just use `.distinct('id')`. For more detail please see [Main Method](https://github.com/aalfiann/fly-json-odm/wiki#main-method). 

> [Back to top](#table-of-contents)

#### Select + Where + Or + Order By
```javascript
var data = nosql.set(data2)
  .select(['id','address'])
  .begin()
  .where('address','like','u')
  .or()
  .where('address','===','solo')
  .end()
  .orderBy('id',false)
  .exec();
console.log(data);
```
similar in SQL Query
```sql
SELECT id, address 
FROM data2 
WHERE address LIKE '%u%' 
OR address = 'solo' 
ORDER BY 'id' ASC;
```

> [Back to top](#table-of-contents)

#### Select + Where + Or + Order By + Limit
```javascript
var data = nosql.set(data2)
  .select(['id','address'])
  .begin()
  .where('address','like','u')
  .or()
  .where('address','===','solo')
  .end()
  .orderBy('id',false)
  .take(2)
  .exec();
console.log(data);
```
similar in SQL Query
```sql
SELECT id, address 
FROM data2 
WHERE address LIKE '%u%' 
OR address = 'solo' 
ORDER BY 'id' ASC 
LIMIT 2;
```

> [Back to top](#table-of-contents)

#### Select + Where + Or + Order By + Limit + Offset
```javascript
var data = nosql.set(data2)
  .select(['id','address'])
  .begin()
  .where('address','like','u')
  .or()
  .where('address','===','solo')
  .end()
  .orderBy('id',false)
  .skip(1)
  .take(2)
  .exec();
console.log(data);
```
similar in SQL Query
```sql
SELECT id, address 
FROM data2 
WHERE address LIKE '%u%' 
OR address = 'solo' 
ORDER BY 'id' ASC 
LIMIT 1,2;
```

> [Back to top](#table-of-contents)

#### Select + Where + Or + Order By + Pagination
Limit and Offset mostly use for pagination, but we have more simpler way to make a pagination
```javascript
var data = nosql.set(data2)
  .select(['id','address'])
  .begin()
  .where('address','like','u')
  .or()
  .where('address','===','solo')
  .end()
  .orderBy('id',false)
  .paginate(1,2)
  .exec();
console.log(data);
```

> [Back to top](#table-of-contents)

---
### Group Query
#### Group By or with SUM
At example above we are always use `select()`, but you are able to query without `select()` like this
```javascript
var data = nosql.set(data4)
  .groupBy('brand')
  .orderBy('brand')
  .exec();
console.log(data);
```
similar in SQL Query
```sql
SELECT * FROM data4 
GROUP BY brand 
ORDER BY brand ASC;
```

> [Back to top](#table-of-contents)

#### Select + Group By + Sum(stock) + Order By
```javascript
var data = nosql.set(data4)
  .groupBy('brand',['stock'])
  .orderBy('brand')
  .select(['brand','stock','item_count','average_stock'])
  .exec();
console.log(data);
```
similar in SQL Query
```sql
SELECT brand, sum(stock) AS 'stock', item_count, average_stock 
FROM data4 
GROUP BY brand 
ORDER BY brand ASC;
```
**Note:** 
- `select()` method is optional, so you are able to put `select()` on **first** or **tail** before `exec()`.
- `item_count` and `average_stock` is added automatically when you are using `groupBy` with `sumField`.

> [Back to top](#table-of-contents)

#### Group Detail Nested
This is for grouping data but the data detail will show as nested. This feature is not exists at mostly relation database engine, so I can not show you how the query is.
```javascript
var data = nosql.set(data4).groupDetail('brand').exec();
console.log(data);
```

> [Back to top](#table-of-contents)

---

### Join Query
#### Join Merge Two Data Table
```javascript
var data = nosql.set(data1).join('profile',data2)
  .merge('user_id','id')
  .exec();
console.log(data);
```

> [Back to top](#table-of-contents)

#### Join Merge Multiple Data Table
```javascript
var table = nosql.set(data1).join('profile',data2).merge('user_id','id').exec();
var data = nosql.set(table).join('bio',data3).merge('user_id','id').exec();
console.log(data);
```

> [Back to top](#table-of-contents)

---
#### Join On Two Data Table
```javascript
var data = nosql.set(data1).join('profile',data2).on('user_id','id').exec();
console.log(data);
```

> [Back to top](#table-of-contents)


#### Join On Two Data Table As Array
```javascript
var data = nosql.set(data1).join('profile',data2).on('user_id','id',false,false).exec();
console.log(data);
```
**Note:**  
- See at `.on('user_id','id',false,false)`, the third argument is false which mean the joined data will return as array and the fourth argument is false which mean the joined data array will be filtered by value of `'user_id'` and `'id'` as case incensitive (fourth argument is work for array only). `
- Join as Array is added since version **1.16.0**.

> [Back to top](#table-of-contents)

#### Join On Multiple Data Table
```javascript
var profile = nosql.set(data1).join('profile',data2).on('user_id','id').exec();
var data = nosql.set(profile).join('bio',data3).on('user_id','id').exec();
console.log(data);
```

> [Back to top](#table-of-contents)

#### Join On Multiple Nested Data Table
```javascript
var bio = nosql.set(data2).join('bio',data3).on('id','id').exec();
var data = nosql.set(data1).join('data',bio).on('user_id','id').exec();
console.log(data);
```
**Note:**
- JOIN in `fly-json-odm` will act like `LEFT JOIN` in SQL Query

> [Back to top](#table-of-contents)


### Advanced Query

We know that our query is limited, so for advanced query, you have to create your own custom function.  
Below here is the very common case for query searching in a quite bit complicated json array.

```js
const jsondata = [
  { id: 1, level: 'medium', team: [{ name: 'Giant' }, { name: 'suneo' }, { name: 'nobita' }] },
  { id: 3, level: 'hard', team: [{ name: 'giant2' }, { name: 'shizuka' }, { name: 'nobita' }] },
  { id: 5, level: 'easy', team: [{ name: 'nobita' }, { name: '2suneo' }] }
];

// We want to search team with name 'giant'.
// team value is an array with object, which is you can't just use IN LIKE or NOT IN LIKE.
const search = 'giant';

const nosql = new FlyJson();
const data = nosql.set(jsondata)
  .where('team', 'FUNCTION', function (value) {
    let found = false;
    for (let i = 0; i < value.length; i++) {
      if (value[i].name.toString().toLowerCase().indexOf(search) !== -1) {
        found = true;
      }
    }
    return found;
  })
  .exec();
```

Note: 
- You can not use `IN LIKE` or `NOT IN LIKE` query because that is not working if the array value is an object.
- You can just use `IN LIKE` or `NOT IN LIKE` if the team is an array string or an object.

> [Back to top](#table-of-contents)