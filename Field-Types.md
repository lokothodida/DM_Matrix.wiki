The following Field types are available in TheMatrix. 

### int
This is used internally for the ID of the record. It should only accept Numbers. 

### text, textlong
This field accepts alpha-numeric text. 

### checkbox
A single checkbox entry. Values are saved as 0-Off, 1-On

### slug
This field accepts only the following characters, 'a-z', 'A-Z', '0-9' and '_' (underscore)
It is used to generate a slug type entry for the routing functions. 

### pages
Displays a dropdown of the current pages that exists in GetSimple. Can be used to link a record to a page. 

### templates
Displays a dropdown of the current template files available. Can be used to link a record to a particular template. 

### dropdown
When selected you will be presented with a dropdown of the existing Matrix Tables. Select a Table and then a field from that table. On the Record entry screen you will be presented with a dropdown of the records from that table. Values are saved as the ID of the record selected. 

### datepicker 
Displays a DatePicker dialog, values are saved in Unix Time format. 

### datetimepicker 
Displays a DatePicker dialog with extra options to select a time, values are saved in Unix Time format. 

### image
Displays a text box with a browse button. Click the 'Browse' to select an image from the system. A small thumbnail will be displayed as well as the location of the file. 

### filepicker
Same as above but for all file types. 

### textarea
A freeform textarea. Data is encoded before save.

### codeeditor
A CodeMirror textarea. Data is encoded before save. 

### wysiwyg
A CKeditor area. All options defined in GSCONFIG will be enabled. 


 