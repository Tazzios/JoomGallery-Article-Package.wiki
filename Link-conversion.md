# Link conversion

Changes the path of an image (`images/joomgallery/details/cat/photo.jpg`) to a reference by ID, so a photo can move to another category without breaking the articles that use it. It can also go the other way round, and it converts JoomGallery 3 tags and URLs to JoomGallery 4. Make the task in System, Scheduled Tasks, New, *JoomGallery - Link conversion*.

## Settings
Under the field *Transformation* the form shows a short info block that says what the chosen transformation does.

| Setting | Description |
|---|---|
| Transformation | *Path to JoomGallery ID*, *JoomGallery ID to path* or *JoomGallery 3 to JoomGallery 4 (tags and URLs)*. |
| Free text becomes | Only for *Path to JoomGallery ID*: *Tag* (default) or *Image URL*. See below. |
| Hyperlinks (path to ID) | What a hyperlink (`<a href="images/joomgallery/details/cat/photo.jpg">`, also with a domain) to an image file in free text becomes: *Link to the JoomGallery page of the photo* (default, `index.php?option=com_joomgallery&view=image&id=N`), *Link directly to the photo* (the URL with the ID) or *Leave as is*. A path without a known image is never changed. |
| Hyperlinks (ID to path) | What happens with a hyperlink to an image (`<a href="joomgallery:12">`, `joomplulink:12`, or a link to the page or file of the image). *Do nothing* (default): the link stays. *Remove the hyperlink*: the `<a>` element goes, its content (for example the `<img>`) stays. *Link directly to the photo*: the href becomes the file path of the details image. |
| Where to look | The text columns to search, see below. |
| Extra table columns | Columns that are not in the list, as `table.column`. |
| Write to database | Off (default): nothing is changed, only the report is made. On: the task changes the database. Last field, with a warning. |

## Path to JoomGallery ID
Image and media fields (`image_intro` and so on) are always converted, whatever is chosen at *Free text becomes*. The choice only applies to free text (articles, modules):

| Choice | Free text |
|---|---|
| **Tag** (default) | an image becomes `{joomgallery:ID type=...}` with its width and height |
| **Image URL** | the image stays an image; only its address changes to the URL with the ID |

The type comes from the folder: `originals` is `original`, `details` is `detail`, `thumbnails` is `thumbnail`. Tasks saved with the old values: *auto* and *tag* mean Tag, *url* means Image URL.

### Image and media fields
The intro image and full article image of an article, and other media fields, hold one path or URL and cannot hold a tag. A path there becomes the value that the *Choose from JoomGallery* button of the media form field stores:

```
index.php?option=com_joomgallery&view=image&format=raw&id=12&type=detail
```

The old `#joomlaImage://...` part is removed, because it names the old file. That value, and the one with `type` before `id`, go back to a path. In JSON (`#__content.images`, module parameters) every value is converted by itself. Joomla's own preview of the media field may stay empty for such a value: the image does show on the site. **(unsure)** whether the preview is also empty after the button; not tested. See [[Media form field]].

### Size of the image
A tag keeps the width and height of the `<img>` element (attribute or style, in px or %) as options, with spaces between the options:

```
<img src="images/joomgallery/details/cat/photo.jpg" width="299" height="346">
{joomgallery:12 type=detail width=299 height=346}
```

Other attributes (class, style, alt) are dropped in a tag, because a tag only has the options of the [[Content plugin]]. With a URL the `<img>` element stays and only the `src` changes.

### Alt text
- To an ID or URL: an existing alt text is replaced by the title of the image in JoomGallery (without a title: the file name without extension).
- Back to a path: only an alt text that is a reference (`joomgallery:12`, `joomplu:12`) becomes the title. Your own text stays.
- To a tag the alt text is dropped.

## JoomGallery ID to path
An image tag becomes an `<img>` with the file path: `{joomgallery:12 type=thumbnail width=100 height=50 align=right}` becomes `<img src="images/joomgallery/thumbnails/<category path>/<file>" alt="<title>" width="100" height="50" style="float:right;">`. The type decides the folder (default `details`). `{joomplu:12}` and `<a href="joomgallery:12">` work too, and a URL with the ID becomes the file path again. Options that an `<img>` cannot hold (`caption`, `linked`, ...) are dropped; the row is then marked in the report.

Category tags (`{joomgallerycat:3}`) have no path: they are left alone and listed in the report as *category tag (no path possible)*. Tags of an image that does not exist are left alone and listed as *image or type not found*. In image and media fields a tag is skipped.

## JoomGallery 3 to JoomGallery 4
The transformation *JoomGallery 3 to JoomGallery 4 (tags and URLs)* assumes the IDs are the same (the migration was done with source IDs; a lookup in the migration table is not built). It changes:

- `{joomplu:12 ...}` to `{joomgallery:12 ...}` and `{joomplucat:3 ...}` to `{joomgallerycat:3 ...}`;
- the option `type=thumb|img|orig` to `type=thumbnail|detail|original`;
- `joomplulink:12` to `joomgallery:12`;
- URLs: `view=detail&id=N&catid=M` to `view=image&id=N`; `view=category&catid=N` to `view=category&id=N`; the raw image URL with `controller=images` and `cid=N` to `view=image&format=raw&type=...&id=N`.

*Free text becomes* and *Hyperlinks* do not apply. The old task *Migrate JoomGallery 3* no longer exists; this is its replacement. Points marked **(unsure)** below were not checked against a real JoomGallery 3 site.

