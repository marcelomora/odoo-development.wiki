## CRUD

### create(vals) → record

Creates a new record for the model.

The new record is initialized using the values from vals and if necessary those from default_get().

#### Parameters

* **vals** (*dict*): values for the model’s fields, as a dictionary:

```
	{'field_name': field_value, ...}
```

> **Note**: only fields with attribute *required* are mandatory
> **See**: *write()* for details

#### Returns:	

* new record created

#### Raises:	

* **AccessError**
	* if user has no create rights on the requested object
	* if user tries to bypass access rules for create on the requested object
* **ValidateError**:
	* if user tries to enter invalid value for a field that is not in selection
* **UserError**
	* if a loop would be created in a hierarchy of objects a result of the operation (such as setting an object as its own parent)

#### Examples

```
	# Create from model
	base = self.create({'inherit_id': None, 'arch': '<qweb/>'})
``` 

```
	# Create from controller
    model = request.env['module_name.model_name'].sudo().create(
    	{'fild_name': field_value}
	)
```

#### Internal definition

It's defined in *models.py* and the code begins like following:

```
	#
    # TODO: Should set perm to user.xxx
    #
    @api.model
    @api.returns('self', lambda value: value.id)
    def create(self, vals):
		...
```
	
### browse([ids]) → records

Returns a recordset for the ids provided as parameter in the current environment.

Can take no ids, a single id or a sequence of ids.

#### Example

```
	self.browse(self.v2).toggle()
```

###	unlink()

Deletes the records of the current set

#### Raises:	

* **AccessError**
	* if user has no unlink rights on the requested object
	* if user tries to bypass access rules for unlink on the requested object
* **UserError**
	* if the record is default property for other records

### write(vals)

Updates all records in the current set with the provided values.

#### Parameters:	

* **vals** (*dict*):
	* fields to update and the value to set on them e.g:

```
	{'foo': 1, 'bar': "Qux"}
```

	* will set the field foo to 1 and the field bar to "Qux" if those are valid (otherwise it will trigger an error).

#### Raises:	

* **AccessError**
	* if user has no write rights on the requested object
	* if user tries to bypass access rules for write on the requested object
* **ValidateError**
	* if user tries to enter invalid value for a field that is not in selection
* **UserError**
	* if a loop would be created in a hierarchy of objects a result of the operation (such as setting an object as its own parent)


* For numeric fields (Integer, Float) the value should be of the corresponding type
* For Boolean, the value should be a bool
* For Selection, the value should match the selection values (generally str, sometimes int)
* For Many2one, the value should be the database identifier of the record to set
* Other non-relational fields use a string for value

> Danger for historical and compatibility reasons, Date and Datetime fields use strings as values (written and read) rather than date or datetime. These date strings are UTC-only and formatted according to openerp.tools.misc.DEFAULT_SERVER_DATE_FORMAT and openerp.tools.misc.DEFAULT_SERVER_DATETIME_FORMAT


* One2many and Many2many use a special “commands” format to manipulate the set of records stored in/associated with the field. This format is a list of triplets executed sequentially, where each triplet is a command to execute on the set of records. Not all commands apply in all situations. Possible commands are:
	* **(0, _, values)** -> adds a new record created from the provided value dict.
	* **(1, id, values)** -> updates an existing record of id id with the values in values. Can not be used in create().
	* **(2, id, _)** -> removes the record of id id from the set, then deletes it (from the database). Can not be used in create().
	* **(3, id, _)** -> removes the record of id id from the set, but does not delete it. Can not be used on One2many. Can not be used in create().
	* **(4, id, _)** -> adds an existing record of id id to the set. Can not be used on One2many.
	* **(5, _, _)** -> removes all records from the set, equivalent to using the command 3 on every record explicitly. Can not be used on One2many. Can not be used in create().
	* **(6, _, ids)** -> replaces all existing records in the set by the ids list, equivalent to using the command 5 followed by a command 4 for each id in ids. Can not be used on One2many.

> **Note:** Values marked as _ in the list above are ignored and can be anything, generally 0 or False.

### read([fields])

Reads the requested fields for the records in self, low-level/RPC method. In Python code, prefer browse().

#### Parameters:

* **fields** list of field names to return (default is all fields)

#### Returns:
* a list of dictionaries mapping field names to their values, with one dictionary per record

#### Raises

* **AccessError:** if user has no read rights on some of the given records

## Research

### search(args[, offset=0][, limit=None][, order=None])

Searches for records based on the args search domain.
 
#### Parameters:	
* **args**: A search domain. Use an empty list to match all records.
* **offset** (int): number of results to ignore (default: none)
* **limit** (int): maximum number of records to return (default: all)
* **order** (str): sort string

#### Returns:	

* at most limit records matching the search criteria

#### Raises

* **AccessError:** if user tries to bypass access rules for read on the requested object.

### search_count(args) → int

Returns the number of records in the current model matching the provided domain.

### name_search(name='', args=None, operator='ilike', limit=100) → records

Search for records that have a display name matching the given name pattern when compared with the given operator, while also matching the optional search domain (args).

This is used for example to provide suggestions based on a partial value for a relational field. Sometimes be seen as the inverse function of name_get(), but it is not guaranteed to be.

This method is equivalent to calling search() with a search domain based on display_name and then name_get() on the result of the search.

#### Parameters:	

* **name** (str): the name pattern to match
* **args** (list): optional search domain (see search() for syntax), specifying further restrictions
* **operator** (str): domain operator for matching name, such as 'like' or '='.
* **limit** (int): optional max number of records to return

#### Returns:	

list of pairs (id, text_repr) for all matching records.

<br />
<br />
<br />
<br />
<br />
---

(to be continued...)