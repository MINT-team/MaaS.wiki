Dashboard
====

The `Dashboard` keyword creates a new Dashboard object. Al the other configurations will derive from it. The fundamental unit of a Dashboard is the row, just like in a table structure. In each row various objects can be placed (apart from other Dashboards), each inserted object defines a column in the row. The Dashboard, if used, must be the first element of a DSL configuration.
Its identity field is:

* **label (optional)**: this attribute accepts a string. It contains the string that is going to be displayed as a title to the Dashboard view;

Its body fields are:
* **row (optional)**: this is a special parameter, different from the `row` described in section *3.6.5 - Row configuration* of the *User Manual*. It corresponds to the information that has to be displayed in a row of the Dashboard and its content has to be defined through the language components:
	
 * `Cell`;
 * `Document`;
 * `Collection`.

* **action (optional)**: this parameter accepts a string. It contains the actions that can be invoked from the Dashboard. Please view section *3.6.7 - Action configuration* of the *User Manual* for further explanation about this field.

The following code shows an example of Dashboard configuration and the syntax that allows the creation of valid Dashboards.

```
Dashboard(
        label: "Dashboard"
    )
    {
        row(
            Document(
                table: "prova"
            )
            {
                row(
                    name: "email",
                    type: "string",
                    label: "Email"
                )
            }
            Document(
                table: "prova"
            ){
            }
        )
        row(
            Document(
                table: "prova"
            ){
            }
            Collection(
                table: "users"
            ){
            }
            Cell(
                type: "string"
            ){
            }
        )
        action(
            Export: "json"
        )
    }
```
Dashboard structure:
```
    Dashboard(
        label | optional
    ){
        row | optional
    }
    
    Row(
        Cell() | optional
        Document() | optional
        Collection() | optional
    )

```