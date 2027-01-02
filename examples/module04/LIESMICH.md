<a name="up"></a>
<table><tr><td><img src="/images/RCC5V_Logo_96.png" alt="RCC5V Logo"></td><td>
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

Beim Erstellen eines Gleisplans sind zwei Punkte besonders wichtig:

- **Lichtraumprofil:** Es beschreibt den Platzbedarf neben dem Gleis, insbesondere für lange Waggons. Das ist vor allem bei engen Gleisradien zu beachten.

  Beim Radius R2 wird beispielsweise eine Gesamt-Gleisbreite von `27 + 2 × 7 = 41 mm` benötigt.

  ![Lichtraumprofil](/images/300_lichtraumprofil.png "Lichtraumprofil")  
  _Bild 2: Lichtraumprofil_  

- **Höhe des Gleisaufbaus (Bahnkörper):** Sie ist wichtig für die Landschaftsgestaltung sowie bei mehrstöckigen Anlagen und Tunneln.

  Für den Gleisaufbau werden folgende Höhenebenen verwendet:

  | Ebene | Beschreibung |
  |---|---|
  | **E0** | Oberkante der Basisplatte (6 cm über der Tischplatte). Darauf wird der Bahndamm aufgebaut. |
  | **E5** | Oberkante des Bahndamms. Auf dieser Ebene liegt das Schotterbett. |
  | **E8** | Höhe des Modellgleises. Auf dieser Ebene werden auch Bahnsteige und Bahnhöfe platziert. Die Ebene liegt innerhalb des Schotterbetts und hat daher kein direktes Vorbild in der Realität. |
  | **E10** | Oberkante des Schotterbetts bzw. Unterkante des Gleises. |
  | **E12** | Oberkante des Gleises. Straßen an Bahnübergängen sollten diese Höhe erreichen. Viele Bahnübergang-Bausätze werden allerdings auf E8 montiert und benötigen deshalb eine entsprechende Auffahrt. |

  ![Aufbau Bahnkörper](/images/300_aufbau_bahnkoerper.png "Aufbau Bahnkörper")  
  _Bild 3: Aufbau des Bahnkörpers_  

### 1.1.2 Entwurf des Gleisplans

Der Gleisplan wird in zwei Schritten erstellt:

1. **Grundplanung:** Zunächst wird der Gleisverlauf so entworfen, dass er den gewünschten Anforderungen entspricht.
2. **Elektrische Anschlüsse:** Anschließend werden die Positionen der Stromversorgung und der Gleisisolierungen festgelegt.

   Dabei kann es notwendig sein, Gleise zu teilen, um beispielsweise zweipolige Anschlusskabel (Fleischmann 22217) oder Isolierschienenverbinder (Fleischmann 9403) einzubauen.

Der folgende Gleisplan wurde mit dem Programm [AnyRail](https://www.anyrail.com/) erstellt.

![M04 Gleisplan](./images/300_m04_gleisplan.png "M04 Gleisplan")  
_Bild 4: Gleisplan_  

**Zeichenerklärung:**
- Dunkelgraue Dreiecke: Gleisisolierungen (Isolierschuhe)
- Braune und rote Kreise: Fahrstromeinspeisungen

<a name="x12"></a>   

## 1.2 Schienenkauf - St&uuml;ckliste
Zum Bau des Moduls werden folgende Gleise und Zubeh&ouml;r ben&ouml;tigt:   
| Anzahl | Nummer | Name | Euro/Stk | Euro |   
| :---: | :---: | :--- |  ---: |  ---: |   
| 2 | 9125 | Bogen Radius 225,6mm, Winkel 45° (R2) | 4,40 | 8,80 |   
| 1 | 9403 | Isolierschienenverbinder | 6,90 | 6,90 |   
| 1 | 22217 | 2-poliges Anschlusskabel | 4,90 | 4,90 |   
   
Gesamtkosten 2026: ca. 21 Euro   

<a name="x13"></a>   

## 1.3 Rahmen
### 1.3.1 Modulrahmen

Der 35 x 35 cm² große Modulrahmen ist 6 cm hoch und besteht aus zwei Seitenteilen ("Ost" und "West"), sechs Längsteilen sowie einer Querstrebe. Die Geländeplatte wird in den Rahmen eingelegt.
Die Teile des Rahmens können entweder aus Holz hergestellt oder mit dem 3D-Drucker gedruckt werden. Auch eine gemischte Bauweise ist möglich.

### 1.3.2 Holzkauf für Modul 35 x 35 cm²

__Pappelsperrholz 10 mm__   
| St&uuml;ck | Abmessung     | Kurzbezeichnung | Verwendung             |   
|:-----:|:-------------:|:--------:|:-----------------------|   
|   1   | 330 x 330 mm² |     -    | Gel&auml;nde-Grundplatte    |   

> __*Für Holzrahmen*__:  
> __Pappelsperrholz 10 mm__  
> | Stück | Abmessung     | Kurzbezeichnung | Verwendung             |   
> |:-----:|:-------------:|:---------------:|:-----------------------|   
> |   2   | 250 x **70** mm²  | Ra1, Ra5 | Rahmen Anschlussstellen |   
> |   2   | 253,8 x 60 mm² | Ra2, Ra4 | Rahmen außen, gerade |  
> |   1   | 127,8 x 60 mm² | Ra3 | Rahmen außen, schräg |  
> |   1   | 69,5 x 60 mm² | Ra7 | Rahmen innen, schräg |  
> |   2   | 55 x 60 mm² | Ra6, Ra8 | Rahmen innen, gerade |  
> |   1   | 300 x **50** mm² | Ri1 | Querstrebe (innen, schräg) |  

__*3D-Druck*__:  
Ist die Grundfläche des 3D-Druckers größer als 350 x 350 mm², so könnte man den Modulrahmen direkt drucken. In diesem Beispiel wir der Rahmen aber in Standard-3D-Teile und "Sonderteile" zerlegt.  
Alle benötigten Freecad-Dateien befinden sich im Unterverzeichnis `3d/fcstd`.  

| Stück | Verwendung | 3D-Datei |  
|:-----:|:----------:|:--------:|  
|   2   | Anschlussrahmen | [frame_side_single-track_261013.FCStd](./3d/fcstd/frame_side_single-track_261013.FCStd) |  



![M04 Schräge Rahmenteile](./images/300_m04_frame_cross_dim.png "M04 Schräge Rahmenteile")  
_Bild .: Abmessungen der schrägen Rahmenteile_  

[Zum Seitenanfang](#up)
