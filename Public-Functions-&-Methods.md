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
          'name'       => 'Your_field_name',         // name of your field (MANDATORY - avoid spaces or special characters)
          'type'       => 'yourfieldtype',           // type of field (MANDATORY - choose from the available options (visible in the dropdown))
          'desc'       => 'Your field description',  // description for field -- becomes placeholder for field content (OPTIONAL)
          'label'      => 'Your field label',        // label that appears in forms (OPTIONAL)
          'default'    => 'Default content',         // default content that will fill the field when a record is created (OPTIONAL)
          'cacheindex' => '1',                       // dictates whether the field's value will be cached when performing the query (OPTIONAL. Takes value 0 for no and 1 for yes) 
          'table'      => '_routes',                 // for type 'dropdown' -> the table that the dropdown will pull record values from (MANDATORY iff dropdown is the field type)
          'row'        => 'id',                      // for type 'dropdown' -> the table FIELD that the dropdown will pull record values from (MANDATORY iff dropdown is the field type)
          'options'    => '',                        // for type 'dropdowncustom' -> the values that can be selected from the dropdown menu (separate each option with a line break, e.g. "\n"). (MANDATORY iff 'dropdowncustom' is the field type)
          'path'       => '',                        // for type 'imageupload' -> relative path from root of GS installation to where images will be uploaded (MANDATORY iff 'imageupload' is the field type)
          'size'       => '50'                       // size of the field in The Matrix table view (OPTIONAL)
          'visibility' => '1'                        // visibility of the field in The Matrix table view (1 = visible, 0 = hidden; OPTIONAL)
          'class'      => ''                         // class given to field when a form is built using the buildForm() method (primarily for generating admin panel forms; OPTIONAL)
        ),
        // more fields....
      );
``` 
    So you can technically create a quick set of basic text fields with the following array:
    
      $fields = array(
        array('name'=>'field1', 'type'=>'text'),
        array('name'=>'field2', 'type'=>'text'),
        array('name'=>'field3', 'type'=>'text'),
      );
      
    Upon table creation, the method returns a boolean true/false dependent on the success of the operation. You can then use this to display success/failure messages.
    
    Overall, use of the method should be as follows:
``` haxes
    $fields = array(
      // your fields
    );

    $success = $plugin->createTable(
      'tableName',  // table name
      $fields,      // your fields
      0,            // max records
      0             // initial record ID (by default it is 0)
    );
      
    if ($success) {
      // success message
    }
    else {
      // failure message
    }
```

##### TheMatrix::renameTable()
##### TheMatrix::copyTable()
##### TheMatrix::emptyTable()
##### TheMatrix::deleteTable()
##### TheMatrix::getBackups()
##### TheMatrix::backupTable()

### Fields

### Records