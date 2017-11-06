A domain is a list of criteria, each criterion being a triple (either a list or a tuple) of (field_name, operator, value) where:

```python
[(field_name, operator, value)]
```

- **field_name** (*str*)
a field name of the current model, or a relationship traversal through a `Many2one` using dot-notation e.g. `'street'` or `'partner_id.country'`

- **operator** (*str*)
an operator used to compare the `field_name` with the `value`. Valid operators are:

- **value**:
variable type, must be comparable (through operator) to the named field

>  Official documentation:
>  [https://www.odoo.com/documentation/8.0/reference/orm.html#domains](https://www.odoo.com/documentation/8.0/reference/orm.html#domains)

## Comparison operators


| Description               | PY        | XML              | Notes |
| ------------------------- | --------- |----------------- | ----- |
| equals to                 | =         | =                |       |
| not equals to             | !=        | &amp;lt;&amp;gt; |       |
| greater than              | >         | &amp;gt;         |       |
| greater than or equal to  | >=        | &amp;gt;=        |       |
| less than                 | <         | &amp;lt;         |        |
| less than or equal to     | <=        | &amp;lt;=        |       |
| unset or equals to        | =?        | =?               | unset or equals to (returns true if value is either None or False, otherwise behaves like =) |
| matches value             | =like     | =like            | matches field_name against the value pattern. An underscore _ in the pattern stands for (matches) any single character; a percent sign % matches any string of zero or more characters. |
| matches %value%           | like      | like             | matches field_name against the %value% pattern. Similar to =like but wraps value with ‘%’ before matching |
| doesn’t match %value%     | not like  | not like         | doesn’t match against the %value% pattern |
| case insensitive like     | ilike     | ilike            |       |
| case insensitive not like | not ilike | not ilike        |       |
| case insensitive =like    | =ilike    | =ilike           |       |
| equal to any of           | in        | in               | is equal to any of the items from value, value should be a list of items |
| unequal to all of         | not in    | not in           |       |
| child of                  | child_of  | child_of         | Takes the semantics of the model into account (i.e following the relationship field named by _parent_name).  |

## Combining logical expresions

| Description   | PY      | Aridad | Notes |
| ------------- | ------- |------- | ----- |
| Logical AND   |  &      |   2    | default operation to combine criteria following one another. Arity 2 (uses the next 2 criteria or combinations). |
| logical OR    |  &#x7C; |   2    |       |
| logical NOT   |  !      |   1    |       |
