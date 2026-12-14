# Unpublish unused images

Scans the chosen part of the Joomla database for uses of JoomGallery images and unpublishes the images that are not used anywhere. Make the task in System, Scheduled Tasks, New, *JoomGallery - Unpublish unused images*.

## Settings

| Setting | Description |
|---|---|
| Categories | Only images in these categories are judged and can be unpublished. Nothing chosen: all categories. Where images are used is searched in the fields chosen at Where to look. |
| Include subcategories | Also the subcategories of the chosen categories. Off by default. |
| Minimum age (days) | Only images created at least this many days ago (the creation date of the image, `created_time`, UTC) can be unpublished. 0: no limit. An unused image that is too new, or has no date, is kept and shown as *unused, too new*. |
| Where to look | The text columns to scan, see below. |
| Extra table columns | Columns that are not in the list, as `table.column`. |
| Write to database | Off (default): only lists the images that would be unpublished. On: unpublishes them. Last field, with a warning. |

## What counts as a use of an image
- the tags `{joomgallery:ID}` and `{joomplu:ID}`
- the category tags `{joomgallerycat:}` and `{joomplucat:}`: all images of the category, and with `subcats=1` also of the subcategories
- the links `joomgallery:ID` and `joomplulink:ID`
- URLs with `option=com_joomgallery&view=image&id=N` (and the JoomGallery 3 `view=detail`)
- SEF URLs such as `/image/N`
- file paths `images/joomgallery/<originals|details|thumbnails>/<category path>/<file>`

HTML and JSON escaping (`&amp;`, `\/`) is understood. A link to a category page does not count as a use of its images. The JoomGallery 3 forms are read as a use of the image with that ID, which is only right when the IDs were kept in the migration to JoomGallery 4.

## Where to look
The task has a list of check boxes with the text columns of your database, made when the form opens and grouped per extension (articles, custom fields, categories, modules, menus, contacts, tags, banners, news feeds, users, installed components, other tables). The grouping is a guess from the table name, not a guarantee.

- A new task has the article columns (intro text, full text, image fields), the category columns (description, parameters) and the content of custom HTML modules checked. A saved task keeps its choice.
- *All on* and *All off* buttons work overall, per extension and per table.
- Tables of JoomGallery, logs, caches, sessions, back-ups and the system, and columns that never hold an image (id, title, alias, name, path, language, access, state, meta data, passwords) are never shown.
- A column that is not in the list can be added as `table.column` in *Extra table columns*.
- Columns without a primary key are searched but never changed (read-only).
- Nothing is scanned or unpublished when no column is chosen.

## Reports
Every run saves a report in the log folder of Joomla (`logs/joomgallerytasks/`), or in the folder set under *Folder for the reports* in the options of the plugin (an absolute path, preferably outside the web root).

- **Task log** (shown after *Run test*): the settings, the number of unused images, a list of up to 25 (ID and title), the rows with references per column and, for up to 25 used images, where they were found.
- **CSV**: every image with its category, status and where it was found, the **SQL** that unpublishes it and the **Undo SQL** that sets `published` back to `1`. Statuses include unused, used and unused but too new.
- **HTML**: a summary with the settings (one per line), the totals, a small table per column and a list of up to 25 unused images. Each image ID is a link to the edit page of the image in the backend, opened in a new tab. A link *Download the full report (CSV, with the SQL and the Undo SQL)* is at the top.

| Plugin option | Description |
|---|---|
| Save report | On by default. A run that writes to the database always saves its report. |
| Maximum rows in report | Default 5000, for runs that do not write. A run that writes lists every change. |
| Reports to keep | Default 10 per task. |
| Folder for the reports | Empty is `administrator/logs/joomgallerytasks`. |

Edit the task: under *Reports* every report has an HTML and a CSV link, with the local time, the mode and the filters. The links work for super users only, with the token of your session.

## Undoing a run
There is no back-up option. With *Write to database* on, the CSV is saved first and checked (the file exists, is not empty, has the right number of rows). Only then the first change is written. If the report cannot be saved, nothing is changed and the task ends with an error. To undo a run, run the *Undo SQL* from the CSV, for example in phpMyAdmin. A real run is one database transaction and is rolled back on an error.

## Safety and the scheduler
- Write to database is off by default. A new task starts with the execution rule *Manual*; change it on the Execution tab to run on a schedule.
- The report folder is closed: `.htaccess`, `web.config` and `index.html` are put in it, file names have a random part, files are 0640 and the folder 0750. A relative path or a path with `..` is ignored.
- Reports are opened only through `com_ajax`, with the token, for super users (`core.admin`), by a fixed name pattern. CSV cells that start with `=`, `+`, `-` or `@` get an apostrophe against spreadsheet formulas.

## Troubleshooting
- **Exit code 5**: the task reported an error itself and rolled back, so nothing was changed. The text is in the task log. It also happens when the report could not be saved first.
- **"The report folder is not writable"**: make the folder writable for the web server or set another folder in the plugin options.
- **A table is under "Other tables"**: tables are grouped by the first word of the name, as long as two tables share it. Add a column that is not listed as `table.column` under *Extra table columns*.
- **The report in Excel looks cut off**: Excel cuts a cell at 32,767 characters. The CSV itself is complete.
