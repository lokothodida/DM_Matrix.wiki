Below is a list of the available front-end functions for you to use from TheMatrix and TheMatrixExtended classes.

### Tables
#####   TheMatrix::createTable($table, $fields, $maxrecords, $id)

This function allows you to build the main structure that will hold your data: the table. The table is made up of several important components:
* The 'name' (identifies the table in the overall schema by The Matrix and is called upon for queries (so keep the name simple and avoid special characters)
* The 'maxrecords':  maximum number of records that the table can hold before stopping new record creation (set to 0 to make it unlimited)
* The 'id': the unique identifier given to each newly created record - this starts off on 0 but increments with each new record. This setting is here primarily for restoring backed up tables to their original state, in turn fixing the id counter to what it was before.
* The fields:  the various data types that your records will be able to take (e.g. a title may be 'text', a date may be 'datetimelocal', an integer may be 'int', etc...) This parameter must be an array. Said array will be of the following structure in order to successfully build all of your fields in the desired order:
     
``` haxes 
  $fields = array(
    // each field requires an array of the following structure)
    array(
      'name'       => 'your-field-name',         // name of your field (MANDATORY - avoid spaces or special characters)
      'type'       => 'yourfieldtype',           // type of field (MANDATORY - choose from the available options (visible in the dropdown))
      'desc'       => 'Your field description',  // description for field -- becomes placeholder for field content (OPTIONAL)
      'label'      => 'Your field label',        // label that appears in forms (OPTIONAL)
      'default'    => 'Default content',         // default content that will fill the field when a record is created (OPTIONAL)
      'cacheindex' => '1',                       // dictates whether the field's value will be cached when performing the query (OPTIONAL. Takes value 0 for no and 1 for yes) 
      'table'      => '_routes',                 // for type 'dropdown' -> the table that the dropdown will pull record values from (MANDATORY iff dropdown is the field type)
      'row'        => 'id',                      // for type 'dropdown' -> the table FIELD that the dropdown will pull record values from (MANDATORY iff dropdown is the field type)
      'options'    => '',                        // for type 'dropdowncustom' -> the values that can be selected from the dropdown menu (separate each option with a line break, e.g. "\n"). (MANDATORY iff 'dropdowncustom' is the field type)
      'path'       => '',                        // for type 'imageupload' -> relative path from root of GS installation to where images will be uploaded (MANDATORY iff 'imageupload' is the field type)
      'size'       => 50,                        // size of the field in The Matrix table view (OPTIONAL)
      'visibility' => 1,                         // visibility of the field in The Matrix table view (1 = visible, 0 = hidden; OPTIONAL)
      'class'      => ''                         // class given to field when a form is built using the buildForm() method (primarily for generating admin panel forms; OPTIONAL)
    ),
    // more fields....
  );
```

###### Example
``` haxes
$var->createTable('foo', $fields, 0, 0);
```

##### TheMatrix::renameTable($table, $name)
  
Allows you to rename a table. Provide the original name and then the new name. Returns true/false at the end. Will return false if either the table doesn't exist or the name you are giving is already taken.

###### Example
``` haxes
$var->renameTable('foo', 'bar');
```
##### TheMatrix::copyTable($table, $newTable)
  
Provides a duplicate of the initial table, suffixed with '_copy' (if $newTable is left blank). You can give it any name that you wish.
  
###### Example
``` haxes
$var->copyTable('foo');          // creates 'foo_copy'
$var->copyTable('foo', 'bar');   // creates 'bar'
```
##### TheMatrix::emptyTable()
##### TheMatrix::deleteTable()
##### TheMatrix::getBackups()
##### TheMatrix::backupTable($table, $directory, $file)
  
Backs up the schema of the selected table and dumps its records and schema into a zip file. $directory sets where the zip file will end up (default is 'false', which puts it in the 'data/other/matrix' directory) and $file dictates the file name (default is 'false', which sets it to 'tablename_unixtimestamp'). The schema in the zip is given the name 'tablename_schema.xml'.
  
###### Example
``` haxes
$var->backupTable('foo');                               // @ Tue, 18 Jun 2013 13:44:13 GMT, 'foo_1371563053.zip' would be created and sent to 'data/other/matrix'
$var->backupTable('foo', 'data/foo/backups');           // @ Tue, 18 Jun 2013 13:44:13 GMT, 'foo_1371563053.zip' would be created and sent to 'data/foo/backups'
$var->backupTable('foo', 'data/foo/backups', 'foo1');   // 'foo1.zip' would be created and sent to 'data/foo/backups'
```

### Fields

### Records