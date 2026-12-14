# Geplante Aufgaben

Das Paket enthält ein Aufgaben-Plugin für den Joomla-Scheduler. Es fügt unter System, Geplante Aufgaben, Neu zwei Aufgaben hinzu:

- [[Link-Konvertierung|Link-conversion-de]]: konvertiert
  - den Pfad eines Bildes in eine JoomGallery-ID (falsch eingefügte Bilder korrigieren)
  - eine JoomGallery-ID in einen Pfad (wenn du JoomGallery entfernen willst)
  - JoomGallery-3-Tags und -URLs in JoomGallery 4 (Altlasten entfernen)
- [[Unbenutzte Bilder depublizieren|Unpublish-unused-images-de]]: sucht unbenutzte Bilder und depubliziert sie

Beide Aufgaben haben einen Schalter **In Datenbank schreiben** (standardmäßig aus, mit Warnung), schreiben einen Bericht mit dem SQL für jede Änderung und dem SQL zum Rückgängigmachen (zum Testen) und starten mit der Ausführungsregel *Manuell*, sodass sie nie von selbst laufen.

[English](Scheduled-tasks)
