File uploads are handled with the [Dropzone.js](www.dropzonejs.com) jQuery library.
The library is already included in the **addons/external_libraries.pug** file

To create a file upload element simply add the **.dropzone** class to it. To customize the default message add an element with **.dz-message** class and add text to it.

In order for the upload to work, include the dropzone.pug file in your template:

```
include addons/dropzone.pug
```
and add **id=btn-dropzone** to the element. See the sample code below.

The addon is configured to call the route:

```
/api/upload/file_upload/name/<filename> 
```

There are 3 attributes to configure in the element that has the **.dropzone** class in order for the upload to work.
```
uploadroute -> The route that will handle the file upload to the server
uploaddir -> Directory where to save the file
success_route -> Once the file upload is successful what route to call to do something with the file
```

The **success-route** attribute will load the route in the main **#workspace** div.

Sample (PUG style):

```
button.btn.btn-primary(id="btn-dropzone" type="button" accepted_extensions=".xls,.xlsx" uploadroute="excel_upload" uploaddir="uploads" success-route="/menu/import_from_excel_confirm")
    span.dz-message Select the Excel file to upload 

Upload the file to the /uploads directory, accepts only .xls and .xlsx (Excel) files. 
Once uploaded call the /menu/import_from_excel_confirm route to process the file.
Change the default text button to **Select the Excel file to upload**
```

The standard one is **file_upload** and this will place the uploaded file in the directory declared in the attribute **uploaddir** of the server. You can write your own route to handle the file as you prefer. The routes are located in the **/routes/uploadapi.js** file.