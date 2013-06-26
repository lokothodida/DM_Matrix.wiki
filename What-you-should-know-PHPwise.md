If you really want to jump into The Matrix and use it to its full potential, you need to have an understanding of PHP beyond just copy-pasting code. W3Schools has a great [PHP learning resource](http://www.w3schools.com/php/) that I throughly recommend (read through from the Basic to the end of the Advanced section at least). Nettuts is also good, particularly for their [Object Oriented PHP tutorial](http://net.tutsplus.com/tutorials/php/object-oriented-php-for-beginners/) (in order to understand Classes). This page is really here just to summarise some of the important aspects of PHP that you should know about in order to understand what the coding you are supposed to do will mean. As such, this is by absolutely no means an exhaustive list of everything you need to know in PHP - just the clip-notes to help you get the inner workings of this plugin.

### Constants and Variables
Constants and variables are placeholders for various values, be they a string, a numeric value, a boolean or even an array or object. The difference between a constant and a variable is that once a constant's value has been set, it cannot be changed for the rest of the script's execution (hence it being called a constant), whereas variables can always change their values throughout.

#### Example
``` haxes
<?php
  // constants
  define('CONSTANT', 'FOO');   // gives the constant CONSTANT a value of 'FOO'
  echo CONSTANT;               // outputs 'CONSTANT' on the page
  define('CONSTANT', 'BAR');   // results in an error, as constants cannot be redefined this way

  // variables
  $variable = 'foo';           // gives variable $variable a value of 'foo'
  echo $variable;              // outputs 'foo' on the page
  $variable = 'bar';           // $variable now takes the value 'bar' (the previous output on the page is unaffected)
?>
```

### Arrays

Arrays hold lists of information. They are made up of keys and values, where each key corresponds to a value in that list. Take the following list:

* Item 1
* Item 2
* Item 3

An array structure that would reflect such a list would be the following:

``` haxes
<?php
  // load the array into a variable
  $array = array('Item 1', 'Item 2', 'Item 3');
?>
```

Array keys come in 2 flavours: indexed and associative. Indexed keys are purely numeric and start from 0, and are automatically the case when you don't explicitly define an array key. So for example, from that previous array, Item 1 has an array key of 0; Item 2 has 1 and Item 3 has 2. If you wished to output the contents of the array individually, you can access the array items via their keys like so:

``` haxes
<?php
  echo $array[0]; // outputs 'Item 1'
?>
```

Associative arrays are custom defined keys (often taking strings instead of numeric values).

``` haxes
<?php
  $array = array('item-1' => 'Item 1', 'item-2' => 'Item 2', 'item-3' => 'Item 3');
  echo $array['item-2']; // outputs 'Item 2'
?>
```

When you call the query() method from The Matrix, the result is in fact an associative array, where the array keys are the field names and the values are the record values.

Loops

XML

Classes