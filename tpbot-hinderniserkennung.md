
# TPBot Basics - Hinderniserkennung

### @activities true

## 05 - Hinderniserkennung

### Willkommen @showdialog

👀 Willkommen zu deiner fünften Mission!
💡 Tipp:

Wenn du einmal nicht weiterkommst,
klicke auf die Glühbirne.

Dort findest du eine passende Vorlage
für deine Programmierblöcke.

Versuche aber immer zuerst,
die Aufgabe selbstständig zu lösen.

Dein Roboter kann bereits fahren,
Kurven machen und seine Beleuchtung steuern.

Aber kann dein Roboter auch Hindernisse erkennen?

An seiner Vorderseite befinden sich zwei
kleine Öffnungen, die wie Augen aussehen.

Das ist der Ultraschallsensor.

Er sendet Schallwellen aus und empfängt
das Echo von einem Hindernis.

Aus der Laufzeit des Schalls berechnet
er die Entfernung zum Hindernis.

Heute lernst du, Entfernungen zu messen
und auszuwerten.

Dein Roboter bleibt bei dieser Mission stehen.

Los geht's!

### Bereite deinen Roboter vor

Öffne die Kategorie **TPBot**.

Stelle im Block **beim Start**
beide Motoren auf den Wert 0.

Schalte die Scheinwerfer aus,
indem du die Farbe Schwarz auswählst.

Öffne anschließend die Kategorie
**Variablen**.

Erstelle eine neue Variable mit
dem Namen Abstand.

Eine Variable ist wie eine kleine
Schachtel, in der dein Roboter
einen Wert speichern kann.

Setze die Variable Abstand auf 0.

Zeige anschließend das
Strichmännchen an.

```blocks
let Abstand = 0
TPBot.setWheels(0, 0)
TPBot.headlightColor(0x000000)
Abstand = 0
basic.showIcon(IconNames.StickFigure)
```

### Taste A - Entfernung messen

Öffne die Kategorie **Eingabe**.

Erstelle einen Block für die Taste A.

Schalte zunächst die Scheinwerfer aus.

Öffne die Kategorie **Variablen**.

Füge den Block **setze Abstand auf** hinzu.

Öffne die Kategorie **TPBot**.

Suche den Block für die Entfernungsmessung
des Ultraschallsensors.

Stecke diesen Block in den Wert
der Variable Abstand.

Wähle die Einheit cm aus.

Öffne die Kategorie **Grundlagen**.

Füge den Block **zeige Zahl** hinzu.

Ziehe die Variable Abstand hinein.

Damit zeigt dein Roboter die gemessene
Entfernung auf der LED-Matrix an.

```blocks
input.onButtonPressed(Button.A, function () {
    TPBot.headlightColor(0x000000)
    Abstand = TPBot.sonarReturn(TPBot.SonarUnit.Centimeters)
    basic.showNumber(Abstand)
})
```

Ein Messwert von 0 kann bedeuten,
dass kein gültiges Echo empfangen wurde.

Im normalen Simulator steht dir der echte
Ultraschallsensor nicht zur Verfügung.

Deshalb bauen wir jetzt eine Testfunktion.

### Taste B - Ein Hindernis simulieren

Erstelle einen weiteren Block
für die Taste B.

Schalte zunächst die Scheinwerfer aus.

Setze die Variable Abstand auf 10.

Zeige anschließend die Variable
Abstand als Zahl an.

Dein Roboter verwendet jetzt einen
künstlichen Messwert von 10 Zentimetern.

Damit kannst du ein Hindernis
auch ohne echten Roboter simulieren.

```blocks
input.onButtonPressed(Button.B, function () {
    TPBot.headlightColor(0x000000)
    Abstand = 10
    basic.showNumber(Abstand)
})
```


### Taste A+B - Ein Hindernis erkennen

Jetzt soll dein Roboter selbst
eine Entscheidung treffen.

Dazu benötigt er eine Bedingung.

**Was ist eine Bedingung?**

Stell dir vor, du möchtest nach
draußen gehen.

- Wenn es regnet, dann ziehst du
  eine Regenjacke an.
- Ansonsten brauchst du keine Regenjacke.

Genau so funktioniert eine Entscheidung
in einem Computerprogramm.

Der Computer überprüft eine Bedingung.

