## Constants and Variables
Constants and variables are placeholders for various values, be they a string, a numeric value, a boolean or even an array or object. The difference between a constant and a variable is that once a constant's value has been set, it cannot be changed for the rest of the script's execution (hence it being called a constant), whereas variables can always change their values throughout.

### Example
``` haxes
<?php
  // constants
  define('CONSTANT', 'FOO');   // gives the constant CONSTANT a value of 'FOO'
  echo CONSTANT;               // outputs 'CONSTANT' on the page
  define('CONSTANT', 'BAR');   // results in an error, as constants cannot be redefined this way

  // values
  $variable = 'foo';           // gives variable $variable a value of 'foo'
  echo $variable;              // outputs 'foo' on the page
  $variable = 'bar';           // $variable now takes the value 'bar' (the previous output on the page is unaffected)
?>
```

Arrays

Loops

XML

Classes