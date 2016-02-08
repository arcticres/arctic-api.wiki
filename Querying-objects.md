The query language are a custom solution that we ended up adopting. It is modeled off SQL, but is a pretty limited vocabulary. To support the number of custom or calculated columns that Arctic uses (for example, each installation can add custom fields which are stored in a NoSQL like format) and for security reasons, we tried to create a query language that was agnostic about the underlying storage, supported any custom fields, and allowed for a simpler way to extract a subset of objects without having to enumerate everything. Hence the odd query language. It supports a lot of standard functionality in SQL for filtering (LIKE, IN, standard operators).

An example of a basic query filtering the list of persons is shown below, including a condition (only return users), two sort columns (alphabetically by last name than first name) and a row limit (return the first two rows after sorting):

```sql
isuser = TRUE ORDER BY namelast, namefirst LIMIT 0, 2
```

This can be run by using the static `query` function for the `\Arctic\Model\Person\Person` class, as follows:

```php
$persons = \Arctic\Model\Person\Person::query('isuser = TRUE ORDER BY namelast, namefirst LIMIT 0, 2');
foreach ($persons as $person) {
    // iterate over each person
}
```

Beyond basic conditions, more advanced queries can be expressed in a *functional* format. This is where the query language used deviates from traditional SQL. For example, the following query finds trips with one or more guests that start or or after 3 days before today and start on or before today using the special `daterelative` functional construct.

```sql
start.daterelative APPLY("count", 3, "direction", "past", "operator", "on-or-after") AND start.daterelative APPLY("operator", "on-or-before") AND guests >= 1
```