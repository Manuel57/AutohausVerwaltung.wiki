# Autohaus-Projekt

Mehrere Autohäuser über ein Gebiet verteilt, haben jeweils ein Lager, einen Verkauf und eine Werkstatt für Kunden. Nicht jede Werkstatt kann jedes Problem beheben. Außerdem gibt es 2 bis 3 Lager für Ersatzteile usw. Nichte jedes Lager hat alle Ersatzteile vorrätig.  Kürzester Weg wird mit Spartial berechnet, wenn 2 Lager das gewünschte Teil besitzen.

Lagerverwaltung der Autohäuser: geplant als C# Desktop App mit Listen und Bestellmöglichkeiten bei, je nach Art des zu bestellenden Teiles, richtigen Lagers. Außerdem ein simples Autolager wo einfach unbegrenzt vorhanden ist ( wegen Komplexität).

Dokumentenverwaltung: über Autoverkäufe, Service sowie Reparaturen der Kunden. Mittels Oracle Docs. Etwaige Rechnungserstellung?

AndroidApp: für den Kunden -> anmelden. Bei nötiger Reparatur wird in der App mit Google Maps Karte? die freie Werkstatt welche frei und nah ist und der Weg dorthin angezeigt(Verbindung von Oracle Spartial mit Google Maps?). Bekommt Service Termin automatisch? (Er kann Zeitraum eingeben). „Bezahlung“ der Rechnung in der App(verschlüsselung?).

Alles wird in einer Oracle Datenbank verwaltet (Kunden, Lager der Werkstätte, normale Lager, Werkstattstermine , Servicetermine der Kunden, Entfernungen und Standorte als Geoobjekt,…). Zwischenschaltung von Web-Services zwischen DB und Apps.


