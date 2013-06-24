## Deletion
Sometimes you'll want to get rid of your table completely from the schema. Doing so from within and outside of The Matrix is relatively hassle-free.

#### Within The Matrix
You can do so from two places: the main screen or the view screen of the table. From the main screen, simply click the 'x' on the rightmost column. You will be provided with a prompt asking you if you are sure that you wish to do so. Click 'yes' and the action will follow through.

From the table view, you will see several options on the right hand side of the table headings, including 'COPY' and 'EMPTY'. Click 'delete' and the same process will be done.

![foo-delete-table-success](https://f.cloud.github.com/assets/4363863/694528/5fbafb80-dcb2-11e2-8738-acc7a49bbc69.png)

#### Outside of The Matrix
Outside, all you need to do is call upon the deleteTable method.
``` haxes
<?php
  $var->deleteTable('foo');
?>
```