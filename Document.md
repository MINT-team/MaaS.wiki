Document
====

The `Document` keyword defines the configuration of the Document object in a table. This is the element that most of all represents the concept of "document" as it is intended in a MongoDB database.
Its identity fields are:

* **label (optional)**: this attribute accepts a string. It contains the string that is going to be displayed as a title to the query result;
* **table (required)**: this attribute accepts a string. It contains the name of the MongoDB database Collection to which the query is going to make reference while gathering the content of the Document;
* **sortby (optional)**: this attribute accepts a string. It contains the name of the MongoDB database column that the query will use as a reference to sort the result;
* **order (optional)**: this attribute accepts a string with value `"asc"` o `"desc"`. It's the type of order for the sortby parameter:
	
 * `"asc"` means that the order will be ascending (this is also the default value);
 * `"desc"` means that the order will be descending.

* **query (optional)**: this attribute accepts a JSON object. It contains the parameters and the values on which to execute the query.

Its body fields are:

* **row (optional)**: this parameter accepts a string. It corresponds to the information of a row in the Document. Please view section *3.6.5 - Row configuration* of the *User Manual* for further explanation about this field;

* **action (optional)**: this parameter accepts a string. It contains the actions that can be invoked from the Document. Please view section *3.6.7 - Action configuration* of the *User Manual* for further explanation about this field.

The following code shows an example of Document configuration and two syntax variations that allow the creation of valid Documents.

```
Document ( 
        table: 'users',
        label: 'Users',
        sortby: 'surname',
        order: 'asc',
        query: {age : { $lt : 40}}
    ) {
        row(
            name: 'surname',
            label: 'Surname',
            type: 'string'
        )
        row(
            name: 'name',
            label: 'Name',
            type: 'string'
        )
        row(
            name: 'orders',
            label: 'Orders',
            type: 'number',
            transformation: function(val) { return val.length; }
        )
    }
```
Two types of independent `Document`:
```
    1)
        Identity:
            table | required
            label | optional
            sortby | optional
            order | optional | asc
            query | optional
        Body:
            row
            action | optional
    Row:
        Identity:
            name | required
            label | optional
            transformation | optional
            type | required
    
    2)
        Identity:
            table | required
            label | optional
            sortby | optional
            order | optional | asc
            query | optional
        Body:
            action | optional
```