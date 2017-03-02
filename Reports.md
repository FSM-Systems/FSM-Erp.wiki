### Report creation

Custom reports can be added to the app. There is a predefined route that accepts a series of parameters which will be used to build and print the report

```
/reports/print_report/rep_template/:rep_template/rep_name/:rep_name/view/:view/param_name/:param_name/param/:param

confirm_message: the message to display to user in confirmation dialog (optional, default text: Print Report?)
rep_template: the template to use for the report
rep_name: the name to display in the report
rep_view: the view (or table) to use in the database for the report data
param_name: the name of the column to filter in the view or table that returns data
param: the value to filer in param_name
``` 

#### Confirmation dialog
The confirmation dialog text can be customized with the attribute **confirm_message**. This will set the text in the confirm dialog. Useful when need to change the text for a different type of report print (eg. Reprint a report).
The default value if the attribute is not set is: **Print Report?**

#### How to build a report:

Create the view in the database that returns the required data for the report. The view has to contain all the reports data as we will filter it with a parameter in the route.

```
create view vw_stock_rep as
select id,item,description,qty from table
```

for example if we are creating reports for Good Issued Items, we will select all of them in the view as we will filter the one we want in the report from the route.

Add a button where you want to print report with **id="btn-print"** containing the following attributes:
```
rep_template="the report template in /reports/ folder" 

rep_name="the header/title of the report" 
(Example GOODS ISSUED NOTES or STOCK INVENTORY)

dbview="the view that provides data from the database" 
(from example view in this wiki: vw_stock_rep)

param_name="the column in the view used to filter the data" 
(Eg. id)

param="the actual value of the column required" 
(eg. 10, this will cause **where id=10** to be used in the view)
```
Example (PUG):
>button.btn.btn-warning(type="button" id="btn-print" rep_template="goods_issue_note" rep_name="GOODS ISSUE NOTE" dbview="vw_goods_issue_notes_print" param_name="ginid"  param=gin) CONFIRM AND PRINT GOODS ISSUE NOTE

Create the template for the report using PUG language. A **template.pug** file is included in the /reports/ directory. Copy and rename it, then edit it adding the required html.

The template will import the header and footers from the same director which contain a basic layout. These can be edited too, remember that they will change in **ALL** reports.

#### Action on report printing
Custom actions with jQuery can be added to the **.click()** even of the button in the template where the button is placed. 
In the page where the report print button is placed add a function called **report_extra_handler()**

**Do not add it in the jQuery $(document).ready() initializer as this has to be a GLOBAL function**

Example:
```
function report_extra_handler() {
	var ret;
	$.ajax({
		async: false, // To return values from nested function
		url: '/wh/goods_issue_note_confirm',
		data: {
			gin: "#{gin}",
		},
		success: function (data) {
			if (data == "OK") {
				$("#succesfull_db").slideDown().delay(600).slideUp();
				// Disable edit and delete buttons as we have saved the good issued note data@ and inputs
				$("#btn_del_#{gin}").attr("disabled", true);
				$("#btn_edit_#{gin}").attr("disabled", true);
				$("#t_#{gin}_txt").attr("disabled", true);
				$("#b_#{gin}_txt").attr("disabled", true);
				$("#nt_#{gin}").attr("disabled", true);
				ret = "OK"
			} else {
				alert(JSON.stringify(data));
				ret = "ERR"
			}
		}, 
		error: function () {
			$("#error_db").slideDown().delay(1000).slideUp();
		}		
	})
	return ret;
}
```

The library will check if the function exists. If it is found then the function will be executed before printing the report and if it returns **OK** then the printing will launch. The function has to always return **OK** in order to be successful and print. If any other value is returned the error will be displayed in an alert box.

If the function is not defined the report will print directly without evaluating the function.

#### Report Configuration
The **appconfig.js** file contains a section with configuration options for the reports:

```
config.report_logo = ''; The logo to print o the report. This can be different from the application logo
config.refprefix = 'FSM/***type***/***year***/***month***'; This is the format of the reference number on the report (printed on header)

It is used in header.pug and ***year*** is replaced with the year of the date of the current report, which come from a field **data** in the view and ***month*** will be replaced with the numeric month (like the year value) and ***type*** can be replace with the type of report (such as GIN.. goods issue note, GRN... goods received note etc).
```

You can customize this option but be sure to format the data in the report_header.pug file otherwise the app will fail.