| | JoomGallery 3 | JoomGallery 4 |
|---|---|---|
| Image tag | `{joomplu:ID options}` | `{joomgallery:ID options}` |
| Category tag | `{joomplucat:CATID options}` | `{joomgallerycat:ID options}` |
| Link to an image | `joomplulink:ID` **(unsure about the exact syntax)** | `joomgallery:ID` |
| Option separator | space | space or `|` |
| Size option | `type=thumb|img|orig` **(unsure)** | `type=thumbnail|detail|original` or an own image type |
| Image page | `index.php?option=com_joomgallery&view=detail&id=N` | `index.php?option=com_joomgallery&view=image&id=N` |
| Category URL | `...&view=category&catid=N` | `...&view=category&id=N` |
| Raw image | `...&controller=images&view=image&format=raw&type=<thumb|img|orig>&cid=N` | `...&view=image&format=raw&type=<detail|thumbnail|original>&id=N` |
| SEF | `/gallery/category-name/image-name` | `/image/N-alias` |

Both versions use `images/joomgallery/originals/`, `details/` and `thumbnails/`, with the category path as sub folder; this task only works with that layout. **(unsure)** whether the JoomGallery 4 migration keeps the file names. The migration script can keep the IDs of JoomGallery 3 (`source_ids = 1`) or make new ones and store the old and new ID in `#__joomgallery_migration`. With new IDs, old tags point to other images, so do not run this transformation then.

## What is not changed
- Unknown paths and unknown IDs stay as they are.
- The `#joomlaImage://...` part of a media field value is removed when a path becomes a URL, and left alone in the other transformations.
- A path with a query behind it (`photo.jpg?v=2`) is not handled.

## Where to look
The task has a list of check boxes with the text columns of your database, made when the form opens and grouped per extension (articles, custom fields, categories, modules, menus, contacts, tags, banners, news feeds, users, installed components, other tables). The grouping is a guess from the table name, not a guarantee.

- A new task has the article columns (intro text, full text, image fields), the category columns (description, parameters) and the content of custom HTML modules checked. A saved task keeps its choice.
- *All on* and *All off* buttons work overall, per extension and per table.
- Tables of JoomGallery, logs, caches, sessions, back-ups and the system, and columns that never hold an image (id, title, alias, name, path, language, access, state, meta data, passwords) are never shown.
- A column that is not in the list can be added as `table.column` in *Extra table columns*.
- Columns without a primary key are searched but never changed (read-only).
- Nothing is scanned or changed when no column is chosen.

## Reports
Every run saves a report in the log folder of Joomla (`logs/joomgallerytasks/`), or in the folder set under *Folder for the reports* in the options of the plugin (an absolute path, preferably outside the web root).

- **Task log** (shown after *Run test*): the settings (transformation, free text becomes, hyperlinks, mode), then "Would change N rows in M columns", and per column the rows with links, the rows to change and up to 5 examples with the text before and after.
- **CSV**: every row with the part of the text that changed (before and after), the reason when a row is skipped, the **SQL** of the change and the **Undo SQL** that puts the old value back.
- **HTML**: a summary with the settings (one per line), the totals, a small table per column with up to 3 examples, and a link *Download the full report (CSV, with the SQL and the Undo SQL)*.

| Plugin option | Description |
|---|---|
| Save report | On by default. A run that writes to the database always saves its report. |
| Maximum rows in report | Default 5000, for runs that do not write. A run that writes lists every change. |
| Reports to keep | Default 10 per task. |
| Folder for the reports | Empty is `administrator/logs/joomgallerytasks`. |

Edit the task: under *Reports* every report has an HTML and a CSV link, with the local time, the mode and the settings. The links work for super users only, with the token of your session.

## Undoing a run
There is no back-up option. With *Write to database* on, the CSV is saved first and checked (the file exists, is not empty, has the right number of rows). Only then the first change is written. If the report cannot be saved, nothing is changed and the task ends with an error. To undo a run, run the *Undo SQL* from the CSV, for example in phpMyAdmin. A real run is one database transaction and is rolled back on an error.

## Safety and the scheduler
- Write to database is off by default. A new task starts with the execution rule *Manual*; change it on the Execution tab to run on a schedule.
- The report folder is closed: `.htaccess`, `web.config` and `index.html` are put in it, file names have a random part, files are 0640 and the folder 0750. A relative path or a path with `..` is ignored.
- Reports are opened only through `com_ajax`, with the token, for super users (`core.admin`), by a fixed name pattern. CSV cells that start with `=`, `+`, `-` or `@` get an apostrophe against spreadsheet formulas.
- The task type is still called `joomgallery.convertlinks` inside Joomla, so existing tasks keep working. A task saved with the old field *Direction* keeps its value.

## Troubleshooting
- **Exit code 5**: the task reported an error itself and rolled back, so nothing was changed. The text is in the task log. It also happens when the report could not be saved first.
- **The intro image shows an empty preview** after *Path to JoomGallery ID*: the media field holds a URL with the ID and not a file path. The image does show on the site. To go back to a path, run the task with *JoomGallery ID to path*.
- **"The report folder is not writable"**: make the folder writable for the web server or set another folder in the plugin options.
- **A table is under "Other tables"**: tables are grouped by the first word of the name, as long as two tables share it. Add a column that is not listed as `table.column` under *Extra table columns*.
- **The report in Excel looks cut off**: Excel cuts a cell at 32,767 characters. The CSV itself is complete.

## FAQ
- **Can I undo a run?** Yes, with the *Undo SQL* column of the CSV; there is no restore button.
- **Does the task change anything with Write to database off?** No. It writes the log and the report, nothing in your content.
- **Does it work with JoomGallery 3?** No, the tasks are for JoomGallery 4. They also recognise some JoomGallery 3 forms when scanning.
