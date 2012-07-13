### Create a new table

Select The Matrix Tab in the admin panel. 
You will see a list of all your current tables, a system table '_routes' is created on the first run of the plugin. [See the routing page for more details...](https://github.com/n00dles/DM_Matrix/wiki/Routing)

To create a new table enter the table name and max number of records for the table. Max number of records allows you to restrict the number of records your users can create in a table. 

![add table](http://www.digimute.com/wikiimages/addtable.png)

### Adding Fields

Once you have created a table you need to add your fields. The table will not be active until you add some fields, to do this click on the first icon on the 'options' column 

![table info](http://www.digimute.com/wikiimages/tableinfo.png)

You will be presented with the Add Field Form. 

![add field](http://www.digimute.com/wikiimages/addfield.png)

Enter the following information for each of the form values. 

* Name - the name of the field, this should be just alphanumeric and underscores only. 
* Type - The type of field, see below for field types. 
* Label - Label to be displayed on the input form.
* Description - A short description for your users to explain the field
* Show in Table View - For some fields you can display the content in the front end table view. 

Click add to add the field to the table. 

To edit an existing field click the Edit Field button in the options column of the field. 

#### Field Types

* - int, integer, used for ID field
* - text, normal text box
* - textlong, full width Text Box
* - Checkbox, Checkbox.
* - slug, add a slug & title to the table
* - pages, a dropdown of the current Pages. 
* - templates, a dropdown of the current templates
* - dropdown, a dropdown that populates its values from another table. 
* - datepicker, a date picker field. 
* - datetimepicker, a date and time picker. 
* - image, an image selector field
* - filepicker, a file selector field
* - textarea, a plain textarea
* - codeeditor, a codemirror textarea
* - wysiwyg, a CKEditor enabled textarea. 

You can reorder your fields by drag/dropping them to the order you wish and clicking "Save Field Order"