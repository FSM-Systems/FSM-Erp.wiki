### Drag and drop sorting

Drag and drop can be added to any table that has the **.table** class. To use drag and drop ordering add the addon to the template.

```
include addons/sort_order_scripts
```

The table has to be properly formatted as:

```
table.table.table-striped
  thead
    th
      td....
  tbody
    tr
      td....
``` 

One of the columns has to include a hidden input with a **.order** class which will be used to setup and save the ordering in the database table. The database table has to container an integer column where the ordering will be saved/updated:

```
input.order(type="hidden" value=m.morder colid="mid" colidval=m.mid col="morder")

colid is the primary key name of the table in the database that contains the ordering column.
colidval is the primary key value of the line ordered which comes from the route
col is the name of the column in the database able that contains the actual ordering value
```

Note: we do not have to add the **.update** class as the ordering addon will automatically send the update to the database once the stop event has fired.