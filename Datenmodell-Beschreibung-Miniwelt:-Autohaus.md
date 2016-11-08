* Reparaturart ist z.B. Reifenwechsel, Polieren
* Kunde username ist unique und KundenID primary key
* Werkstätte hat Autoteile in einer bestimmten Menge. Wenn ein Teil für eine Reparatur verwendet wird, so wird der Lagerbestand verringert. Sobald der Bestand ein Minimum erreicht, muss eine Nachbestellung erfolgen. Die Teile werden von dem Zentrallager bestellt, welches am nähsten beim Standort dieses Autohauses liegt. 
  Annahme: Bestand im Zentrallager ist unendlich.
* Kunde kann Auto immer am nächsten Tag abholen egal welche Reparatur vorgenommen wird.


Beispielhafter Ablauf: 
Kunde hat ein Problem -> benötigt Reparatur -> findet Werkstätte, die diese anbietet -> Insert in Rechnung mit empty preis und datum -> inserts in Reparatur -> wenn Kunde Rechnung ausgestellt haben möchte, wird Gesamtpreis berechnet und ein update ausgeführt. Auch das Datum der Ausstellung wird gesetzt. 
