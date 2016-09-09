Collection
====

The `Collection` keyword creates a new Collection object. The way information shall be displayed in a visualization page will be derived from it.
Its identity fields are:

* **label (optional)**: this attribute accepts a string. It contains the string that is going to be displayed as a title to the query result;
* **table (required)**: this attribute accepts a string. It contains the name of the MongoDB database Collection to which the query is going to make reference;
* **sortby (optional)**: this attribute accepts a string. It contains the name of the MongoDB database column that the query will use as a reference to sort the result;
* **order (optional)**: this attribute accepts a string with value `"asc"` o `"desc"`. It's the type of order for the sortby parameter:
	
 * `"asc"` means that the order will be ascending (this is also the default value);
 * `"desc"` means that the order will be descending.

* **query (optional)**: this attribute accepts a JSON object. It contains the parameters and the values on which to execute the query.

Its body fields are:

* **column (optional)**: this parameter accepts a string. It corresponds to the information of a column in the Document. Please view section *3.6.6 - Column configuration* of the *User Manual* for further explanation about this field;

* **action (optional)**: this parameter accepts a string. It contains the actions that can be invoked from the Document. Please view section *3.6.7 - Action configuration* of the *User Manual* for further explanation about this field.

The following code shows an example of Collection configuration and some syntax variations that allow the creation of valid Collections. The syntax for the creation of internal Documents (which are constituted inside another Collection) is also shown.

```
Collection(
    table: "customers",
    label: "JuniorCustomers",
    ---------id: "Junior",
    ---------Weight:"0",
    perpage: "20",
    sortby: "surname",
    order: "asc",
    query: {age: {$lt: 40}}
) {
    column(
        name: "3"
    )
    action(
        Export: "true",
        SendEmail: "true"
    )
    column(
        name: "4"
    )
    Document(
        table: "prova"
    ){
        row(
            name: "asd"
        )
        action(
            SendEmail: "true"
        )
    }   
    column(
        name: "5"
    )
}
```

Two types of Collection:
 
```   
    1)
        Identity:
            table | required
            label | optional
            sortby | optional
            query | optional
            order | optional
            perpage | optional
        Body:
            action | optional
            column | optional
        
    2)
        Identity:
            table | required
            label | optional
            sortby | optional
            query | optional
            order | optional
            perpage | optional
        Body:
            action | optional
            column | optional
            document
            
        Column:
            name | required
            selectable | optional | false
            sortable | optional | false
            type | required | false
            label | optional
            transformation | optional
```

Two types of Document inside a Collection (if defined):

```
    1)
        Identity:
            populate | optional
        Body:
            row
    Row:
        Identity:
            name | required
            label | optional
            transformation | optional
            type | required
            
    2)
        Identity:
            populate | optional
        Body:
            empty
```