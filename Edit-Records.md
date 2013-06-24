Editing records is very similar to adding them, only (obviously) the record must exist first in the table.

### Using The Matrix's interface

From the main tab, click the table's name. You will be directed to the 'View' page.

![foo-view2](https://f.cloud.github.com/assets/4363863/694341/a2926ab0-dcad-11e2-8ab7-08dee3e145f1.png)

The rightmost column, 'Options', should have a hash '#' for your desired record. Click it, and it will pull up a form just like the one used to create the record, but with the values already filled in using the existing record's details.

![foo-edit-record](https://f.cloud.github.com/assets/4363863/694352/e5d4b0bc-dcad-11e2-9ac7-97f74576dcae.png)

Submit the changes at the bottom for the record to be edited.

![foo-edit-record-success](https://f.cloud.github.com/assets/4363863/694364/0ed849a6-dcae-11e2-996a-bb118340fd56.png)

### Advanced
Again, like creating records, updating records from outside The Matrix is relatively easy to do.

#### Example form (we are editing record 0)
``` haxe
<form method="post">
  <?php $var->displayForm('foo', 0); ?>
  <button>Submit</button>
</form>
```
#### Example POST query

``` haxe
if ($_SERVER['REQUEST_METHOD']=='POST') {
  $var->updateRecord('foo', 0, $_POST);
}
```

For further documentation on the use of the updateRecord method, please consult the Public Functions & Methods page.