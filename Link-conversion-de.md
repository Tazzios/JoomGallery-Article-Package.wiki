# Link-Konvertierung

Ändert, wie Beiträge und Module auf JoomGallery-Bilder verweisen, zum Beispiel von einem Dateipfad zu einer ID, sodass ein Foto in eine andere Kategorie verschoben werden kann, ohne die Beiträge zu beschädigen. Erstelle die Aufgabe unter System, Geplante Aufgaben, Neu, *JoomGallery - Link conversion*.

## Erste Schritte
1. Wähle die *Transformation*. Ein Infoblock zeigt, was sie tut.
2. Prüfe die Einstellungen dieser Transformation und *Wo suchen*.
3. Führe sie mit ausgeschaltetem *In Datenbank schreiben* aus (*Test ausführen*). Nichts wird geändert; du bekommst einen Bericht.
4. Lies den Bericht (HTML-Zusammenfassung, CSV mit jeder Änderung und ihrem SQL).
5. Schalte *In Datenbank schreiben* ein und führe sie erneut aus.
6. Prüfe einige Seiten. Die CSV enthält das *Undo SQL*, um zurückzugehen.

Eine neue Aufgabe startet mit der Ausführungsregel *Manuell*, läuft also nie von selbst.

## Einstellungen für jede Transformation
| Einstellung | Beschreibung |
|---|---|
| Transformation | *Pfad zu JoomGallery-ID*, *JoomGallery-ID zu Pfad* oder *JoomGallery 3 zu JoomGallery 4*. |
| Wo suchen | Die zu durchsuchenden Textspalten, siehe unten. |
| Zusätzliche Tabellenspalten | Spalten, die nicht in der Liste stehen, als `tabelle.spalte`. |
| Bericht speichern, Maximale Zeilen im Bericht, Aufzubewahrende Berichte | Siehe Berichte unten. |
| In Datenbank schreiben | Aus (Standard): nur der Bericht. Ein: ändert die Datenbank. Letztes Feld, mit Warnung. |

## Pfad zu JoomGallery-ID
Ändert Dateipfade in Verweise per ID.

| Einstellung | Beschreibung |
|---|---|
| Freitext wird | In Beiträgen und Modulen: *Tag* (Standard), ein Bild wird zu `{joomgallery:ID type=...}` mit Breite und Höhe; oder *Bild-URL*, das Bild bleibt und nur seine Adresse wird zur URL mit der ID. |
| Hyperlinks | Ein Link auf eine Bilddatei: *Link zur JoomGallery-Seite des Fotos* (Standard), *Direkt zum Foto verlinken* (URL mit der ID) oder *Unverändert lassen*. |

- Bild- und Medienfelder (z. B. das Einleitungsbild) werden immer in den Wert des Buttons *Aus JoomGallery wählen* konvertiert: `index.php?option=com_joomgallery&view=image&format=raw&id=12&type=detail`. Siehe [[Medienfeld|Media-form-field-de]].
- Ein Tag verwirft andere Attribute (class, alt); ein Tag hat nur die Optionen des [[Inhalts-Plugins|Content-plugin-de]].
- Der Alt-Text wird zum Titel des Bildes. Ein Pfad eines unbekannten Bildes bleibt unverändert.

## JoomGallery-ID zu Pfad
Ändert Tags und ID-Links zurück in Dateipfade: `{joomgallery:12 type=thumbnail width=100}` wird zu einem `<img>` mit dem Pfad dieses Bildes.

| Einstellung | Beschreibung |
|---|---|
| Hyperlinks | Ein Link auf ein Bild: *Nichts tun* (Standard), *Hyperlink entfernen* (der Inhalt bleibt) oder *Direkt zum Foto verlinken*. |

- Kategorie-Tags haben keinen Pfad: sie bleiben unverändert und werden im Bericht aufgelistet.
- Tags unbekannter Bilder bleiben unverändert und werden im Bericht aufgelistet.
- Optionen, die ein `<img>` nicht aufnehmen kann (`caption`, `linked`), entfallen.

