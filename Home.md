# Autohaus-Projekt



Mehrere Autohäuser über ein Gebiet verteilt, haben jeweils ein Lager, einen Verkauf und eine Werkstatt für Kunden. Nicht jede Werkstatt kann jedes Problem beheben. Außerdem gibt es 2 bis 3 Lager für Ersatzteile usw. Nicht jedes Lager hat alle Ersatzteile vorrätig. Kürzester Weg wird mit Oracle Spatial berechnet, falls mehrere Lager das gewünschte Teil besitzen.

Lagerverwaltung der Autohäuser: geplant als C# Desktop Anwendung mit Listen und Bestellmöglichkeiten bei dem, je nach Art des zu bestellenden Teiles, richtigen Lager. Außerdem ein simples Autolager wo einfach unbegrenzt Vorräte vorhanden sind( wegen Komplexität).

Dokumentenverwaltung: über Autoverkäufe, Service sowie Reparaturen der Kunden. Mittels Oracle Docs. Etwaige Rechnungserstellung?

Android App: für den Kunden -> anmelden. Bei nötiger Reparatur wird in der App mit Google Maps Karte? die Werkstatt welche frei und nah ist und der Weg dorthin angezeigt (Verbindung von Oracle Spatial mit Google Maps?). Bekommt Kunde Service Termin automatisch? (Er kann Zeitraum eingeben). „Bezahlung“ der Rechnung in der App(Verschlüsselung?).

Alles wird in einer Oracle Datenbank verwaltet (Kunden, Lager der Werkstätte, normale Lager, Werkstattstermine, Servicetermine der Kunden, Entfernungen und Standorte als Geoobjekt ,…). Zwischenschaltung von Web-Services zwischen DB und Apps.

<img src="https://drive.google.com/file/d/0B3iP4FDe-OG0MC1XbmtBUm5fQUk/view?usp=sharing"/>

