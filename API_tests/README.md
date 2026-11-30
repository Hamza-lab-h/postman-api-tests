API Authentication Learning

API Testing Lernprojekt mit Postman und Newman

Verwendete Tools 
.Postman
.Newman
.RESTful Booker API
.HTML Extra Reporter 

Projektstruktur 
API Authentication Learning 
├── Happy Path
│   ├── Buchung anlegen
│   ├── Buchung lesen
│   ├── Auth erstellen
│   ├── Buchung ändern
│   └── Entfernen

└── Negativtests
    ├── Login falsches Passwort
    ├── Booking 999999
    └── Request ohne Body

Testfälle 

Happy Path 

.Buchung erstellen 
.Buchung abrufen bzw. Lesen 
.Authentifizierungs-Token erstellen 
.Buchung ändern 
.Buchung löschen 

Negativtests

.Anmeldung mit ungültigen Zugangsdaten
.Buchung nicht gefunden (404)
.Request ohne Body 

 Ausführung mit Newman
 
 Alle Tests ausführen:

newman run "API Authentication Learning_2.postman_collection.json" -e restful-booker.postman_environment
Nur Happy Path ausführen:

newman run "API Authentication Learning_2.postman_collection.json" -e restful-booker.postman_environment --folder "Happy Path"
Nur Negativtests ausführen:

newman run "API Authentication Learning_2.postman_collection.json" -e restful-booker.postman_environment --folder "Negativtests"

Beispielergebnisse

Erfolgreicher Happy-Path-Lauf
5 Requests ausgeführt
6 Assertions erfolgreich
0 Fehler

Screenshots 

Erfolgreicher Happy-Path-Lauf
Newman HTML Dashboard
Negativtest (404 Not Found)