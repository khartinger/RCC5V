<a name="up"></a>
<table><tr><td><img src="/images/RCC5V_Logo_96.png"></img></td><td>
<h1>Modul 04: Viertelkreis R2</h1><b><big>Kleinster Modul für Viertelkreis mit Radius R2 Gleisen.</big></b><br>  
Stand: 28.11.2026    &nbsp; &nbsp; &nbsp; &nbsp;
<a href="#TableOfContents">→ Inhaltsverzeichnis</a>&nbsp; &nbsp; &nbsp; &nbsp;
<a href="README.md">→ English version</a>
</td></tr></table>

<a name="x10"></a>   

# 🛠️ Worum geht es?

Diese Anleitung beschreibt den Bau des N-Spur-Gleis-Moduls M04 „Viertelkreis R2“. Dabei werden drei Ziele verfolgt:  
* Möglichst geringe Baugröße  
* Verwendung von 3D-gedruckten Teilen  
* Bau des Rahmens auch ohne 3D-Druck-Teile  

➤ Um die kleinstmögliche Modulgröße von 35 cm x 35 cm zu erreichen, werden ausschließlich Schienen des Radius R2 (225,6 mm) verwendet.  
➤ Statt der 3D-Druckteile kann 10 mm dickes Sperrholz verwendet werden. 

Das Bild zeigt das technisch fertige Modul ohne Landschaftsgestaltung.  

![Modul M04](./images/300_M04_Modul_mit_Gleis.png "Modul M04")   
_Bild 1: Rahmen mit Grundplatte und Gleisen._   

## Eigenschaften des Moduls
|                |                                                    |   
|----------------|----------------------------------------------------|   
| Modulgröße     | 35 x 35 cm²                                       |   
| Gleismaterial  | Fleischmann Spur-N-Gleis mit Schotterbett |   
| Gleisbild      | Viertelkreis R2 |   
| Elektrischer Anschluss | 2x 25-poliger SUB-D-Stecker (nach NEM 908D, je 1x WEST und OST) <br> 2x 20-poliger Stecker |   
| Fahrstrom     | Analog- oder DCC-Betrieb |   
| Steuerung der Schaltkomponenten | <b><i>Falls Schaltkomponenten vorhanden sind:</i></b><br> * Händisch direkt an der Modulvorderseite <br> * über DCC <br> * durch MQTT-Nachrichten (über WLAN) |   
| Bedienelemente mit Rückmeldung | <b><i>Wenn gewünscht:</i></b><br>1x OLED-Display und Taster <br> 1x Fahrstromerkennung mit Abschaltemöglichkeit (Block TUI, DCC 41) |   
| WLAN           | SSID: &nbsp; &nbsp; &nbsp; `Raspi11` <br> Passwort: `12345678` |   
| MQTT: IP-Adresse des Brokers (Host) | `10.1.1.1` |   

<a name="TableOfContents"></a>   

# Inhaltsverzeichnis   
* [1. Vorbereitung und Einkauf](#x10)   
* [2. Bau des Modul-Rahmens](#x20)   
* [3. Aufbau des Gleisplans](#x30)   
* [4. Elektrische Verdrahtung des Moduls](#x40)   
* [5. Steuerungssoftware](#x50)   
* [6. Probebetrieb](#x60)   
* [7. Abschlie&szlig;ende Arbeiten](#x70)   

[Zum Seitenanfang](#up)   
<a name="x10"></a>   
<a name="x11"></a>   

# 1. Vorbereitung und Einkauf
## 1.1 Entwurf des Gleisplans
### 1.1.1 Allgemeines zu Gleisplänen
Beim Erstellen eines Gleisplans sind zwei Dinge zu beachten: das Lichtraumprofil und die Höhe des Gleisaufbaus.   
Das __Lichtraumprofil__ gibt an, wieviel Platz (vor allem von langen Waggons) neben dem Gleis benötigt wird. Dies ist vor allem bei engen Radien wichtig.   
Für den Radius R2 benötigt man eine Gesamt-Gleisbreite von 27 + 2 · 7 = 41 mm.   
![Lichtraumprofil](/images/300_lichtraumprofil.png "Lichtraumprofil")   
_Bild 2: Lichtraumprofil_   

Die __Höhe des Gleisaufbaus__ (Bahnkörper) ist für die Landschaftsgestaltung und bei mehrstöckigen Anlagen oder Tunnels wichtig. Man kann verschiedene Ebenen unterscheiden.   
* E0 . . . . . Oberkante der Basisplatte (= 6 cm über einer Tischplatte). Auf dieser Ebene werden der Bahndamm und, darauf aufbauend, das Schotterbett aufgesetzt.   
* E5 . . . . . Oberkante des Bahndamms. Auf dieser Ebene setzt das Schotterbett auf.   
* E8 . . . . . Auf dieser Ebene liegt das Modellgleis. Hier werden auch Modell-Bahnsteige und Bahnhöfe platziert. In der Realität gibt es diese Ebene eigentlich nicht, da sie mitten in der Höhe des Schotterbettes liegt.   
* E10 . . . . . Oberkante des Schotterbettes bzw. Unterkante des Gleises.   
* E12 . . . . . Oberkante des Gleises. Straßen für Bahnübersetzungen sollten dieses Niveau haben, wobei Bahnübergang-Bausätze oft eine Art "Rampe" bzw. Auffahrt haben, weil die Bausätze üblicherweise auf Ebene E8 platziert werden.   

![Aufbau Bahnkörper](/images/300_aufbau_bahnkoerper.png "Aufbau Bahnkörper")   
_Bild 3: Aufbau des Bahnkörpers_   

[Zum Seitenanfang](#up)
