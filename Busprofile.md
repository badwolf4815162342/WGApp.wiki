This page explains how 'Busprofile' works and how it should be displayed on the iPad.

# Master/TableView

Der Table View soll Busprofilelemente mit Titel und Usericon zeigen.

[[/images/mockups/Busprofil.png|ALT TEXT]]

## Fragen:

* Wo soll der '+' Button sein, wenn die Tabelle gescrollt werden muss?
* Wie oder soll überhaupt über den Masterview ein Busprofil gelöscht werden können?

# DetailView

Der DetailView ist zum Bearbeiten der Busprofile und Strecken hinzufügen.

[[/images/mockups/Busprofil_New.png|ALT TEXT]]

## Fragen:

* Können beliebig viele Strecken angefügt werden? Wie ist die Meldung wenn voll? Scrollbar?
* Wie wählt man den User/ das Icon aus?
* Bearbeiten Button drücken? Wo? Überhaupt?
* * Erstmal ja ([#15](https://github.com/badwolf4815162342/WGApp/issues/15)) , später vllt ohne ...
* Speichern Button? Wo? Überhaupt? Wenn nicht, was muss vorhanden sein, damit das Busprofil in der DB angelegt wird? User darüber informieren?

## Models:

## Netzwer Requests:

### Host:

https://www.rmv.de/hapi/location.name

### Standart-Params:

format=json, acessId=?

### Path: Station suchen

location.name?input=frankfurt%20hauptbahnhof

### Path: Strecke suchen

### Path: Abfahrten einer Haltestelle suchen