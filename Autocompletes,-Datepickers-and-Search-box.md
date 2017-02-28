### Autocompletes

This will create a dropdown on a **input type="text"** element containing data retrieved from the database.

Create the route in the routes/autocompletes.js file that returns label and value in JSON format in the autocomplete.js routes files. The search term is always passed as **term** with AJAx and can be accessed from the routes with **req.query.term**

A sample as follows:
```
// Get all the userid and user description in the login table
router.get('/users', function (req, res, next) {
	db.query("select ldescription as label, lid as value from login where ldescription ilike '%' || $1 || '%'", [req.query.term], function (err, result) {
		res.json(result.rows)
	})
})
```
The display element will have to be called like the name of the field with an added "\_txt" concatenated string after it.
The element for which we need an autocomplete is required to have the **.autocomplete** class added to it and the main element (with \_txt) has to have the class **.nodb** added to it otherwise the library will try and insert/update this into the database resulting in an error.

```
<input type="text" class="autocomplete nodb" ....>
```

Place a hidden field under the display element:

```
<input type="hidden" name="field_in_db" id="field_in_db">
```

Add an attribute to the input element called **ac-source**

```
<input type="text" ...... ac-source="\<name_of_the_route_in_autcompletes.js>">
```

The library will automatically take care of filling the name in the 

```
<input type="text" name="dbfield_txt" id="dbfield_txt"> 
```

and the correct id from the dropdown in

```
<input type="hidden" name="dbfield" id="dbfield">
```

field and the correct value in the 

```
<input name="xxxx" id="xxxx"> field automatically
```

For warehouse items there is a special class called **showunits** that will add the unit (kg,litres,set) to the selected item in the input element once the item has been selected.

You can then use the hidden element to update the database field in the table by following the update_db_field method (simply add the  **.update** class, the **col**, **colid**, and **colidval** attributes). The autocomplete function will trigger the **.change()** event automatically on the hidden field so the update can take place.

Do not use the \_txt field as this will send the text and make the update fail unless the field you are actually updating is of text or varchar type. If you are using foreign keys to identify the item then use the hidden input to trigger the update as the foreign key will be an integer value referencing the main table.

**Use autocompletes when data has to be pulled from the server. You can use \<select> elements only if you declare the options in the code.**

### Datepicker

To add a date picker to any input field add the **.datepicker** class. 

### Database Searchbox

Adding a searchbox to any table requires to include **views/addons/searchbox.pug** in the page and position where to apply the searchbox. A hidden input field has to be added on the page that defines the parameters of the search box as follows:

- id=searchparam defines this element as the parameters store
- searchtable=xxxx defines the table name in the database where to search the data from
- fields=xxx,yyy,zzz defines which fields the function will look for in the table for the searched term. Can be single or comma separated. The names have to match the fields in the database.
- value=foo the name of the page which we have to reload after the search is successfull.

The suggestion is to use views to show data in main oages as this will make things more clear. You can then reference the columns with human readable name and use them in the **fields** list easily.

Sample element creation code (pug template language style)
```
input(type="hidden" id="searchparam" value="in_stock_items" searchtable="vw_warehouse_stock" fields="widescription,wisku,wdescription,emdescription")
```