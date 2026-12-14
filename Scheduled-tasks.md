# Scheduled tasks

The package contains a task plugin for the Joomla scheduler. It adds two tasks to System, Scheduled Tasks, New:

- [[Link conversion]]: Converts
  - Path of an image to a JoomGallery ID, correct wrong inserted images 
  - JoomGallery ID to a Path, If you want to remove JoomGallery  
  - JoomGallery 3 tags and URLs to JoomGallery 4, remove legacy
- [[Unpublish unused images]]: scans for unused images and unpublishes them

Both tasks have a **Write to database** switch (off by default, with a warning), write a report with the SQL to make every change and the SQL to undo it for testing purpose, and start with the execution rule *Manual*, so they never run on their own.


