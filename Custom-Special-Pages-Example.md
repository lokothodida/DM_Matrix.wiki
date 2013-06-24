This is a brief walkthrough on how to set up custom pages utilizing your own custom fields. This is by no means a replacement for the existing GetSimple Custom Fields or Special Pages plugins, but merely an example of what can be done using The Matrix. Ideally, one would modify this example to suit a very specific need, and also to further understand how best to optimize their use of the plugin. 

### Data structure
Build a table with the following properties
* **Name**: pages
* **Fields**:
  * **Name:** title, **Type**: textlong
  * **Name:** tags, **Type**: tags
  * **Name:** template, **Type**: template
  * **Name:** date, **Type**: datetimelocal
  * **Name:** content, **Type**: wysiwyg
* **Max Records**: 0