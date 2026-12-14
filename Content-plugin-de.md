# Inhalts-Plugin

Ersetzt Tags in Beiträgen und anderen Inhalten durch ein Bild oder eine Galerie einer Kategorie. Eine Neuimplementierung von [JoomPlu](https://github.com/JoomGalleryfriends/JoomPlu) für Joomla 4 und neuer.

```
{joomgallery:1 type=thumbnail}
{joomgallerycat:1 limit=12}
```

Der erste Tag zeigt ein Bild, der zweite eine Galerie einer Kategorie. Die Zahl nach dem Doppelpunkt ist die ID des Bildes bzw. der Kategorie. Optionen stehen nach der ID, getrennt durch Leerzeichen: `{joomgallery:1 type=thumbnail align=right caption}`.

Ein Kategorie-Tag in einem Beitrag wird als Galerie angezeigt:

![Ein Kategorie-Tag als Galerie](https://raw.githubusercontent.com/Tazzios/JoomGallery-Article-Package/main/documentation/content-plugin-result.jpg)

## Bildoptionen

| Option | Werte | Beschreibung |
|---|---|---|
| `type` | `thumbnail`, `detail`, `original` oder dein eigener Bildtyp | Bildgröße. `thumb`, `orig`, `img` und `image` werden ebenfalls akzeptiert (`image` und `img` bedeuten Detailgröße). Standard: `detail`. Ein unbekannter Typ ergibt Detail. |
| `align` | `left`, `right`, `center` | Ausrichtung des Bildes. |
| `float` | `0`, `1` | Mit `1` (Standard) umfließt der Text das Bild (nur mit `left` und `right`). |
| `linked` | `0`, `1` | Mit `1` (Standard) verlinkt das Bild auf die JoomGallery-Bildseite. `nolink` wirkt wie `linked=0`. |
| `width`, `height` | | Größe auf der Seite. Eine Zahl sind Pixel; `px`, `%`, `em`, `rem`, `vw` und `vh` funktionieren auch. Mit beiden wird das Bild passend zugeschnitten. `type` bestimmt weiterhin, welche Datei geladen wird. |
| `caption` | kein Wert | Zeigt den Titel des Bildes darunter an. |
| `class` | CSS-Klassen | Zusätzliche CSS-Klassen am Bild, zum Beispiel `class=border,shadow`. Mehrere Klassen mit Komma trennen, weil Leerzeichen die Optionen trennen. Nur Buchstaben, Ziffern, Bindestriche und Unterstriche bleiben erhalten. |

## Kategorieoptionen

Gib eine oder mehrere Kategorie-IDs durch Kommas getrennt an: `{joomgallerycat:3}` oder `{joomgallerycat:3,5,7}`. Bei mehreren Kategorien werden die Bilder zusammen in einer Galerie gezeigt, sodass `sort`, `top` und `limit` über alle gelten. Die Einstellungen (Spalten, Layout, Lightbox) stammen von der ersten Kategorie. Unterkategorien sind nicht enthalten, außer du fügst `subcats=1` hinzu.

**Auswahl** (welche Bilder, in welcher Reihenfolge):

| Option | Beschreibung |
|---|---|
| `subcats` | `1` zeigt auch die Bilder aller Unterkategorien, in jeder Tiefe. |
| `sort` | `ordering` (Reihenfolge in JoomGallery), `title` (natürlich, img2 vor img10), `date`, `created`, `id`, `hits`, `downloads` oder `random`. Ohne `sort` bleibt die Reihenfolge von JoomGallery. |
| `dir` | `asc` (Standard) oder `desc`. Zusammen mit `sort` verwenden. |
| `top` | Nur die ersten X Bilder der sortierten Liste verwenden. |
| `shuffle` | `1` mischt die Bilder, die nach `top` übrig sind. |

**Anzeige** (wird immer zuletzt angewendet):

| Option | Beschreibung |
|---|---|
| `limit` | Maximale Anzahl angezeigter Bilder. Ohne sie gilt die JoomGallery-Einstellung „Anzahl der Bilder“. |
| `columns` | Anzahl der Spalten. |
| `type` | Bildtyp im Raster: `thumbnail`, `detail`, `original` oder einer deiner eigenen Bildtypen. Standard: die JoomGallery-Einstellung der Kategorie. |

Beispiele:

- `{joomgallerycat:3 sort=date dir=desc limit=6}` zeigt die sechs neuesten Bilder.
- `{joomgallerycat:3 sort=hits dir=desc top=20 shuffle=1 limit=6}` zeigt sechs zufällige Bilder aus den 20 meistgesehenen.

## Alte JoomPlu-Tags
Aktiviere „Alte Tags akzeptieren“ in den Plugin-Parametern, um auch `{joomplu:1}`, `{joomplucat:1}` und `joomplulink:`-Links zu ersetzen. Das funktioniert nur, wenn die Bild- und Kategorie-IDs dieselben sind wie in JoomGallery 3.

[English](Content-plugin)
