# JoomGallery Article Package

Ein Joomla-Paket, um Bilder von [JoomGallery](https://www.joomgalleryfriends.net/) 4 in Beiträgen zu verwenden. Es enthält vier Plugins:

- [[Editor-Button|Editor-button-de]]: ein Button im Editor, um Bilder und Kategorien aus JoomGallery einzufügen
- [[Inhalts-Plugin|Content-plugin-de]]: zeigt die eingefügten Bilder und Kategorien in deinen Beiträgen an, mit den Tags `{joomgallery}` und `{joomgallerycat}`
- [[Medienfeld|Media-form-field-de]]: ein Button „Aus JoomGallery wählen“ für das Einleitungsbild und das Beitragsbild eines Beitrags
- [[Geplante Aufgaben|Scheduled-tasks-de]]: Aufgaben für den Joomla-Scheduler: [[Link-Konvertierung|Link-conversion-de]] und [[Unbenutzte Bilder depublizieren|Unpublish-unused-images-de]]

[Download](https://github.com/Tazzios/JoomGallery-Article-Package/releases) · [Changelog](https://github.com/Tazzios/JoomGallery-Article-Package/blob/main/changelog.md) · [English](Home)

## Warum dieses Paket

Als ich mit JoomGallery 3 anfing, war es eine Fotogalerie, für mich aber vor allem ein Weg, Fotos in Beiträgen zu platzieren. Das Rechtesystem, mit unterschiedlichen Rechten für unterschiedliche Personen pro Kategorie, war ideal, um die Fotos geordnet zu halten. Bilder werden über einen ID-Link eingebunden, sodass du ein Foto später in eine Archiv-Kategorie verschieben kannst, ohne die Beiträge zu beschädigen, die es verwenden. Das ist viel besser als die Medienverwaltung von Joomla („alles in einen Ordner werfen“), wenn mehrere Benutzer mitarbeiten.

Mit dem JoomGallery Article Package möchte ich das für Benutzer von JoomGallery 4 und neue Benutzer zurückbringen. Es enthält:

- einen Editor-Button zum Einfügen von Bildern und Kategorien,
- ein Inhalts-Plugin, das sie in deinen Beiträgen anzeigt,
- und ein Medienfeld für das Einleitungs- und Beitragsbild.

Es hat eine Versionsnummer und einen Update-Server, wird in einem Schritt installiert und aktiviert die Plugins für dich.

## Installation
Lade `pkg_joomgalleryarticle-<version>.zip` von den Releases herunter und installiere es über System, Installieren, Erweiterungen. Das Paket aktiviert die Plugins. Updates kommen über die Update-Liste von Joomla.

Voraussetzungen: JoomGallery 4, Joomla 5 oder 6 und PHP 8.1 oder neuer.

## Sprachen
Englisch, Niederländisch, Deutsch, Französisch, Italienisch, Polnisch, Schwedisch und Persisch.

## Entwicklung

Ich habe schon früher selbst Plugins von Grund auf geschrieben. Im letzten Monat habe ich jedoch mit KI gearbeitet, die den Großteil der Arbeit an diesem Paket erledigt hat. Meine Rolle bestand hauptsächlich darin, Feedback zu geben und zu testen.

Ich habe angefangen mit:

- **Editor-Button:** 2015 als JoomBu gestartet, ein Button des JoomGallery-Teams (Patrick Alt, Chraneco) für Joomla 3 und JoomGallery 3. Er wurde für Joomla 5 und 6 und JoomGallery 4 neu geschrieben und heißt jetzt JoomGallery.
- **Inhalts-Plugin:** basiert auf [mastervanleeuwen/JoomGalleryPlugin](https://github.com/mastervanleeuwen/JoomGalleryPlugin).
- **Medienfeld:** 2016 als Plugin des JoomGallery-Teams (Patrick Alt, Chraneco, Erftralle) für Joomla 3 und JoomGallery 3 gestartet.

In JoomGallery-4- und Joomla-6-Code umgewandelt, danach fehlende Funktionen ergänzt.
