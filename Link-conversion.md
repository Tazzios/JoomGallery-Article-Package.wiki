# Link conversion

Changes how articles and modules refer to JoomGallery images, for example from a file path to an ID, so a photo can move to another category without breaking the articles. Make the task in System, Scheduled Tasks, New, *JoomGallery - Link conversion*.

## Getting started
1. Choose the *Transformation*. An info block shows what it does.
2. Check the settings of that transformation and *Where to look*.
3. Run it with *Write to database* off (*Run test*). Nothing is changed; you get a report.
4. Read the report (HTML summary, CSV with every change and its SQL).
5. Switch *Write to database* on and run it again.
6. Check a few pages. The CSV has the *Undo SQL* to go back.

A new task starts with the execution rule *Manual*, so it never runs on its own.

## Settings for every transformation
| Setting | Description |
|---|---|
| Transformation | *Path to JoomGallery ID*, *JoomGallery ID to path* or *JoomGallery 3 to JoomGallery 4*. |
| Where to look | The text columns to search, see below. |
| Extra table columns | Columns that are not in the list, as `table.column`. |
| Save report, Maximum rows in report, Reports to keep | See Reports below. |
| Write to database | Off (default): only the report. On: changes the database. Last field, with a warning. |

## Path to JoomGallery ID
Changes file paths to references by ID.

| Setting | Description |
|---|---|
| Free text becomes | In articles and modules: *Tag* (default), an image becomes `{joomgallery:ID type=...}` with its width and height; or *Image URL*, the image stays and only its address becomes the URL with the ID. |
| Hyperlinks | A link to an image file: *Link to the JoomGallery page of the photo* (default), *Link directly to the photo* (URL with the ID) or *Leave as is*. |

- Image and media fields (such as the intro image) are always converted, to the value of the *Choose from JoomGallery* button: `index.php?option=com_joomgallery&view=image&format=raw&id=12&type=detail`. See [[Media form field]].
- A tag drops other attributes (class, alt); a tag only has the options of the [[Content plugin]].
- The alt text becomes the title of the image. A path of an unknown image stays as it is.

## JoomGallery ID to path
Changes tags and ID links back to file paths: `{joomgallery:12 type=thumbnail width=100}` becomes an `<img>` with the path of that image.

| Setting | Description |
|---|---|
| Hyperlinks | A link to an image: *Do nothing* (default), *Remove the hyperlink* (its content stays) or *Link directly to the photo*. |

- Category tags have no path: they are left alone and listed in the report.
- Tags of an unknown image are left alone and listed in the report.
- Options an `<img>` cannot hold (`caption`, `linked`) are dropped.

## JoomGallery 3 to JoomGallery 4
Changes JoomGallery 3 tags and URLs to JoomGallery 4 ones (`{joomplu:12}` to `{joomgallery:12}`, `joomplulink:12` to `joomgallery:12`, `view=detail` URLs to `view=image`, `type=thumb|img|orig` to `thumbnail|detail|original`). No extra settings. It assumes the IDs are the same as in JoomGallery 3; do not run it when the migration made new IDs.

## Where to look
A list of the text columns of your database, grouped per extension (articles, custom fields, categories, modules, menus and so on).

- A new task has the article columns (intro text, full text, images), the category columns (description, parameters) and the content of custom HTML modules checked.
- Tables of JoomGallery, logs, caches and the system are not shown. A column that is not in the list can be added as `table.column`.
- Columns without a primary key are searched but never changed.
- Nothing is scanned or changed when no column is chosen.

## Reports
Every run saves a report in `administrator/logs/joomgallerytasks` (or the folder set in the plugin options, preferably outside the web root).

- **CSV**: every changed row with the part that changed, the **SQL** of the change and the **Undo SQL**.
- **HTML**: the settings, totals and a few examples per column, with a link to the CSV.
- **Task log**: the same in short, shown after *Run test*.

Open them under *Reports* in the task form (super users only). The last 10 reports per task are kept.

## Not changed
- Unknown paths and unknown IDs.
- A path with a query (`photo.jpg?v=2`).
- Tags when going to a path in a media field: skipped.

## Undoing a run
There is no back-up. With *Write to database* on the CSV is saved and checked first, and the run is one database transaction that rolls back on an error. To undo a run, run the *Undo SQL* from the CSV, for example in phpMyAdmin.

## Safety
- Write to database is off by default.
- Reports are closed to the web: random file names, protection files in the folder, opened only by super users through a token.
- CSV cells starting with `=`, `+`, `-` or `@` get an apostrophe against spreadsheet formulas.

## Troubleshooting
- **Exit code 5**: the task reported an error and nothing was changed. See the task log.
- **Empty preview of the intro image**: the field holds a URL with the ID; the image does show on the site.
- **"The report folder is not writable"**: make it writable or set another folder in the plugin options.
- **Excel cuts a long cell**: the CSV itself is complete.
