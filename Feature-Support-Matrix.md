## WordPress Content Types

*Version 3.2*

| Content Type      | Column View | QuickEdit | BulkEdit |
|-------------------|-------------|-----------|----------|
| Posts             | Yes         | Yes       | Yes      |
| Pages             | Yes         | Yes       | Yes      |
| Attachments       | Yes         | No        | No       |
| Custom Post Types | Yes         | Yes       | Yes      |
| Comments          | No          | No        | No       |
| Categories        | Yes         | Yes       | No       |
| Tags              | Yes         | Yes       | No       |
| Custom Taxonomies | Yes         | Yes       | No       |
| Users             | Yes         | No        | No       |

## Supported ACF-Fields

*Version 3.2*

| Field Type       | Column display | Sortable Column | Quick Edit  | Bulk Edit   | Filter  |
|------------------|:--------------:|:---------------:|:-----------:|:-----------:|:-------:|
| **Basic**        |                |                 |             |             |         |
| Text             | Yes            | Yes             | Yes         | Yes         | No      |
| Textarea         | Yes            | No              | Yes         | Yes         | No      |
| Number           | Yes            | Yes             | Yes         | Yes         | No      |
| Email            | Yes            | Yes             | Yes         | Yes         | No      |
| URL              | Yes            | Yes             | Yes         | Yes         | No      |
| Password         | Yes (1)        | No              | Yes         | No          | No      |
| Range            | Yes            | Yes             | Yes         | No          | No      |
| **Content**      |                |                 |             |             |         |
| WYSIWYG          | No             | No              | No          | No          | No      |
| oEmbed           | Yes            | No              | No          | No          | No      |
| Image            | Yes            | No              | Yes         | Yes         | No      |
| File             | Yes            | No              | Yes         | Yes         | No      |
| Gallery          | Yes            | No              | No          | No          | No      |
| **Choice**       |                |                 |             |             |         |
| Select           | Yes            | Yes (2)         | Yes         | Yes         | Yes (4) |
| Checkbox         | Yes            | No              | Yes         | Yes         | Yes     |
| Radio            | Yes            | Yes             | Yes         | Yes         | Yes     |
| True/False       | Yes            | Yes             | Yes         | Yes         | Yes     |
| Button Group     | Yes            | Yes             | Yes         | Yes         | Yes     |
| **Relational**   |                |                 |             |             |         |
| Link             | Yes            | Yes             | Yes         | No          | No      |
| Post Object      | Yes            | No              | Yes         | Yes         | No      |
| Page Link        | Yes            | No              | No          | No          | No      |
| Relationship     | Yes            | No              | No          | No          | No      |
| Taxonomy         | Yes            | No              | Yes         | Yes         | No      |
| User             | Yes            | No              | No          | No          | No      |
| **jQuery**       |                |                 |             |             |         |
| Google Map       | No             | No              | No          | No          | No      |
| Date Picker      | Yes            | Yes             | Yes         | Yes         | No      |
| Date Time Picker | Yes            | Yes             | Yes         | Yes         | No      |
| Time Picker      | Yes            | Yes             | Yes         | Yes         | No      |
| Color Picker     | Yes            | Yes             | Yes         | Yes         | No      |
| **Layout**       |                |                 |             |             |         |
| Message          | No             | No              | No          | No          | No      |
| Tab              | No             | No              | No          | No          | No      |
| Group            | No (3)         | No              | No          | No          | No      |
| Repeater         | No             | No              | No          | No          | No      |
| Flexible Content | No             | No              | No          | No          | No      |
| Clone            | No             | No              | No          | No          | No      |
| Accordion        | No             | No              | No          | No          | No      |

(1) Password will show as placeholder  
(2) Only single selection is sortable  
(3) Grouped Fields will behave just like regular fields  
(4) If select multiple values is off

## ACF Location Rules

| Location Rule     | Column | QuickEdit | BulkEdit |
|-------------------|--------|-----------|----------|
| **Post**          |        |           |          |
| Post-Type         | Yes    | Yes       | Yes      |
| Post-Template     | No     | No        | No       |
| Post-Status       | Yes    | Yes       | Yes      |
| Post-Format       | Yes    | Yes       | Yes      |
| Post-Category     | Yes    | Yes       | Yes      |
| Post-Taxonomy     | Yes    | Yes       | Yes      |
| Post              | No     | No        | No       |
| **Page**          |        |           |          |
| Page-Template     | No     | No        | No       |
| Page-Type         | No     | No        | No       |
| Page-Parent       | No     | No        | No       |
| Page              | No     | No        | No       |
| **User**          |        |           |          |
| Current User      | No     | No        | No       |
| Current User Role | No     | No        | No       |
| User Form         | Yes    | No        | No       |
| User Role         | Yes    | No        | No       |
| **Forms**         |        |           |          |
| Taxonomy          | Yes    | Yes       | No       |
| Attachment        | Yes    | No        | No       |
| Comment           | No     | No        | No       |
| Widget            | No     | No        | No       |
| Menu              | No     | No        | No       |
| Menu Item         | No     | No        | No       |
| Options Page      | No     | No        | No       |

