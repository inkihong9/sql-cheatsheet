# sql-cheatsheet
my personal sql cheatsheet i'm updating as i review and learn more about sql

# Documenting is Important!!

`SELECT` - indicates which columns to return

* can select all columns with `SELECT * FROM ...`
* to select some of the columns, separate them by comma (e.g., `SELECT column_1, column_2, column_3 FROM ...`)

`FROM` - follows `SELECT` keyword (when selecting data), indicates which table to query

`ORDER BY` - sequences the records returned by query based on a specified column(s), can be in ascending or descending order

* use `ASC` or `DESC` to order by ascending or descending order
* by default (without specifying `ASC` or `DESC`) records are sorted in ascending order

`WHERE` - indicates the condition for a filter

* to create filters, it can be filtered by an operator (`=`, `>=`, `<=`, `!=`, etc.) or a wildcard (`%` and `_`) with `LIKE` operator
* when using wildcards, two of the most useful wildcards are `%` and `_`
  * `%` substitutes for any number of other characters
  * `_` only substitutes for one other character
  * see below table for example:

|pattern|example results that can be returned|
|----------|----------|
|`'a%'`|`apple123`, `art`, `a`|
|`'a_'`|`as`, `an`, `a7`|
|`'a__'`| `ant`, `add`, `a1c`|
|`'%a'`|`pizza`, `Z6ra`, `a`|
|`'_a'`|`ma`, `1a`, `Ha`|
|`'%a%'`|`Again`, `back`, `a`|
|`'_a_'`|`Car`, `ban`, `ea7`|

`LIKE` - used when applying wildcards to the filter, used with `WHERE` to search for a pattern in a column