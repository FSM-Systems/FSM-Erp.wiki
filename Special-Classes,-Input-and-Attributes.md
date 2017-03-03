### Classes for FSM-Erp

**\<input type="hidden" name="dbtable">**: defines which table we are going to update when updating/inserting

**.update**: Applied to input elements will trigger updates of the element to the bound database value. 
Attributes for this class:
- col: the column to update in the database
- colid: the column name that is primary key in the table we are updating
- colidval: the value of the primary key that refers to the row we want to update

**.btn-delete**: Defines the element as a delete button (action only), styling has to be applied too.
Attributes for this class:
- dbcolid: the column name that is primary key in the table we are deleting from
- dbcolidval: the value of the primary key that refers to the row we want to delete

**.btn-insert**: Defines the element as an insert button for the form. The button will then serialize data from a form named **frmnewitem** in the same page
The form will have to include the following hidden inputs:
```
<input type="hidden" id="dbtable" value="table_to_insert_in_db">
```
The table where we want to insert
```
<input type="hidden" id="returnid" value="serial_id_of_the_table">
```
The primary key column name, this is used to confirm the insert
```
<input type="hidden" name="user_field_in_table" id="user_field_in_table" value=session.user_id>
```
The user record in the table. This is a field that stores the system user id that has done the insert.

**.autocomplete**: Adds an autocomplete to the input
Attributes for this class:
- ac-source: the route that sends JSON data back to the autocomplete (the dropdown data)
Extra inputs:
For the autocomplete to work we need to add a hidden input after the element for autocomplete that will store the id of the selected item in the list. This is then used to update the table in the database

```
<input type="hidden" name="dbfield" id="dbfield">
```

**.nodb**: Defines a column that must not be inserted into the database table. The value will be discarded from the query but will be visible in the template. Used with the insert_db route.

**.size-* (30,50,80,100)** sets the width of an element

**.padding-* (5,10,15)** set padding on an element (div)

**.height-* (20,20,80,200)** set height of element

**.datatable-small** Applied only to tables sets the font of the headers (th) to 12px and the font of the body (td) to 11px.


