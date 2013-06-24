Once you have table created and have your fields defined you can enter your records.

### Using The Matrix's interface

From the main tab, click the table's name. You will be directed to the 'View' page.

![foo-view](https://f.cloud.github.com/assets/4363863/694204/b0b1344a-dca9-11e2-99f8-2fb823474942.png)

Click 'Add Record' and you will be shown a form that allows you to input data into the table.

![foo-add-record](https://f.cloud.github.com/assets/4363863/694213/f60e9c12-dca9-11e2-8cd6-9deff0ca100f.png)

Fill in the relevant data and click 'Submit' to save.

![foo-add-record-success](https://f.cloud.github.com/assets/4363863/694225/4759a9f4-dcaa-11e2-9c09-0ed22505dedb.png)

### Advanced
If you wish to input data from a form outside of The Matrix, you can easily do so, whether it is the admin back-end or the user front end. First ensure that you have the form displayed on the page (details on displaying forms are covered in Displaying Forms).

Note: this example presumes that The Matrix has been instantiated with the variable $var and our table name is 'foo'.

#### Example
``` haxe
<form method="post">
<?php $var->displayForm('foo'); ?>
<button>Submit</button>
</form>
```

Ensure that the method attribute has been set to 'post' and that you have a 'Submit' button. Once the query has been sent, the server then needs to use the post data to then input the values into the database. The following code will do that:

``` haxe
if ($_SERVER['REQUEST_METHOD']=='POST') {
  $var->createRecord('foo', $_POST);
}
```