If you encounter an issues, please report it in the [issues](https://github.com/mcguffin/acf-quickedit-fields/issues).

Before editing this page:
 - Deactivate all plugins except QuickEdit and ACF. Issue still there? Report an [issue](https://github.com/mcguffin/acf-quickedit-fields/issues). Issue gone? Report an [issue](https://github.com/mcguffin/acf-quickedit-fields/issues) naming the incompatible plugin.
 - Try to reproduce it on fresh WordPress installation. Issue still there? Report an [issue](https://github.com/mcguffin/acf-quickedit-fields/issues).

### Unverified: ACF 6.0.x and Custom post types
Some people report that on ACF Pro Version 6:
- Quick Edit does not work for custom post types. Will not save changes
- bulkedit does not work on all post, page and custom post types. Does not save changes either (only for version in WP.org)

Some [other people report](https://github.com/mcguffin/acf-quickedit-fields/issues/126) it to be working.

### Multiple value filter matches serialized syntax
Filtering for `one` matches values in php serialized syntax `s:3:"one";` too. Due to the rare nature of the use case this is a wont-fix.  
<img width="218" alt="grafik" src="https://user-images.githubusercontent.com/402988/199243714-f8b2b85e-ff92-4da7-8239-fe303601fab3.png">
<img width="212" alt="grafik" src="https://user-images.githubusercontent.com/402988/199243987-f3c29cf1-7cb7-483e-9ce5-514e31b49bf6.png">
