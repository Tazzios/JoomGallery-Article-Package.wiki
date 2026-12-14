# Unbenutzte Bilder depublizieren

Durchsucht den gewählten Teil der Datenbank nach Verwendungen von JoomGallery-Bildern und depubliziert die Bilder, die nicht verwendet werden. Erstelle die Aufgabe unter System, Geplante Aufgaben, Neu, *JoomGallery - Unpublish unused images*.

## Erste Schritte
1. Wähle die Kategorien, das Mindestalter und *Wo suchen*.
2. Führe sie mit ausgeschaltetem *In Datenbank schreiben* aus (*Test ausführen*). Nichts wird geändert; du bekommst einen Bericht.
3. Lies den Bericht (die unbenutzten Bilder und wo die benutzten gefunden wurden).
4. Schalte *In Datenbank schreiben* ein und führe sie erneut aus.

Eine neue Aufgabe startet mit der Ausführungsregel *Manuell*, läuft also nie von selbst.

## Einstellungen
| Einstellung | Beschreibung |
|---|---|
| Kategorien | Nur Bilder in diesen Kategorien können depubliziert werden. Nichts gewählt: alle Kategorien. |
| Unterkategorien einbeziehen | Auch die Unterkategorien der gewählten. Standardmäßig aus. |
| Mindestalter (Tage) | Nur Bilder, die mindestens so viele Tage zuvor erstellt wurden, können depubliziert werden. 0: keine Grenze. Ein unbenutztes Bild, das zu neu ist oder kein Datum hat, bleibt erhalten und wird als *unbenutzt, zu neu* gemeldet. |
| Wo suchen | Die zu durchsuchenden Textspalten, siehe unten. |
| Zusätzliche Tabellenspalten | Spalten, die nicht in der Liste stehen, als `tabelle.spalte`. |
| Bericht speichern, Maximale Zeilen im Bericht, Aufzubewahrende Berichte | Siehe Berichte unten. |
| In Datenbank schreiben | Aus (Standard): nur der Bericht. Ein: depubliziert die Bilder. Letztes Feld, mit Warnung. |

## Was als Verwendung zählt
- die Tags `{joomgallery:ID}` und `{joomplu:ID}` sowie die Links `joomgallery:ID` und `joomplulink:ID`
- die Kategorie-Tags `{joomgallerycat:}` und `{joomplucat:}`: alle Bilder der Kategorie (und mit `subcats=1` der Unterkategorien)
- URLs mit `option=com_joomgallery&view=image&id=N` (auch das JoomGallery-3-`view=detail`) und SEF-URLs wie `/image/N`
- Dateipfade `images/joomgallery/<originals|details|thumbnails>/<Kategoriepfad>/<Datei>`

Ein Link auf eine Kategorieseite ist keine Verwendung ihrer Bilder. Die JoomGallery-3-Formen zählen als Verwendung des Bildes mit dieser ID, was nur stimmt, wenn die IDs bei der Migration erhalten blieben.

## Wo suchen
Eine Liste der Textspalten deiner Datenbank, gruppiert nach Erweiterung (Beiträge, benutzerdefinierte Felder, Kategorien, Module, Menüs usw.).

- Bei einer neuen Aufgabe sind die Beitragsspalten (Einleitungstext, Volltext, Bilder), die Kategoriespalten (Beschreibung, Parameter) und der Inhalt von benutzerdefinierten HTML-Modulen angehakt.
- Tabellen von JoomGallery, Logs, Caches und des Systems werden nicht angezeigt. Eine Spalte, die nicht in der Liste steht, kann als `tabelle.spalte` hinzugefügt werden.
- Es wird nichts durchsucht oder depubliziert, wenn keine Spalte gewählt ist.

## Berichte
Jeder Lauf speichert einen Bericht in `administrator/logs/joomgallerytasks` (oder dem in den Plugin-Optionen eingestellten Ordner, vorzugsweise außerhalb des Web-Roots).

- **CSV**: jedes Bild mit Kategorie, Status und Fundort, dem **SQL**, das es depubliziert, und dem **Undo SQL**.
- **HTML**: die Einstellungen, Summen und eine Liste von bis zu 25 unbenutzten Bildern. Jede Bild-ID verlinkt auf die Bearbeitungsseite des Bildes im Backend.
- **Aufgabenlog**: dasselbe in Kurzform, nach *Test ausführen* sichtbar.

Öffne sie unter *Berichte* im Aufgabenformular (nur Super-User). Die letzten 10 Berichte pro Aufgabe bleiben erhalten.

## Einen Lauf rückgängig machen
Es gibt kein Backup. Bei eingeschaltetem *In Datenbank schreiben* wird die CSV zuerst gespeichert und geprüft, und der Lauf ist eine einzige Datenbanktransaktion, die bei einem Fehler zurückgerollt wird. Um einen Lauf rückgängig zu machen, führe das *Undo SQL* aus der CSV aus (es setzt `published` zurück auf `1`).

## Sicherheit
- In Datenbank schreiben ist standardmäßig aus.
- Berichte sind für das Web gesperrt: zufällige Dateinamen, Schutzdateien im Ordner, nur von Super-Usern per Token zu öffnen.
- CSV-Zellen, die mit `=`, `+`, `-` oder `@` beginnen, erhalten ein Apostroph gegen Tabellenkalkulations-Formeln.

## Fehlerbehebung
- **Exit-Code 5**: Die Aufgabe meldete einen Fehler und nichts wurde geändert. Siehe das Aufgabenlog.
- **„Der Berichtsordner ist nicht beschreibbar“**: Mache ihn beschreibbar oder lege in den Plugin-Optionen einen anderen Ordner fest.
- **Excel schneidet eine lange Zelle ab**: Die CSV selbst ist vollständig.

[English](Unpublish-unused-images)
