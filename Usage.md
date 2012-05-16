## Functions

**DM_query(query,cache=true)**  
_Perform a query against matrix tables._  
**Argument 1** Is the sql query string.  
**Argument 2** Is to control caching of tables in case you know the table was modified since last query.  
**Returns** Returns a named array containing result rows of query  
**Example**  

    $myquery = "select * from testable where id = 1";  
    $result=DM_query($myquery);
    echo '<pre>'.print_r($result,true).'</pre>';
