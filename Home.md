# JoomGallery Article Package

One Joomla package for using [JoomGallery](https://www.joomgalleryfriends.net/) 4 images in articles. It contains three plugins:

- [[Editor button]]: a button in the editor to insert images and categories from JoomGallery
- [[Content plugin]]: shows the inserted images and categories in your articles, with the tags `{joomgallery}` and `{joomgallerycat}`
- [[Media form field]]: a "Choose from JoomGallery" button for the Intro Image and Full Article Image of an article

[Download](https://github.com/Tazzios/JoomGallery-Article-Package/releases) · [Changelog](https://github.com/Tazzios/JoomGallery-Article-Package/blob/main/changelog.md)

## Why this package

When I started with JoomGallery 3 it was a photo gallery, but for me above all a way to place photos in articles.

- Its permission system, with different rights for different people per category, was ideal for keeping the photos organised and out of a mess.
- Images are referenced by an ID link, so you can move a photo to an archive category later without breaking the articles that use it.
- It is much better than the "throw it in a folder" media manager of Joomla itself if you have multiple users.

As Joomla became more professional and more structured, JoomGallery has actually become more fragmented. Today it is mostly the long-time users who know what you can do with it. A new user may download the standard component and not look any further, because everything else is spread out so widely.

- The component is available under Downloads on the website, but there is not much else to find.
- The list of official plugins is short.
- The official GitHub organisation holds many repositories with old code. Instead of working together, many people now build their own version.
- Some functions are now built twice, so which one do you choose? The quality varies a lot, and an update URL is often missing.

This fragmentation makes it hard for new users to learn more: if you do not know there is more, you do not look further.

With the JoomGallery Article Package I want to bring the parts that belong to JoomGallery and articles into one package, to accommodate new users. It contains:

- an editor button to insert images and categories,
- a content plugin that shows them in your articles,
- and a media form field for the intro and full article image.

It has one version number and one update server, installs in one go, and enables the plugins for you.

## Requirements
JoomGallery 4, Joomla 5 or 6 and PHP 8.1 or newer.

## Install
Download `pkg_joomgalleryarticle-<version>.zip` from the releases and install it via System, Install, Extensions. The package enables the three plugins. Updates come through Joomla's update list.

## Languages
English, Dutch, German, French, Italian, Polish, Swedish and Persian.

## Development

I have written plugins from scratch myself before. For the past month, however, I have been working with AI, which has done most of the work on this package. My own role was mainly to give feedback and to test.

I started with:

- **Editor button:** started in 2015 as JoomBu, a button of the JoomGallery team (Patrick Alt, Chraneco) for Joomla 3 and JoomGallery 3. It was rewritten for Joomla 5 and 6 and JoomGallery 4, and is now called JoomGallery.
- **Content plugin:** based on [mastervanleeuwen/JoomGalleryPlugin](https://github.com/mastervanleeuwen/JoomGalleryPlugin).
- **Media form field:** started in 2016 as a plugin of the JoomGallery team (Patrick Alt, Chraneco, Erftralle) for Joomla 3 and JoomGallery 3.

## New functions in version 1.0.0

### Content plugin

**Category tag** (`{joomgallerycat:...}`)

- Several categories in one tag: `{joomgallerycat:3,5,7}`; sort, top and limit work across all of them
- `subcats`: also shows the images of all subcategories
- `sort`: ordering, title, date, created, id, hits, downloads or random
- `dir`: asc or desc
- `top`: only the first X of the sorted list
- `shuffle`: shuffles the images that are left after top
- `limit`: shows Y of the selected images
- `type`: thumbnail, detail, original or an own JoomGallery image type
- Fixed: sort, top and limit work on all images of the category, not only on the first page

**Image tag** (`{joomgallery:...}`)

- `width` and `height`: in pixels or with px, %, em, rem, vw and vh
- Own JoomGallery image types also work in `type`; an unknown type gives detail
- Fixed: image titles are escaped in the alt text

**General**

- Options separated by spaces, besides the pipe `|`
- Translations: German, French, Italian, Polish, Swedish and Persian (besides Dutch and English)

### Media form field

- Button "Choose from JoomGallery" next to Select in the Intro Image and Full Article Image fields, in the backend and in frontend editing, just like it did in JoomGallery 3

### Editor button

- Basically the same functions as the JoomGallery 3 version, with some more category parameters
