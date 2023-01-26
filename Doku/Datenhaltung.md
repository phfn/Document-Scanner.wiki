# Datenhaltung

Grundsätzlich gibt es 2 Datenhaltungsmodelle: Firebase und SQLite/Rooms
Firebase ist die neuere Version und hat den Vorteil Cloudsync zu ermöglichen. Diese Version ist noch nicht polished.
SQLite/Rooms ist die alte Version. Hier werden alle Daten lokal gehalten. Diese Version findet sich im Branch `without_firebase`


## Firebase
Bei firebase wird pro Nutzer eine users sammlung angelegt. Diese enthält eine `documents` Sammlung.
Jedes Dokument enthält einen `title`, eine Liste mit `tags` und eine `images` List.
Bilder werden beim erstellen von Dokumenten in den Firebase Storage hoch geladen.
Dabei hat jedes Bild als Dateiname eine UUID, welche in der `images` Liste eines Dokuments gespeichert wird.

## SQLite/Rooms
Hier werden Daten in einer lokalen SQLite Datenbank gehalten.
Alle Anfragen laufen hierbei über Rooms.
Es gibt die Klassen "Document", "Image" und "Tag", zusätzlich noch "DocumentImageRelation" und "DocumentTagRelation".
Für jede dieser Klassen erstellt Rooms eine Tabelle.
Dabei hat Document einen Title, Image eine URI und Tag einen Name.
Zusätzlich hat jede auch noch einen ID.
Bilder werden beim Hinzufügen ins Dokument in den Internen Speicher der App geladen.
Zugriff auf die Daten bekommt man über `DocumentDAO`.



