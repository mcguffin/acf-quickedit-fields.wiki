Filters
=======

Filter field type support
-------------------------

 - Filter name: `acf_quick_edit_fields_types`
 - Parameter: `$fields`  
   An associative array of field type support having the ACF field name as keys and an array of supported fetaures as values.  
   Features are 'column', 'quickedit' and 'bulkedit'.


Specifying which field groups to display
----------------------------------------

 - Filter name: `acf_quick_edit_fields_group_filter`
 - Parameter: `$conditions`  
   Field group conditions passed to `acf_get_field_groups()`  


Number of images in a Gallery Column
------------------------------------

 - Filter name: `acf_quick_edit_fields_gallery_col_max_images`
 - Parameter: `$max_images`  
   Maximum Number of images  
   Default: `15`

Render a quick edit input or not
--------------------------------

 - Filter name: `acf_quick_edit_render_{$field_type}`
 - Parameter: `$render`  
   Default: `true`
 - Parameter: `$acf_field`  
 - Parameter: `$post_type`  

Actions
=======

Before render quick/bulk edit Element
-------------------------------------

 - Action name: `acf_quick_edit_field_{$field_type}`
 - Parameter: `$acf_field`  
 - Parameter: `$post_type`  

