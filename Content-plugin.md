# Content plugin

Replaces tags in articles and other content with an image or a gallery of a category. A reimplementation of [JoomPlu](https://github.com/JoomGalleryfriends/JoomPlu) for Joomla 4 and later.

```
{joomgallery:1 type=thumbnail}
{joomgallerycat:1 limit=12}
```

The first tag shows one image, the second a gallery of a category. The number after the colon is the id of the image or the category. Options come after the id, separated by spaces: `{joomgallery:1 type=thumbnail align=right caption}`.

A category tag in an article shows as a gallery:

![A category tag shown as a gallery](https://raw.githubusercontent.com/Tazzios/JoomGallery-Article-Package/main/documentation/content-plugin-result.jpg)

## Image options

| Option | Values | Description |
|---|---|---|
| `type` | `thumbnail`, `detail`, `original` or your own image type | Image size. `thumb`, `orig`, `img` and `image` are accepted too (`image` and `img` mean the detail size). Default: `detail`. An unknown type gives detail. |
| `align` | `left`, `right`, `center` | Alignment of the image. |
| `float` | `0`, `1` | With `1` (default) the text flows around the image (only with `left` and `right`). |
| `linked` | `0`, `1` | With `1` (default) the image links to the JoomGallery image page. `nolink` does the same as `linked=0`. |
| `width`, `height` | | Size on the page. A number is pixels; `px`, `%`, `em`, `rem`, `vw` and `vh` also work. With both, the image is cropped to fit. `type` still decides which file is loaded. |
| `caption` | no value | Shows the title of the image below it. |
| `class` | CSS classes | Extra CSS classes on the image, for example `class=border,shadow`. Separate several classes with a comma, because spaces separate the options. Only letters, digits, hyphens and underscores are kept. |

## Category options

Give one or more category ids separated by commas: `{joomgallerycat:3}` or `{joomgallerycat:3,5,7}`. With several categories the images are shown together in one gallery, so `sort`, `top` and `limit` work across all of them. The settings (columns, layout, lightbox) come from the first category. Subcategories are not included unless you add `subcats=1`.

**Selection** (which images, in which order):

| Option | Description |
|---|---|
| `subcats` | `1` also shows the images of all subcategories, at any depth. |
| `sort` | `ordering` (order in JoomGallery), `title` (natural, img2 before img10), `date`, `created`, `id`, `hits`, `downloads` or `random`. Without `sort` the order of JoomGallery is kept. |
| `dir` | `asc` (default) or `desc`. Use with `sort`. |
| `top` | Only use the first X images of the sorted list. |
| `shuffle` | `1` shuffles the images that are left after `top`. |

**Display** (always applied last):

| Option | Description |
|---|---|
| `limit` | Maximum number of images to show. Without it the JoomGallery setting "number of images" is used. |
| `columns` | Number of columns. |
| `type` | Image type in the grid: `thumbnail`, `detail`, `original` or one of your own image types. Default: the JoomGallery setting of the category. |

Examples:

- `{joomgallerycat:3 sort=date dir=desc limit=6}` shows the six newest images.
- `{joomgallerycat:3 sort=hits dir=desc top=20 shuffle=1 limit=6}` shows six random images from the 20 most viewed.

## Old JoomPlu tags
Enable "Accept legacy tags" in the plugin parameters to also replace `{joomplu:1}`, `{joomplucat:1}` and `joomplulink:` links. This only works when the image and category ids are the same as in JoomGallery 3.
