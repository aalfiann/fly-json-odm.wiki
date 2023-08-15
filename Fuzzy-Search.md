Fuzzy search is the process of finding strings that approximately match a given string. A fuzzy matching search algorithm will be able to find relevant strings even if your original string contains typo errors and misspellings.

## Usage
- [Simple Example](#simple-example)

### Simple Example
```js
const data = [
  {
    name: 'Betania Ivana Besoli Leiten',
    location: 'El Salvador'
  },
  {
    name: 'Alexandría DCastillo Gayubas',
    location: 'Bolivia'
  }
];

// Keys is like indexes and required for best result and performance.
const keys = ['name'];

const nosql = new FlyJson();
const result = nosql
  .set(data)
  // user misspelling by typing "als" but fuzzy search did corrected it.
  .fuzzySearch('als', keys)
  // execute
  .exec();

// output result
[
  {
    name: 'Alexandría DCastillo Gayubas',
    location: 'Bolivia'
  }
]
```

> [Back to top](#usage)
---