Das Ergebnis kann wahr oder falsch sein.

Wenn die Bedingung wahr ist,
führt er die entsprechenden Befehle aus.

**1. Erstelle deine erste Bedingung**

Öffne die Kategorie **Eingabe**.

Erstelle einen Block für die Tasten A+B.

Öffne anschließend die Kategorie **Logik**.

Suche den Block **wenn ... dann**.

Ziehe ihn in den Block für die
Tasten A+B.

Du siehst hinter dem Wort **wenn**
ein sechseckiges Feld.

Hier wird die Bedingung eingesetzt.

**2. Erstelle einen Vergleich**

Bleibe in der Kategorie **Logik**.

Suche den Vergleichsblock mit
zwei Zahlenfeldern und einem
Vergleichszeichen dazwischen.

Du kannst verschiedene
Vergleichszeichen auswählen:

- '=' bedeutet gleich.
- '<' bedeutet kleiner als.
- '>' bedeutet größer als.

Wähle das Gleichheitszeichen = aus.

Ziehe den Vergleichsblock in das
sechseckige Feld hinter **wenn**.

**3. Setze deine Variable ein**

Öffne die Kategorie **Variablen**.

Ziehe die Variable Abstand in das
linke Zahlenfeld des Vergleichsblocks.

Trage in das rechte Zahlenfeld
die Zahl 0 ein.

Deine erste Bedingung lautet jetzt:

**Wenn Abstand gleich 0 ist, dann ...**

Was soll dein Roboter in diesem Fall tun?

Öffne die Kategorie **TPBot**.

Füge den Block für die Scheinwerferfarbe
in den Bereich **dann** ein.

Wähle die Farbe Schwarz.

Öffne die Kategorie **Grundlagen**.

Füge den Block **zeige Symbol** hinzu.

Wähle das Strichmännchen aus.

Damit hast du deine erste
logische Entscheidung programmiert!

**4. Füge eine weitere Bedingung hinzu**

Am Wenn-Dann-Block findest du
eine kleine Schaltfläche mit einem
Pluszeichen (+).

Klicke auf dieses Pluszeichen.

Damit kannst du weitere Bedingungen
oder einen Ansonsten-Bereich hinzufügen.

Erweitere deinen Block so, dass er
einen weiteren Bereich mit einer
Bedingung besitzt.

Öffne erneut die Kategorie **Logik**.

Ziehe einen weiteren Vergleichsblock
in das neue sechseckige Feld.

Wähle diesmal das Zeichen
kleiner als (<).

Ziehe die Variable Abstand
in das linke Zahlenfeld.

Trage rechts die Zahl 20 ein.

Deine zweite Bedingung lautet:

**Wenn Abstand kleiner als 20 ist, dann ...**

Füge folgende Befehle hinzu:

- Scheinwerferfarbe Rot einstellen.
- Trauriges Gesicht anzeigen.

Dein Roboter erkennt damit,
dass ein Hindernis zu nah ist.

**5. Was passiert ansonsten?**

Jetzt fehlt noch der Fall,
dass genügend Abstand vorhanden ist.

Erweitere deinen Logikblock über
das Pluszeichen um einen
Ansonsten-Bereich, falls dieser
noch nicht vorhanden ist.

Dieser Bereich benötigt keine
weitere Bedingung.

Er wird ausgeführt, wenn keine
der vorherigen Bedingungen
erfüllt wurde.

Füge dort folgende Befehle hinzu:

- Scheinwerferfarbe Grün einstellen.
- Fröhliches Gesicht anzeigen.

**6. Überprüfe deine Entscheidung**

Dein Roboter unterscheidet jetzt
drei verschiedene Situationen:

- Abstand gleich 0:
  Kein gültiger Messwert.

- Abstand kleiner als 20:
  Hindernis zu nah.

- Ansonsten:
  Mindestens 20 Zentimeter Abstand gemessen.

💡 Überprüfe dein Programm!

Klicke auf die Glühbirne, um dir
die Musterlösung anzusehen.

Vergleiche deine Programmierblöcke
mit der angezeigten Vorlage.


