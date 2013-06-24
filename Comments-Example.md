This is a brief walk-through on how to set up a simple comments system.

### Data structure
Build a table with the following properties
* **Name**: comments
* **Fields**:
  * **Name:** slug, **Type**: text
  * **Name:** name, **Type**: textlong
  * **Name:** email, **Type**: email
  * **Name:** date, **Type**: datetimelocal, **Read Only**: readonly, **Visibility**: Invisible in form
  * **Name:** content, **Type**: bbcodeeditor
* **Max Records**: 0

The slug will take the value of any slug that we give it. The only reason we aren't making the type 'slug' is because it will allow for this comments script to be flexible and extendable to other content types besides just pages.

### Displaying the comments

The identifier (i.e. the slug) will differ depending on the use of the comments script. In this case, let us just assume that it is the slug of the page, meaning that the slug can be identified just by using GetSimple's **return_page_slug** function.

``` haxes
<?php
  $slug = return_page_slug();
  $comments = $var->query('SELECT * FROM comments WHERE slug = "'.$slug.'" ORDER BY date DESC');
  $comments = $var->formatQuery($comments, 'comments');
?>
<script>
  $(document).ready(function(){
    $('#commentsbox').pajinate();
  });
</script>
<div id="commentsbox">
  <div class="page_navigation"></div>
  <div class="comments">
    <?php foreach ($comments as $comment) { ?>
    <div class="comment">
     <!--name-->
        <span class="name"><?php echo $comment['name']; ?></span>
      <!--email-->
        <span class="email"><?php echo $comment['email']; ?></span>
      <!--date-->
        <span class="date"><?php echo $comment['date']; ?></span>
      <!--content-->
        <div class="content"><?php echo $comment['content']; ?></div>
    </div>
    <?php } ?>
  </div>
</div>
```

### Displaying the form
``` haxes
<?php
  if ($_SERVER['REQUEST_METHOD']=='POST') {
    $success = $var->createRecord('comments', $_POST);
    if ($success) echo '<p class="success">Success! Your message has been sent.</p>';
    else          echo '<p class="error">Error! Your message has not been sent. Try again later.</p>';
  }
?>

<form method="post">
  <?php $var->displayForm('comments'); ?>
  <button>Submit Form</button>
</form>
```