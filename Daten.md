Die Inhalte der Datenspaziergänge, die durch die App zur Verfügung gestellt werden basiert auf einer einzelnen JSON - Datei, die sowohl die Struktur, als auch die Inhalte das Spaziergangs wiedergibt.

Die JSON Datei ist eine Sammlung von angebotenen Spaziergängen für die App. Ein Beispiel für die Strucktur befindet sich in einer [Demodatei](https://github.com/Datenschule/datenspaziergang-app/blob/master/src/assets/data/mock.json)

Die Datei muss content.json heißen und unter "/src/assets/data" abgelegt werden.

## Spaziergang

Jeder Spaziergang besteht aus einigen Metadaten und den einzelnen Stationen:

```
{
    "id": 0,
    "name": "Spaziergang Kreuzberg",
    "location": "Berlin-Kreuzberg",
    "preview_image": "/assets/images/datawalk.png",
    "description": "Berlin-Kreuzberg ist bunt und politisch: Der öffentliche Raum ist geprägt von zahlreichen Stories - von Hausbesetzungen, über Barrierefreiheit bis hin zu Baumpolitik. Aber welche Daten erzählen die Geschichte des Bezirks? Und wie gestalten Menschen den öffentlichen Raum durch digitale Mittel? An insgesamt 5 Stationen zu den Themen Barrierefreiheit, Bildung und Umwelt lernst du neue Perspektiven auf das Berliner Szeneviertel kennen. Wir zeigen dir bei dieser Tour die spannendsten Orte in Kreuzberg und was du in offenen Daten alles über sie herausfinden kannst.<br /><br />Auf geht’s!",
    "entry": 1,
    "courseline": [
      [[13.425756,52.49896,39.5],[13.426009,52.498884,39.3]...[13.426119,52.499008,39.2]],
    "stations": [ ... ]
```

* **id:** eine Zahl zur eindeutigen Identifizierung
* **name:** der Name des Spaziergangs, der in der App sichtbar wird
* **description:** eine Beschreibung die auf der Übersichtsseite des Spaziergangs angezeigt wird
* **entry:** die Id der ersten station
* **courseline:** Ein Array von Geokoordinaten, das den Kursverlauf beschreibt. 
* **stations:** Liste der Stationen
