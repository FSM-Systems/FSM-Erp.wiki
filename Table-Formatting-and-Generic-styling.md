### Table formatting
Tables are declared with the bootstrap classes **table, table-condensed ..etc**. This will create a normal table. To add pagination to the table the jQuery Datatables plugin is used. Once the table has been created simply add:

```
include addons/datatable.pug
```

in the page and the library will automatically take care of formatting the table.

Helper class **.datatable-small** will reduce text size of table to 11px and table header to 12px.

### Element formatting

To format any other element use the normal bootstrap classes provided. (Eg. **.btn-sm .table-striped etc**)