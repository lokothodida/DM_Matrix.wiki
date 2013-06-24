### Deletion
#### Within The Matrix
Find the desired record from the table view. On the right hand side of its row you will see an 'x'. Click it, agree to the prompt and the record will be deleted.

IMAGE

### Outside The Matrix
*deleteRecord* will do the job, so long as you know the record id.

``` haxes
<?php
  $table = 'foo';
  $id = 0;
  $var->deleteRecord($table, $id);
?>
```