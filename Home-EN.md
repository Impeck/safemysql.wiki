# Class for Safe and Convenient MySQL Operations

## Introduction
This class was created to implement the following fundamental principles:
- **Query Security**
- **Database Operation Convenience**
- **Simplicity and Universality**

Unfortunately, the built-in PHP libraries provide inadequate security and do not offer convenience, forcing developers to write repetitive code hundreds of times. Various custom libraries either lack proper security, convenience, or are cumbersome components of heavyweight frameworks that require days of study.

That's why I decided to write a simple class that provides the necessary functionality and should be used to replace classic `mysql_query` and `mysql_fetch_array` functions.

The code is available on [GitHub](https://github.com/Impeck/safemysql/blob/master/src/SafeMySQL.php).

The main differences from existing libraries are:
- Support for typed placeholders.
- The `parse()` function that allows you to process placeholders not in the entire query at once but only in its parts.

These two differences provide guaranteed security combined with unparalleled flexibility.

### The main working principle is as follows:
Most operations are performed in a single line. In more complex cases, everything is done in an old-fashioned way - the query is manually assembled, BUT - using guaranteed safe placeholders.

## Security
Security is achieved by adhering to two basic rules:
1. Any dynamic data must only enter the query through placeholders.
2. Identifiers and keywords must be selected from a whitelist defined in our code.

At the moment, the library supports 6 placeholders. These are:

- `?s` ("string") - strings (including DATE, FLOAT, and DECIMAL).
- `?i` ("integer") - integers.
- `?n` ("name") - field and table names.
- `?p` ("parsed") - for inserting already processed parts of the query.
- `?a` ("array") - a set of values for IN (a string like 'a','b','c').
- `?u` ("update") - a set of values for SET (a string like `field`='value',`field`='value').

The first one is for adding strings and all data types equivalent to them. The second one is for integers. The third one is an identifier used for dynamically inserting field and table names into the query. It is required because the formatting rules for identifiers differ from those for strings. It is enclosed in backticks and escaped by doubling. The purpose of the fourth one is to insert already processed parts of the query.

The last two are introduced for convenience. Very often, you need to insert an array into an IN() operator. This can be cumbersome using classic methods but not with a placeholder; it is no harder than inserting a string. The presence of the `?u` placeholder allows you to get rid of dedicated `insert()` and `update()` methods, making queries more flexible.

If necessary, the set of placeholders can be easily expanded.

The only case not covered by placeholders is SQL operators, such as AND, DESC, and any others. If they are added to the query dynamically, they must be placed in the query only from a whitelist predefined in the script.

It should be noted that identifiers are also preferably added from a whitelist, especially when receiving data from the user, as the user may be denied access to certain table fields.

For such filtering, the `filterArray()` and `whiteList()` methods are used.

`filterArray()` removes from the array passed as the first parameter all elements that are not in the second array. It is used for filtering arrays passed to the ?u placeholder.

`whiteList()` simply checks the passed parameter for presence in the list of allowed values.

More details on their usage will be shown in examples.

## Convenience

Convenience is achieved through the following factors:

- Placeholders eliminate the need for manual escaping and typecasting.
- Placeholders take on routine functions for forming query parts, such as IN and SET.
- Helper methods that allow you to immediately get the desired result from the query without repeating the same code 100500 times.
- The `parse()` method allows flexible query formation by adding individual elements conditionally.

A helper is a function that takes on all the routine work of processing a query and immediately returns the desired result. In combination with placeholders, it allows you to reduce code by 3-5 times! For example, let's say we need to retrieve user information by name obtained from a GET request. The classic code would be like this:
```php
$name = mysql_real_escape_string($_GET['name']);
$result = mysql_query("SELECT * FROM users where name='$name'");
$user = mysql_fetch_array($result);
```

How is this done using a helper function? In a single line!
```php
$user = $db->getRow("SELECT * FROM users where name=?s", $_GET['name']);
```

The more complex our query, the greater the advantage.

The complete list of functions is provided below. They mainly differ in the type of returned result.

- `query($query,$param1,$param2, ...)` - returns a mysqli resource, analogous to mysqli_query.
- `getOne($query,$param1,$param2, ...)` - returns a scalar, the first element of the first row of the result.
- `getRow($query,$param1,$param2, ...)` - a one-dimensional array, the first row of the result.
- `getCol($query,$param1,$param2, ...)` - a one-dimensional array of scalars, a column of a table.
- `getAll($query,$param1,$param2, ...)` - a two-dimensional array, numerically indexed.
- `getInd($key,$query,$par1,$par2, ...)` - a two-dimensional array indexed by the values of the field specified in the first parameter.
- `getIndCol($key,$query,$par1,$par2, ...)` - an array of scalars indexed by the field from the first parameter. Invaluable for creating dictionaries in the form of key => value.

As you can see, the function names resemble those from PEAR::DB, but they do not match in everything. First of all, their number has been reduced, as the support for placeholders has made many artificial functions (like `limitQuery()` or `INSERT`) simply unnecessary, and the query syntax is more natural and flexible.

Convenience is also provided by a smart error handler that always specifies the exact location in the code where an error occurred.

## Simplicity and Universality
These are achieved by using just three elements - a set of placeholders, a set of helpers, and the `parse()` function - to solve an unlimited number of tasks without overloading the class with dozens of additional functions and parameters.