## JoomGallery 3 zu JoomGallery 4
Ändert JoomGallery-3-Tags und -URLs in JoomGallery-4-Varianten (`{joomplu:12}` zu `{joomgallery:12}`, `joomplulink:12` zu `joomgallery:12`, `view=detail`-URLs zu `view=image`, `type=thumb|img|orig` zu `thumbnail|detail|original`). Keine zusätzlichen Einstellungen. Es setzt voraus, dass die IDs dieselben sind wie in JoomGallery 3; führe es nicht aus, wenn die Migration neue IDs erzeugt hat.

## Wo suchen
Eine Liste der Textspalten deiner Datenbank, gruppiert nach Erweiterung (Beiträge, benutzerdefinierte Felder, Kategorien, Module, Menüs usw.).

- Bei einer neuen Aufgabe sind die Beitragsspalten (Einleitungstext, Volltext, Bilder), die Kategoriespalten (Beschreibung, Parameter) und der Inhalt von benutzerdefinierten HTML-Modulen angehakt.
- Tabellen von JoomGallery, Logs, Caches und des Systems werden nicht angezeigt. Eine Spalte, die nicht in der Liste steht, kann als `tabelle.spalte` hinzugefügt werden.
- Spalten ohne Primärschlüssel werden durchsucht, aber nie geändert.
- Es wird nichts durchsucht oder geändert, wenn keine Spalte gewählt ist.

## Berichte
Jeder Lauf speichert einen Bericht in `administrator/logs/joomgallerytasks` (oder dem in den Plugin-Optionen eingestellten Ordner, vorzugsweise außerhalb des Web-Roots).

- **CSV**: jede geänderte Zeile mit dem geänderten Teil, dem **SQL** der Änderung und dem **Undo SQL**.
- **HTML**: die Einstellungen, Summen und einige Beispiele pro Spalte, mit Link zur CSV.
- **Aufgabenlog**: dasselbe in Kurzform, nach *Test ausführen* sichtbar.

Öffne sie unter *Berichte* im Aufgabenformular (nur Super-User). Die letzten 10 Berichte pro Aufgabe bleiben erhalten.

## Nicht geändert
- Unbekannte Pfade und unbekannte IDs.
- Ein Pfad mit Query (`photo.jpg?v=2`).
- Tags beim Wechsel zu einem Pfad in einem Medienfeld: übersprungen.

## Einen Lauf rückgängig machen
Es gibt kein Backup. Bei eingeschaltetem *In Datenbank schreiben* wird die CSV zuerst gespeichert und geprüft, und der Lauf ist eine einzige Datenbanktransaktion, die bei einem Fehler zurückgerollt wird. Um einen Lauf rückgängig zu machen, führe das *Undo SQL* aus der CSV aus, zum Beispiel in phpMyAdmin.

## Sicherheit
- In Datenbank schreiben ist standardmäßig aus.
- Berichte sind für das Web gesperrt: zufällige Dateinamen, Schutzdateien im Ordner, nur von Super-Usern per Token zu öffnen.
- CSV-Zellen, die mit `=`, `+`, `-` oder `@` beginnen, erhalten ein Apostroph gegen Tabellenkalkulations-Formeln.

## Fehlerbehebung
- **Exit-Code 5**: Die Aufgabe meldete einen Fehler und nichts wurde geändert. Siehe das Aufgabenlog.
- **Leere Vorschau des Einleitungsbildes**: Das Feld enthält eine URL mit der ID; das Bild wird auf der Website trotzdem angezeigt.
- **„Der Berichtsordner ist nicht beschreibbar“**: Mache ihn beschreibbar oder lege in den Plugin-Optionen einen anderen Ordner fest.
- **Excel schneidet eine lange Zelle ab**: Die CSV selbst ist vollständig.

[English](Link-conversion)
