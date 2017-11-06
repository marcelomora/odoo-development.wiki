Fields are class property.

You need to import *fields* library ``from openerp import models, fields``.

Models have an attribute called **_fields** contains all fields declared into. You may also want to use the **fields_get()** function in order to query the fields list of a model.

In inheritance you can change only one attribute of the field.

* [Basic fields](#basic).
	* [Parameters](#parameters).
	* [Default value](#default).
	* [Inverse](#inverse).
* [Computed fields](#computed).
* [Related fields](#related).
* [Company-dependent fields](#company).
* [Basic field types](#types).
	* [Char](#char).
	* [Boolean](#boolean).
	* [Integer](#integer).
	* [Float](#float).
	* [Text](#text).
	* [Selection](#selection).
	* [Html](#html).
	* [Date](#date).
	* [Datetime](#datetime).
* [Relational field types](#relational).
	* [Many2one](#many2one).
	* [One2many](#one2many).
	* [Many2many](#many2many).
	* [Reference](#reference).
* [Incremental definition Inheritance](#inheritance).

<a name="basic"></a>
## Basic fields

```
class openerp.fields.Field(string=None, kwargs)
```

The field descriptor contains the field definition, and manages accesses and assignments of the corresponding field on records. The following attributes may be provided when instanciating a field:

```
name = fields.[Type](
	string='Name',                       # Optional label of the field
	help='Something about',              # Help for the field
	readonly=False,                      # Field will be readonly in views
	required=False,                      # Mandatory field
	index=False,                         # Force indexing in database
	default='fun_of_val',                # Default value for the field
	states={'done':[('readonly',True)]},
	groups=['base.group_user']           # Ids groups with access rights
	copy=True                            # Field should be copied with record
	oldname=oldname                      # Old field to be renamed
)
```
<a name="parameters"></a>
### Parameters:	

* **string**: the label of the field seen by users (string); if not set, the ORM takes the field name in the class (capitalized).
* **help**: the tooltip of the field seen by users (string)
* **readonly**: whether the field is readonly (boolean, by default False)
* **required**: whether the value of the field is required (boolean, by default False)
* **index**: whether the field is indexed in database (boolean, by default False)
* **default**: the default value for the field; this is either a static value, or a function taking a recordset and returning a value
* **states**: a dictionary mapping state values to lists of UI attribute-value pairs; possible attributes are: 'readonly', 'required', 'invisible'. 

> **Note**: Any state-based condition requires the state field value to be available on the client-side UI. This is typically done by including it in the relevant views, possibly made invisible if not relevant for the end-user.

|                 |        |           |         |         |
| --------------- | ------ | --------- | ------- | ------- |
| approved        | cancel | cancelled | close   | confirm | 
| confirmed       | done   | draft     | new     | open    | 
| opening_control | paid   | posted    | running | sent    |

* **groups**: comma-separated list of group xml ids (string); this restricts the field access to the users of the given groups only

> *Note:* Ids should be defined in /security/crm_request_security.xml

* **copy** (*bool*): whether the field value should be copied when the record is duplicated (default: True for normal fields, False for one2many and computed fields, including property fields and related fields)
* **oldname** (*string*): the previous name of this field, so that ORM can rename it automatically at migration

<a name="default"></a>
### Fields Defaults

Default is a keyword of a field, you can attribute it a value or a function:

```
name = fields.Char(default='A name')
name = fields.Char(default=a_fun)
#...
def a_fun(self):
    return self.do_something()
```

<a name="inverse"></a>
### Inverse key

The inverse key allows to trigger call of the decorated function when the field is written/”created”

> **See**: [*test_new_api*](https://github.com/odoo/odoo/blob/8.0/openerp/addons/test_new_api/models.py) module in github.

<a name="computed"></a>
## Computed fields

One can define a field whose value is computed instead of simply being read from the database. The attributes that are specific to computed fields are given below. To define such a field, simply provide a value for the attribute compute.

### Parameters:	

* **compute**: name of a method that computes the field
* **inverse**: name of a method that inverses the field (optional)
* **search**: name of a method that implement search on the field (optional)
* **store**: whether the field is stored in database (boolean, by default False on computed fields)

The methods given for compute, inverse and search are model methods. Their signature is shown in the following example:

```
upper = fields.Char(
	compute='_compute_upper',
    inverse='_inverse_upper',
    search='_search_upper'
)

@api.depends('name')
def _compute_upper(self):
    for rec in self:
        self.upper = self.name.upper() if self.name else False

def _inverse_upper(self):
    for rec in self:
        self.name = self.upper.lower() if self.upper else False

def _search_upper(self, operator, value):
    if operator == 'like':
        operator = 'ilike'
    return [('name', operator, value)]
```

The compute method has to assign the field on all records of the invoked recordset. The decorator openerp.api.depends() must be applied on the compute method to specify the field dependencies; those dependencies are used to determine when to recompute the field; recomputation is automatic and guarantees cache/database consistency. Note that the same method can be used for several fields, you simply have to assign all the given fields in the method; the method will be invoked once for all those fields.

By default, a computed field is not stored to the database, and is computed on-the-fly. Adding the attribute store=True will store the field’s values in the database. The advantage of a stored field is that searching on that field is done by the database itself. The disadvantage is that it requires database updates when the field must be recomputed.

The inverse method, as its name says, does the inverse of the compute method: the invoked records have a value for the field, and you must apply the necessary changes on the field dependencies such that the computation gives the expected value. Note that a computed field without an inverse method is readonly by default.

The search method is invoked when processing domains before doing an actual search on the model. It must return a domain equivalent to the condition: field operator value.

<a name="related"></a>
## Related fields

The value of a related field is given by following a sequence of relational fields and reading a field on the reached model. The complete sequence of fields to traverse is specified by the attribute

### Parameters:	

* **related**: sequence of field names

Some field attributes are automatically copied from the source field if they are not redefined: string, help, readonly, required (only if all fields in the sequence are required), groups, digits, size, translate, sanitize, selection, comodel_name, domain, context. All semantic-free attributes are copied from the source field.

By default, the values of related fields are not stored to the database. Add the attribute store=True to make it stored, just like computed fields. Related fields are automatically recomputed when their dependencies are modified.

<a name="company"></a>
## Company-dependent fields

Formerly known as ‘property’ fields, the value of those fields depends on the company. In other words, users that belong to different companies may see different values for the field on a given record.

### Parameters:	

* **company_dependent**: whether the field is company-dependent (boolean)

<a name="types"></a>
## Basic field types

### Char
Basic string field, can be length-limited, usually displayed as a single-line string in clients

```
class openerp.fields.Char(string=None, **kwargs)
```
**Parameters:**
* **size** (int):the maximum size of values stored for that field
* **translate** (bool): whether the values of this field can be translated

<a name="boolean"></a>
### Boolean

Store True or False values.

```
class openerp.fields.Boolean(string=None, **kwargs)
```

<a name="integer"></a>
### Integer

Store an integer value without NULL value support, if value is not set it returns 0.

```
class openerp.fields.Integer(string=None, **kwargs)
```

<a name="float"></a>
### Float

Store float value without NULL value support, if value is not set it returns 0.0 
If digits option is set it will use numeric type.

```
class openerp.fields.Float(string=None, digits=None, **kwargs)
```

The precision digits are given by the attribute

**Parameters:**

* **digits**: a pair (total, decimal), or a function taking a database cursor and returning a pair (total, decimal)

```
afloat = fields.Float('name', (32,32))
afloat = fields.Float(digits=(32, 32))
afloat = fields.Float(digits=lambda cr: (32, 32))
```

<a name="text"></a>
### Text

Very similar to Char but used for longer contents, does not have a size and usually displayed as a multiline text box.

```
class openerp.fields.Text(string=None, **kwargs)
```

**Parameters:**

* **translate**: whether the value of this field can be translated

<a name="selection"></a>
### Selection

Store text in database but propose a selection .widget. It induces no selection constraint in database. Selection must be set as a list of tuples or a callable that returns a list of tuples.

```
class openerp.fields.Selection(selection=None, string=None, **kwargs)
```

**Parameters:**

* **selection**: specifies the possible values for this field. It is given as either a list of pairs (value, string), or a model method, or a method name.
selection_add – provides an extension of the selection in the case of an overridden field. It is a list of pairs (value, string).

> *Note*: The attribute selection is mandatory except in the case of related fields or field extensions.

```
aselection = fields.Selection([('a', 'A')])
aselection = fields.Selection(selection=[('a', 'A')])
aselection = fields.Selection(selection='a_function_name')
```

<a name="html"></a>
### Html

Used to store HTML, provides an HTML widget.

```
class openerp.fields.Html(string=None, **kwargs)
```

<a name="date"></a>
### Date

Store date.

```
class openerp.fields.Date(string=None, **kwargs)
```

The field provides some helpers:
- **context_today**: returns current day date string based on time zone.
- **today returns**: current system date string.
- **from_string**: returns *datetime.date()* from string.
- **to_string**: returns date string from *datetime.date*.

```
>>> from openerp import fields
>>> adate = fields.Date()
>>> fields.Date.today()
'2014-06-15'
>>> fields.Date.context_today(self)
'2014-06-15'
>>> fields.Date.context_today(self, timestamp=datetime.datetime.now())
'2014-06-15'
>>> fields.Date.from_string(fields.Date.today())
datetime.datetime(2014, 6, 15, 19, 32, 17)
>>> fields.Datetime.to_string(datetime.datetime.today())
'2014-06-15
```

<a name="datetime"></a>
### Datetime

Store date and time

```
class openerp.fields.Datetime(string=None, **kwargs)
```

The field provide some helpers:
- **context_timestamp**: returns current day date string based on time zone.
- **now**: returns current system date string.
- **from_string**: returns *datetime.date()* from string.
- **to_string**: returns date string from *datetime.date*

```
>>> fields.Datetime.context_timestamp(self, timestamp=datetime.datetime.now())
datetime.datetime(2014, 6, 15, 21, 26, 1, 248354, tzinfo=<DstTzInfo 'Europe/Brussels' CEST+2:00:00 DST>)
>>> fields.Datetime.now()
'2014-06-15 19:26:13'
>>> fields.Datetime.from_string(fields.Datetime.now())
datetime.datetime(2014, 6, 15, 19, 32, 17)
>>> fields.Datetime.to_string(datetime.datetime.now())
'2014-06-15 19:26:13'
```

<a name="relational"></a>
## Relational field types

<a name="many2one"></a>
### Many2one

Store a relation against a co-model.

```
class openerp.fields.Many2one(comodel_name=None, string=None, **kwargs)
```

The value of such a field is a recordset of size 0 (no record) or 1 (a single record).

**Parameters:**

* **comodel_name**: name of the target model (string)
* **domain**: an optional domain to set on candidate values on the client side (domain or string)
* **context**: an optional context to use on the client side when handling that field (dictionary)
* **ondelete**: what to do when the referred record is deleted; possible values are: 'set null', 'restrict', 'cascade'
* **auto_join**: whether JOINs are generated upon search through that field (boolean, by default False)
* **delegate**: set it to True to make fields of the target model accessible from the current model (corresponds to _inherits)

> **Note:** The attribute comodel_name is mandatory except in the case of related fields or field extensions.


**Examples**

```
arel_id = fields.Many2one('res.users')
arel_id = fields.Many2one(comodel_name='res.users')
```

<a name="one2many"></a>
### One2many

Store a relation against many rows of co-model.

```
class openerp.fields.One2many(
						comodel_name=None, 
						inverse_name=None, 
						string=None, 
						**kwargs
					)
```

One2many field; the value of such a field is the recordset of all the records in comodel_name such that the field inverse_name is equal to the current record.

**Parameters:**

* **comodel_name:** name of the target model (string)
* **inverse_name:** name of the inverse Many2one field in comodel_name (string)
* **domain:** an optional domain to set on candidate values on the client side (domain or string)
* **context:** an optional context to use on the client side when handling that field (dictionary)
* **auto_join:** whether JOINs are generated upon search through that field (boolean, by default False)
* **limit:** optional limit to use upon read (integer)

> **Note:** The attributes comodel_name and inverse_name are mandatory except in the case of related fields or field extensions.

**Examples:**

```
arel_ids = fields.One2many('res.users', 'rel_id')
arel_ids = fields.One2many(comodel_name='res.users', inverse_name='rel_id')
```

<a name="many2many"></a>
### Many2many

Store a relation against many2many rows of co-model

```
class openerp.fields.Many2many(
	comodel_name=None, 
	relation=None, 
	column1=None, 
	column2=None, 
	string=None, 
	**kwargs
)
```

Many2many field; the value of such a field is the recordset.

**Parameters:**

* **comodel_name**: name of the target model (string)

> **Note:** The attribute comodel_name is mandatory except in the case of related fields or field extensions.

**Parameters:**
* **relation:** optional name of the table that stores the relation in the database (string)
* **column1:** optional name of the column referring to “these” records in the table relation (string)
* **column2:** optional name of the column referring to “those” records in the table relation (string)

> **Note:** The attributes relation, column1 and column2 are optional. If not given, names are automatically generated from model names, provided model_name and comodel_name are different!

**Parameters:**

* **domain**: an optional domain to set on candidate values on the client side (domain or string)
* **context**: an optional context to use on the client side when handling that field (dictionary)
* **limit**: optional limit to use upon read (integer)

**Examples**

```
arel_ids = fields.Many2many('res.users')
arel_ids = fields.Many2many(comodel_name='res.users',
							relation='table_name',
							column1='col_name',
							column2='other_col_name')	
```

<a name="reference"></a>
### Reference

Store an arbitrary reference to a model and a row.

``` 
class openerp.fields.Reference(selection=None, string=None, **kwargs)
```

**Examples:**

```
aref = fields.Reference([('model_name', 'String')])
aref = fields.Reference(selection=[('model_name', 'String')])
aref = fields.Reference(selection='a_function_name')
```

<a name="inheritance"></a>
## Incremental definition (Inheritance)

A field is defined as class attribute on a model class. If the model is extended (see Model), one can also extend the field definition by redefining a field with the same name and same type on the subclass. In that case, the attributes of the field are taken from the parent class and overridden by the ones given in subclasses.

For instance, the second class below only adds a tooltip on the field state:

```
class First(models.Model):
    _name = 'foo'
    state = fields.Selection([...], required=True)

class Second(models.Model):
    _inherit = 'foo'
    state = fields.Selection(help="Blah blah blah")
```
