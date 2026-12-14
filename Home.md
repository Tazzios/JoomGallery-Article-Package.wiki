# JoomGallery Article Package

One Joomla package for using [JoomGallery](https://www.joomgalleryfriends.net/) 4 images in articles. It contains four plugins:

- [[Editor button]]: a button in the editor to insert images and categories from JoomGallery
- [[Content plugin]]: shows the inserted images and categories in your articles, with the tags `{joomgallery}` and `{joomgallerycat}`
- [[Media form field]]: a "Choose from JoomGallery" button for the Intro Image and Full Article Image of an article
- [[Scheduled tasks]]: tasks for the Joomla scheduler: [[Link conversion]] and [[Unpublish unused images]]

[Download](https://github.com/Tazzios/JoomGallery-Article-Package/releases) · [Changelog](https://github.com/Tazzios/JoomGallery-Article-Package/blob/main/changelog.md)  · [Deutsch](Home-de)

## Why this package

When I started with JoomGallery 3 it was a photo gallery, but for me above all a way to place photos in articles. Its permission system, with different rights for different people per category, was ideal for keeping the photos organised and out of a mess. Images are referenced by an ID link, so you can move a photo to an archive category later without breaking the articles that use it. It is much better than the "throw it in a folder" media manager of Joomla itself if you have multiple users.

With the JoomGallery Article Package I want to bring that back for JoomGallery4 users and new users. It contains:

- an editor button to insert images and categories,
- a content plugin that shows them in your articles,
- and a media form field for the intro and full article image.

It has one version number and one update server, installs in one go, and enables the plugins for you.

## Install
Download `pkg_joomgalleryarticle-<version>.zip` from the releases and install it via System, Install, Extensions. The package enables the plugins. Updates come through Joomla's update list.

Requirements: JoomGallery 4, Joomla 5 or 6 and PHP 8.1 or newer.

## Languages
English, Dutch, German, French, Italian, Polish, Swedish and Persian.

## Development

I have written plugins from scratch myself before. For the past month, however, I have been working with AI, which has done most of the work on this package. My own role was mainly to give feedback and to test.

I started with:

- **Editor button:** started in 2015 as JoomBu, a button of the JoomGallery team (Patrick Alt, Chraneco) for Joomla 3 and JoomGallery 3. It was rewritten for Joomla 5 and 6 and JoomGallery 4, and is now called JoomGallery.
- **Content plugin:** based on [mastervanleeuwen/JoomGalleryPlugin](https://github.com/mastervanleeuwen/JoomGalleryPlugin).
- **Media form field:** started in 2016 as a plugin of the JoomGallery team (Patrick Alt, Chraneco, Erftralle) for Joomla 3 and JoomGallery 3.

Converted into Joomgallery4 and Joomla6 code and started missing features from there.
