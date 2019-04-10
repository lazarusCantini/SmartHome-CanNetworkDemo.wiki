Nachdem mit Hilfe eines leeren Arduino Sketches ein neues Projekt in Atmel Studio angelegt wurde, müssen noch die Arduino Libraries für das CAN Netzwerk und den verwendeten CAN Controller eingebunden werden. Für die Kommunikation mit dem Controller benötigt es außerdem noch die SPI Bibliothek.

![Ordnerstruktur für Arduino Libraries in Atmel Studio](https://github.com/lazarusCantini/SmartHome-CanNetworkDemo/blob/beta/Bilder/Arduino_Libraries_in_AtmelStudio.png)

Nachdem die Ordner im Windows Explorer verschoben wurden, werden die Dateien jedoch noch nicht im Atmel Studio Solution Explorer angezeigt. Hierfür klicken wir in der Titelleiste des Solution Explorer auf das Icon "Show all Files":
![Atmel Studio Solution Explorer Icon "Show all Files"](https://github.com/lazarusCantini/SmartHome-CanNetworkDemo/blob/beta/Bilder/AtmelStudio%20Solution%20Explorer%20Show%20all%20Files.png)

Danach einen Rechtsklick auf die benötigte Datei oder einen ganzen Ordner und im Kontextmenü auf "Include in Project" klicken:
![Atmel Studio Solution Explorer Kontextmenü "Include in Project"](https://github.com/lazarusCantini/SmartHome-CanNetworkDemo/blob/beta/Bilder/AtmelStudio%20Solution%20Explorer%20Include%20in%20Project.png)

Das ganze mit den *.h und den *.cpp Dateien machen:
![Alle Dateien sind dem Projekt hinzugefügt](https://github.com/lazarusCantini/SmartHome-CanNetworkDemo/blob/beta/Bilder/AtmelStudio%20Solution%20Explorer%20Alle%20Dateien%20im%20Projekt.png)

