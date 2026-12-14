# Scheduled tasks

The package contains a task plugin for the Joomla scheduler. It adds two tasks to System, Scheduled Tasks, New:

- [[Link conversion]]: changes the path of an image to a JoomGallery ID, the other way round, or JoomGallery 3 tags and URLs to JoomGallery 4
- [[Unpublish unused images]]: scans the database for uses of images and unpublishes the unused ones

Both tasks have a **Write to database** switch (off by default, last field, with a warning), write a report with the SQL to make every change and the SQL to undo it, and start with the execution rule *Manual*, so they never run on their own.

The plugin is installed and enabled with the package. It needs JoomGallery 4, Joomla 5 or 6 and PHP 8.1 or newer, and is available in English, Dutch and German.

Safe order of work: run the task with *Write to database* off and read the report, run it with the switch on (the CSV is saved first), then check a few pages.
