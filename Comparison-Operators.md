### Comparison Operators
Here is the comparison operator to use with `.where(...args)`.  
Example:  
- `.where('address','jakarta')` - Default is `===`; Case Sensitive.
- `.where('address','!=','jakarta')` - Case Sensitive
- `.where('address','like','Jakarta',false)` - Case Insensitive.
- `.where('address','regex',/[a-j/)` - Support Regex.

|Name				  |Details|
|---				  |---|
|`=` or `==`  |Equality|
|`===`        |Strict Equality|
|`!=`         |Not Equals|
|`!==`        |Strict Not Equals|
|`>`          |Greater than|
|`>=`         |Greater than or equal|
|`<`          |Less than|
|`<=`         |Less than or equal|
|`IN`         |Checks if the value is within an array or object|
|`NOT`        |Not Equals (same as `!=`)|
|`LIKE`       |Search the value|
|`NOT LIKE`   |Search the value (opposite)|
|`REGEX`      |Regex search|