## Benchmark test for WHERE with 1 Million object.
Tested in:
- Ubuntu 18.04
- Core i7
- Ram 8Gb
- SSD
- Node v10.16.3
- NPM v6.12.0

Note:
- Result will be different depend on your machine.
- Benchmark in **browser** is available at [here](https://www.measurethat.net/Benchmarks/Show/6204/0/fly-json-odm).
---

**1. benchmark-sync.js**
```javascript
const FlyJson = require('fly-json-odm');
const nosql = new FlyJson();

var data = [];

var start = 1;
var end = 1000000;

console.log(new Date().toISOString().replace('T',' ').replace('Z','').substr(0,19));
console.log('Build '+end+' object datatable');

function buildObject() {
    return new Promise((resolve,reject) => {
        for(var i =start;i<=end;i++) {
            data.push({ id:i, name:'user_'+i });
        }
        resolve();
    });
}

buildObject().then(resolve => {
    console.log(new Date().toISOString().replace('T',' ').replace('Z','').substr(0,19));
    console.log(data.length+' object has been build');
    console.log('======');
    return resolve;
}).then(resolve => {
    console.log('Set '+data.length+' object into nosql table: '+new Date().toISOString().replace('T',' ').replace('Z','').substr(0,19));
    var time_start = Date.now();
    nosql.set(data);
    var time_end = Date.now();
    console.log('Total: '+ (time_end-time_start)+'ms');
    console.log('======');
    return resolve;
}).then(resolve => {
    console.log('Start where at: '+new Date().toISOString().replace('T',' ').replace('Z','').substr(0,19))
    var time_start = Date.now();
    var result = nosql.where('id',1000000).exec();
    var time_end = Date.now();
    console.log('Found at: '+new Date().toISOString().replace('T',' ').replace('Z','').substr(0,19));
    console.log('Result: '+JSON.stringify(result));
    console.log('Total: '+ (time_end-time_start)+'ms');
});
```
Result:
```bash
2019-10-23 18:11:57
Build 1000000 object datatable
2019-10-23 18:11:57
1000000 object has been build
======
Set 1000000 object into nosql table: 2019-10-23 18:11:57
Total: 1064ms
======
Start where at: 2019-10-23 18:11:58
Found at: 2019-10-23 18:11:58
Result: [{"id":1000000,"name":"user_1000000"}]
Total: 141ms
```

---

**2. benchmark-async.js**
```javascript
const FlyJson = require('fly-json-odm');
const nosql = new FlyJson();

var data = [];

var start = 1;
var end = 1000000;

console.log(new Date().toISOString().replace('T',' ').replace('Z','').substr(0,19));
console.log('Build '+end+' object datatable');

function buildObject() {
    return new Promise((resolve,reject) => {
        for(var i =start;i<=end;i++) {
            data.push({ id:i, name:'user_'+i });
        }
        resolve();
    });
}

buildObject().then(resolve => {
    console.log(new Date().toISOString().replace('T',' ').replace('Z','').substr(0,19));
    console.log(data.length+' object has been build');
    console.log('======');
    return resolve;
}).then(resolve => {
    nosql.promisify(builder => { return builder}).then(table => {
        console.log('Set '+data.length+' object into nosql table: '+new Date().toISOString().replace('T',' ').replace('Z','').substr(0,19));
        var time_start = Date.now();
        var result = table.set(data);
        var time_end = Date.now();
        console.log('Total: '+ (time_end-time_start)+'ms');
        console.log('======');
        return result;
    }).then(result => {
        console.log('Start where at: '+new Date().toISOString().replace('T',' ').replace('Z','').substr(0,19))
        var time_start = Date.now();
        var found = result.where('id',1000000).exec();
        var time_end = Date.now();
        console.log('Found at: '+new Date().toISOString().replace('T',' ').replace('Z','').substr(0,19));
        console.log('Result: '+JSON.stringify(found));
        console.log('Total: '+ (time_end-time_start)+'ms');
    });
});
```
Result
```bash
2019-10-23 18:14:32
Build 1000000 object datatable
2019-10-23 18:14:32
1000000 object has been build
======
Set 1000000 object into nosql table: 2019-10-23 18:14:32
Total: 1071ms
======
Start where at: 2019-10-23 18:14:33
Found at: 2019-10-23 18:14:33
Result: [{"id":1000000,"name":"user_1000000"}]
Total: 142ms
```