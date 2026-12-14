The package contains a task plugin for the Joomla scheduler (System, Scheduled Tasks, New). It adds two tasks. Both are created with the execution rule **Manual**, so they never run on their own.

## JoomGallery - Link conversion
Converts the way articles and modules refer to JoomGallery images:

- **Path to JoomGallery ID**: file paths and URLs become the image ID (a tag `{joomgallery:ID}` or a URL with the ID). Image and media fields such as the Intro Image always get the same value as the *Choose from JoomGallery* button of the [[Media form field]]. A hyperlink to an image file can go to the JoomGallery page of the photo, directly to the photo, or stay as it is.
- **JoomGallery ID to path**: tags and ID URLs become file paths again. Hyperlinks can stay, be removed or link directly to the photo.
- **JoomGallery 3 to JoomGallery 4**: JoomGallery 3 tags and URLs become their JoomGallery 4 form.

## JoomGallery - Unpublish unused images
Unpublishes images that are not used in your content. You can choose categories (optionally with subcategories) and a minimum age in days.

## Safe to try
With **Write to database** off (the default) nothing is changed. The task writes a CSV report with each change, the SQL to make it and the SQL to undo it, and an HTML summary. Read the report first, then switch **Write to database** on.

More details and the FAQ: https://github.com/Tazzios/Joomgallery-task-package/wiki
