### Create a new table

Select The Matrix Tab in the admin panel. 
You will see a list of all your current tables, a system table '_routes' is created on the first run of the plugin.

![manage-tables](https://f.cloud.github.com/assets/4363863/694008/75c400de-dca3-11e2-8348-3b72b520f6cb.png)


To create a new table, click 'Add Table' and a new panel will be made visible. It will ask you to fill in the table name and maximum number of records that the table will hold.

![add-table](https://f.cloud.github.com/assets/4363863/694015/aa541866-dca3-11e2-86e6-695141dd7f63.png)

Click on 'Fields: +' to add (more) fields to your table. You can add/edit/reorder fields after the table has been created.

![add-field](https://f.cloud.github.com/assets/4363863/694024/e2ef3b92-dca3-11e2-96e5-a6447faa4c35.png)

Once you are finished, click the 'Add Table' button below and your table will be created.

### Adding & Editing Fields

To add/modify/reorder the fields of an existing table, click on the table from the main tab and click 'Fields'.

![foo-fields](https://f.cloud.github.com/assets/4363863/694042/7e89d134-dca4-11e2-9029-f5a45a2779e1.png)

Clicking the + will add new fields; clicking 'x' will delete them. Drag the fields to order them as desired. Hit 'Edit Fields' at the bottom of the page to save the changes.

#### Field Properties

Depending on how you want a particular field to be used, you'll want to configure its properties accordingly. The properties help to give specific functionality to the fields from within The Matrix's management panels.

* **Name** - the name of the field, this should be just alphanumeric and dashes only. You can rename the field from this panel as well - renaming will fix the field name on all of your records.
* **Type** - The type of field, see below for field types. 
* **Label** - Label to be displayed on the input form.
* **Description** - A short description for your users to explain the field (turns up as a placeholder for the field).
* **Default** - default value for the field to take in the form (and given to the 'create record' function if the field is left empty).
* **Field Size** - width of the field column in the Matrix table view.
* **Cache** - whether or not the field values will be cached when queries are performed.
* **Visibility** - determines whether or not the field is visible in the form.
* **Table View** - determines whether or not the field is visible in the table view.
* **Class** - class given to the field for the form view (useful for structuring the form in the admin panel. Can take the values 'Normal', 'Metadata Window (Left)', 'Metadata Window (Right)', 'Left' or 'Right'.
* **Read Only** - determines whether or  not the field value can be changed from the form.

#### Field Types
* **text** - regular text field.
* **password** - encodes the value when saved using sha1 and values are hidden with *** in the field).
* **int** - numeric field.
* **email** - text field with HTML5 validation for email addresses.
* **url** - text field with HTML5 validation for URLs.
* **textlong** - longer text field (automatically takes a class that looks like a title in the admin panel (like Page Titles).
* **textarea** - textarea field (useful for larger amounts of data to be held).
* **tags** - textarea configured for tags.
* **slug** - text field that slugifies the content once the data is saved.
* **pages** - dropdown with the slug of the existing pages.
* **users** - dropdown with a list of the current GetSimple users.
* **template** - dropdown with a list of the current templates for the current theme.
* **themes** - dropdown with a list of the currently installed themes.
* **components** - dropdown with a list of the existing components.
* **datetimelocal** - datetime-local text field (easy date and time picking - replaced datepicker and datetimepicker).
* **dropdown** - dropdown takes values from another existing table. You must select a field column as well (the options will correspond to the column values).
* **dropdowncustom** - lets you define a custom dropdown list (you specify the options).
* **checkbox** - lets you define multiple options for checkboxes
* **bbcodeeditor** - gives a text editor (MarkItUp) geared for BBCode markup (useful for comments, forums, etc...)
* **wikieditor** - gives a text editor (MarkItUp) geared for Wiki markup
* **markdowneditor** - gives a text editor (MarkItUp) geared for Markdown (markup)
* **wysiwyg** - gives a rich HTML text editor (CKEditor)
* **codeeditor** - gives a code editor with syntax highlighting (CodeMirror)
* **imagepicker** - gives a 'Browse' button to let you pick images existing on the server (CKEditor)
* **filepicker** - gives a 'Browse' button to let you pick files existing on the server (CKEditor)