```blocks
input.onButtonPressed(Button.AB, function () {
    if (Abstand == 0) {
        TPBot.headlightColor(0x000000)
        basic.showIcon(IconNames.StickFigure)
    } else if (Abstand < 20) {
        TPBot.headlightColor(0xff0000)
        basic.showIcon(IconNames.Sad)
    } else {
        TPBot.headlightColor(0x00ff00)
        basic.showIcon(IconNames.Happy)
    }
})
```

Herzlichen Glückwunsch!

Du hast deinem Roboter beigebracht,
eine eigene Entscheidung zu treffen.


### Teste deine Hinderniserkennung

Jetzt bist du der Roboter-Tester!

Starte den Simulator über die Schaltfläche 🔄
unterhalb des micro:bit neu.

Überprüfe anschließend alle Funktionen:

- Beim Start erscheint das Strichmännchen.
- Taste B erzeugt einen Testwert von 10 cm.
- Auf der LED-Matrix erscheint die Zahl 10.
- Warte, bis die Zahlenanzeige beendet ist.
- Drücke anschließend die Tasten A+B.
- Ein trauriges Gesicht erscheint.

Mit einem echten TPBot kannst du
zusätzlich die Taste A testen.

Stelle dazu einen Gegenstand ungefähr
10 Zentimeter vor den Ultraschallsensor.

Drücke Taste A und warte,
bis die Entfernung angezeigt wurde.

Drücke anschließend Taste A+B.

Die Scheinwerfer sollten rot leuchten.

Verändere die Position des Gegenstandes
und wiederhole die Messung.

Die Scheinwerfer kannst du nur am
echten Roboter überprüfen.

Die Motoren bleiben während der
gesamten Mission ausgeschaltet.

```blocks
let Abstand = 0

TPBot.setWheels(0, 0)
TPBot.headlightColor(0x000000)
Abstand = 0
basic.showIcon(IconNames.StickFigure)

input.onButtonPressed(Button.A, function () {
    TPBot.headlightColor(0x000000)
    Abstand = TPBot.sonarReturn(TPBot.SonarUnit.Centimeters)
    basic.showNumber(Abstand)
})

input.onButtonPressed(Button.B, function () {
    TPBot.headlightColor(0x000000)
    Abstand = 10
    basic.showNumber(Abstand)
})

input.onButtonPressed(Button.AB, function () {
    if (Abstand == 0) {
        TPBot.headlightColor(0x000000)
        basic.showIcon(IconNames.StickFigure)
    } else if (Abstand < 20) {
        TPBot.headlightColor(0xff0000)
        basic.showIcon(IconNames.Sad)
    } else {
        TPBot.headlightColor(0x00ff00)
        basic.showIcon(IconNames.Happy)
    }
})
```

### Zusatzaufgabe - Verschiedene Entfernungen

⭐ Jetzt bist du der Sensor-Entwickler!

Verändere den Testwert für die Taste B.

Setze die Variable Abstand zunächst auf 40.

```blocks
input.onButtonPressed(Button.B, function () {
    TPBot.headlightColor(0x000000)
    Abstand = 40
    basic.showNumber(Abstand)
})
```

Starte den Simulator neu.

Drücke Taste B und anschließend
Taste A+B.

Erscheint jetzt ein fröhliches Gesicht?

Probiere weitere Entfernungen aus:

- 0 Zentimeter
- 5 Zentimeter
- 19 Zentimeter
- 20 Zentimeter
- 21 Zentimeter
- 50 Zentimeter

Was passiert an der Grenze
von 20 Zentimetern?

Verändere anschließend die Grenze
für die Hinderniserkennung.

Kannst du deinem Roboter beibringen,
bereits bei weniger als 30 Zentimetern
eine Warnung anzuzeigen?

### Mission erfüllt! @showdialog

🎉 Herzlichen Glückwunsch!

Dein Roboter kann jetzt seine
Umgebung wahrnehmen.

Du hast gelernt:

- Wie ein Ultraschallsensor funktioniert.
- Entfernungen in Zentimetern zu messen.
- Messwerte in Variablen zu speichern.
- Sensorwerte zu simulieren.
- Ein Hindernis durch eine Entscheidung
  zu erkennen.

Du bist bereit für deine nächste Mission:

06 - Autonomes Fahren

Dort lernt dein Roboter, selbstständig
auf Hindernisse zu reagieren und
seine Fahrtrichtung zu ändern.

```package
tpbot=github:elecfreaks/pxt-TPBot#v2.0.7
```
