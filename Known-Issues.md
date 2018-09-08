## Rows might disappear with Sortable Colums

A note on sortable Columns: Sorting works over a meta query. As a result, items
with no ACF-Value will disappear from the list. To adjust or suppress sortability
for a specific field use `acf_quick_edit_sortable_column_{$field_name}` filter.
