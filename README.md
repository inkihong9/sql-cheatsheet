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