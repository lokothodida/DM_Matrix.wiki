This is a brief walkthrough on how to set up custom pages utilizing your own custom fields. This is by no means a replacement for the existing GetSimple Custom Fields or Special Pages plugins, but merely an example of what can be done using The Matrix. Ideally, one would modify this example to suit a very specific need, and also to further understand how best to optimize their use of the plugin. This example necessitates a hook to the 404 error page, which is best achieved either through having your own plugin file or with components using [Shawn_A's Component Hook](http://get-simple.info/extend/plugin/sa-hook-components/487/) plugin.

### Data structure
Build a table with the following properties
* **Name**: pages
* **Fields**:
  * **Name:** title, **Type**: textlong
  * **Name:** slug, **Type**: slug
  * **Name:** tags, **Type**: tags
  * **Name:** template, **Type**: template
  * **Name:** date, **Type**: datetimelocal
  * **Name:** content, **Type**: wysiwyg
* **Max Records**: 0

### Class (presumably in a separate file)
``` haxes
<?php
  class DummyCustomPage {
    /* method called on 404 hook to display page content
     */
    public function showPage() {
    }

    /* admin panel
     */
    public function admin() {
    }
  }
?>
```
### Plugin file (and class)
``` haxes
<?php
  # class
  require_once(GSPLUGINPATH.'dummy_custom_page/classes.php');

  # instantiate your class
  $dummy_custom_page = new DummyCustomPage;

  # register plugin
    register_plugin(
      $thisfile,
      'Dummy Custom Page',
      '',
      '',
      '',
      '',
      'plugins',
       array($dummy_custom_page, 'admin')
    );

  # actions/hooks
  add_action('error-404', array($dummy_custom_page, 'showPage'));
?>
```