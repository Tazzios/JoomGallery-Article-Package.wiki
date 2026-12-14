# Unpublish unused images

Scans the chosen part of the database for uses of JoomGallery images and unpublishes the images that are not used. Make the task in System, Scheduled Tasks, New, *JoomGallery - Unpublish unused images*.

## Getting started
1. Choose the categories, the minimum age and *Where to look*.
2. Run it with *Write to database* off (*Run test*). Nothing is changed; you get a report.
3. Read the report (the unused images, and where the used ones were found).
4. Switch *Write to database* on and run it again.

A new task starts with the execution rule *Manual*, so it never runs on its own.

## Settings
| Setting | Description |
|---|---|
| Categories | Only images in these categories can be unpublished. Nothing chosen: all categories. |
| Include subcategories | Also the subcategories of the chosen ones. Off by default. |
| Minimum age (days) | Only images created at least this many days ago can be unpublished. 0: no limit. An unused image that is too new, or has no date, is kept and reported as *unused, too new*. |
| Where to look | The text columns to scan, see below. |
| Extra table columns | Columns that are not in the list, as `table.column`. |
| Save report, Maximum rows in report, Reports to keep | See Reports below. |
| Write to database | Off (default): only the report. On: unpublishes the images. Last field, with a warning. |

## What counts as a use
- the tags `{joomgallery:ID}` and `{joomplu:ID}`, and the links `joomgallery:ID` and `joomplulink:ID`
- the category tags `{joomgallerycat:}` and `{joomplucat:}`: all images of the category (and with `subcats=1` the subcategories)
- URLs with `option=com_joomgallery&view=image&id=N` (also the JoomGallery 3 `view=detail`) and SEF URLs such as `/image/N`
- file paths `images/joomgallery/<originals|details|thumbnails>/<category path>/<file>`

A link to a category page is not a use of its images. The JoomGallery 3 forms count as a use of the image with that ID, which is only right when the IDs were kept in the migration.

## Where to look
A list of the text columns of your database, grouped per extension (articles, custom fields, categories, modules, menus and so on).

- A new task has the article columns (intro text, full text, images), the category columns (description, parameters) and the content of custom HTML modules checked.
- Tables of JoomGallery, logs, caches and the system are not shown. A column that is not in the list can be added as `table.column`.
- Nothing is scanned or unpublished when no column is chosen.

## Reports
Every run saves a report in `administrator/logs/joomgallerytasks` (or the folder set in the plugin options, preferably outside the web root).

- **CSV**: every image with its category, status and where it was found, the **SQL** that unpublishes it and the **Undo SQL**.
- **HTML**: the settings, totals and a list of up to 25 unused images. Each image ID links to the edit page of the image in the backend.
- **Task log**: the same in short, shown after *Run test*.

Open them under *Reports* in the task form (super users only). The last 10 reports per task are kept.

## Undoing a run
There is no back-up. With *Write to database* on the CSV is saved and checked first, and the run is one database transaction that rolls back on an error. To undo a run, run the *Undo SQL* from the CSV (it sets `published` back to `1`).

## Safety
- Write to database is off by default.
- Reports are closed to the web: random file names, protection files in the folder, opened only by super users through a token.
- CSV cells starting with `=`, `+`, `-` or `@` get an apostrophe against spreadsheet formulas.

## Troubleshooting
- **Exit code 5**: the task reported an error and nothing was changed. See the task log.
- **"The report folder is not writable"**: make it writable or set another folder in the plugin options.
- **Excel cuts a long cell**: the CSV itself is complete.
