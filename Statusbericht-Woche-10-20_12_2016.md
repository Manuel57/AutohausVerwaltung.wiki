# Allgemein
Aufgrund eines großen Problems mit dem NHibernate mapping, welches unsere volle Aufmerksamkeit bekam, wodurch die Arbeit an allen anderen Stellen unterbrochen werden musste und weiteren nachfolgend genannten plötzlich aufgetretenen Problemen mussten wir uns dazu entscheiden, features, welche nicht absolut für die fehlerfreie Ausführung der Lagerverwalung vonnöten sind, auf spätestens 10.1.2017 zu verschieben.

# Probleme, welche viel Zeit in Anspruch nahmen: 
* NHibernate mapping problem
* Reparatur konnte nicht eingelesen werden
Zuerst investierten wir Zeit in die Fehlersuche beim mapping, da wir dachten, dass es dabei ein Problem gibt. Allerdings stellte sich heraus, dass dies ein Problem in der Datenbank war. 
* GUI Problem - zugriff auf Button in listview nicht möglich

# Features, die bis spätestens 10.1 nachgeholt werden
sdo_geometry einsatz in Lagerverwaltung
bugfix Lagerverwaltung
schönes gui design in Lagerverwaltung und Benutzerverwaltung

# Erledigte Aufgaben
* LV GUI
* LV BL
* Geomaps mit statischen Testdaten (funktioniert in WPF Browser noch nicht)

# Erledigt in Iteration 2
## Benutzerwaltung
* Mapping vollständig (funktionierend) 
* Businesslogic vollständig implementiert 
* Rechnungsstellung (PDF Datei erstellen)
* Oracle docs
* Presentation layer vollständig 
* Möglichkeit setting zu verändern ( nur mit Commander Line Parameter --configure in der GUI öffnet sich ein Setting Dialog)
* Library für implementierungen, welche von mehreren C# Projekts benötigt werden
## Lagerverwaltung 
* GUI Aufbau
* GUI Grundfunktionen (noch kein sdo_geometry einsatz)
* BL Mapping (noch nicht vollständig)
* BL notwendige Manager

# Ziele
* bis 10.1.2017 verschobene Features, Werkstatt Anwendung
* bis 17.1.2017 Alle c# Anwendungen finished und getestet (inkl. unit testing)
* danach Webservice und
* java FX Anwendungen (oder Android Anwendung) bis Feber
