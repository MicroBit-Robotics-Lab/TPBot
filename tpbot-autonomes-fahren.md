
# TPBot Basics - Autonomes Fahren

### @activities true

## 06 - Autonomes Fahren

### Willkommen @showdialog

🤖 Willkommen zu deiner sechsten Mission!

Dein Roboter kann bereits fahren,
Kurven machen und Hindernisse erkennen.

Bisher musstest du ihm jedoch immer
über die Tasten sagen, was er tun soll.

Heute ändert sich das!

Dein Roboter soll selbstständig
Entscheidungen treffen und fahren.

Das nennt man autonomes Fahren.

💡 Tipp:

Wenn du einmal nicht weiterkommst,
klicke auf die Glühbirne.

Dort findest du eine passende Vorlage
für deine Programmierblöcke.

Versuche aber immer zuerst,
die Aufgabe selbstständig zu lösen.

Teste zunächst alles im Simulator.

Teste den echten Roboter anschließend
gemeinsam mit einem Erwachsenen auf
einer freien und ebenen Bodenfläche.

Los geht's!

### Bereite deinen Roboter vor

Öffne die Kategorie **TPBot**.

Stelle im Block **beim Start**
beide Motoren auf den Wert 0.

Schalte die Scheinwerfer aus.

Öffne die Kategorie **Variablen**.

Erstelle eine Variable mit dem Namen
Abstand und setze sie auf 0.

Erstelle eine zweite Variable
mit dem Namen Fahren.

Diese Variable soll sich merken,
ob dein Roboter fahren darf.

Dafür benötigen wir diesmal
keine Zahl, sondern einen Wahrheitswert.

Es gibt zwei Wahrheitswerte:

- wahr
- falsch

Öffne die Kategorie **Logik**.

Suche den Block **falsch**.

Ziehe ihn in den Block
**setze Fahren auf**.

Dein Roboter darf beim Einschalten
noch nicht selbstständig fahren.

Zeige anschließend das
Strichmännchen an.

```blocks
let Abstand = 0
let Fahren = false
TPBot.setWheels(0, 0)
TPBot.headlightColor(0x000000)
Abstand = 0
Fahren = false
basic.showIcon(IconNames.StickFigure)
```

### Autonomes Fahren starten und beenden

Damit dein Roboter nicht einfach
beim Einschalten losfährt,
benötigen wir eine Starttaste.

Öffne die Kategorie **Eingabe**.

Erstelle einen Block für die Taste A.

Füge den Block **setze Fahren auf**
aus der Kategorie **Variablen** hinzu.

Öffne die Kategorie **Logik**.

Setze den Wert auf **wahr**.

Jetzt darf dein Roboter fahren.

Erstelle anschließend einen weiteren
Block für die Tasten A+B.

Setze die Variable Fahren auf **falsch**.

Stelle beide Motoren auf 0.

Schalte die Scheinwerfer aus.

Zeige das Strichmännchen an.

Damit kannst du das autonome
Fahren jederzeit beenden.

```blocks
input.onButtonPressed(Button.A, function () {
    Fahren = true
})

input.onButtonPressed(Button.AB, function () {
    Fahren = false
    TPBot.setWheels(0, 0)
    TPBot.headlightColor(0x000000)
    basic.showIcon(IconNames.StickFigure)
})
```

### Der Roboter denkt dauerhaft

Bisher hat dein Roboter meistens
auf einen Tastendruck reagiert.

Jetzt soll er seine Umgebung
ständig beobachten.

Dafür benötigen wir eine Schleife.

**Was ist eine Schleife?**

Eine Schleife wiederholt eine Aufgabe
immer wieder.

Stell dir vor, du fährst Fahrrad.

Du schaust nicht nur einmal nach vorne.

Du kontrollierst während der Fahrt
immer wieder, ob der Weg frei ist.

Genau das soll dein Roboter jetzt tun.

Öffne die Kategorie **Grundlagen**.

Suche den Block **dauerhaft**.

Falls sich dieser Block bereits auf
deiner Programmierfläche befindet,
verwende den vorhandenen Block.

Öffne die Kategorie **Logik**.

Ziehe einen Wenn-Dann-Block hinein.

Öffne die Kategorie **Variablen**.

Ziehe die Variable Fahren direkt
in das Bedingungsfeld hinter **wenn**.

Die Befehle innerhalb dieses Blocks
werden nur ausgeführt, wenn Fahren
den Wert wahr besitzt.

Füge dort den Block
**setze Abstand auf** hinzu.

Stecke den Block für die
Ultraschall-Entfernungsmessung hinein.

Wähle die Einheit cm aus.

```blocks
basic.forever(function () {
    if (Fahren) {
        Abstand = TPBot.sonarReturn(TPBot.SonarUnit.Centimeters)
    }
    basic.pause(100)
})
```

Jetzt misst dein Roboter selbstständig
immer wieder die Entfernung,
sobald du Taste A gedrückt hast.

### Der Roboter trifft Entscheidungen

Jetzt verbinden wir die Entfernungsmessung
mit der Motorsteuerung.

Du kennst die drei Bereiche eines
Logikblocks bereits aus Mission 05:

- wenn
- sonst wenn
- ansonsten

Füge innerhalb des vorhandenen
Wenn-Dann-Blocks einen weiteren
Logikblock hinzu.

Setze ihn unter die Entfernungsmessung.

Erweitere ihn über das Pluszeichen (+),
bis er drei Bereiche besitzt.

**Fall 1 - Kein gültiger Messwert**

Setze die erste Bedingung auf:

Abstand = 0

Wenn kein gültiger Messwert vorliegt,
soll dein Roboter stehen bleiben.

- Beide Motoren auf 0.
- Scheinwerfer ausschalten.
- Strichmännchen anzeigen.

**Fall 2 - Hindernis erkannt**

Setze die zweite Bedingung auf:

Abstand < 30

Wenn ein Hindernis zu nah ist,
soll dein Roboter anhalten
und sich nach links drehen.

- Beide Motoren auf 0.
- Scheinwerfer auf Rot.
- Pfeil nach Westen anzeigen.

Westen ist links.

Füge danach einen weiteren
Wenn-Dann-Block hinzu.

Setze dort die Variable Fahren
in das Bedingungsfeld ein.

Dadurch kontrolliert dein Roboter
vor der Bewegung erneut,
ob er fahren darf.

Füge in diesen Block folgende
Befehle ein:

- Linker Motor auf -30.
- Rechter Motor auf 30.
- Pause von 300 Millisekunden.
- Beide Motoren auf 0.

**Fall 3 - Genügend Abstand**

Der dritte Bereich heißt ansonsten.

Hier soll dein Roboter
vorwärtsfahren.

- Scheinwerfer auf Grün.
- Pfeil nach Norden anzeigen.

Norden ist nach oben, vorwärts.

Füge erneut einen Wenn-Dann-Block
mit der Variable Fahren als
Bedingung hinzu.

Füge dort folgende Befehle ein:

- Beide Motoren auf 25.
- Pause von 200 Millisekunden.
- Beide Motoren auf 0.

Anschließend wird die Entfernung
in der Dauerschleife erneut gemessen.

💡 Überprüfe dein Programm!

Klicke auf die Glühbirne, um dir
die Musterlösung anzusehen.

Vergleiche deine Programmierblöcke
mit der angezeigten Vorlage.

```blocks
basic.forever(function () {
    if (Fahren) {
        Abstand = TPBot.sonarReturn(TPBot.SonarUnit.Centimeters)

        if (Abstand == 0) {
            TPBot.setWheels(0, 0)
            TPBot.headlightColor(0x000000)
            basic.showIcon(IconNames.StickFigure)
        } else if (Abstand < 30) {
            TPBot.setWheels(0, 0)
            TPBot.headlightColor(0xff0000)
            basic.showArrow(ArrowNames.West)

            if (Fahren) {
                TPBot.setWheels(-30, 30)
                basic.pause(300)
                TPBot.setWheels(0, 0)
            }
        } else {
            TPBot.headlightColor(0x00ff00)
            basic.showArrow(ArrowNames.North)

            if (Fahren) {
                TPBot.setWheels(25, 25)
                basic.pause(200)
                TPBot.setWheels(0, 0)
            }
        }
    }

    basic.pause(100)
})
```

### Teste dein autonomes Fahrprogramm

Im normalen micro:bit-Simulator
kannst du die echte Entfernung
zu einem Hindernis nicht messen.

Deshalb erstellen wir wieder
einen eigenen Testmodus.

Öffne die Kategorie **Eingabe**.

Erstelle einen Block für die Taste B.

Dieser Testmodus darf nur funktionieren,
wenn dein Roboter nicht fährt.

Öffne die Kategorie **Logik**.

Füge einen Wenn-Dann-Block hinzu.

Suche den Block **nicht**.

Ziehe ihn in das Bedingungsfeld.

Ziehe anschließend die Variable
Fahren in den Nicht-Block.

Damit überprüfst du das Gegenteil
des Wahrheitswertes Fahren.

Wenn Fahren falsch ist,
dann ist nicht Fahren wahr.

Füge innerhalb dieses Bereichs
einen weiteren Wenn-Dann-Ansonsten-Block
hinzu.

Wenn Abstand gleich 10 ist,
setze Abstand auf 40.

Ansonsten setze Abstand auf 10.

Bei jedem Tastendruck wechselt
der Testwert zwischen 10 und 40.

Zeige anschließend den Abstand
mit dem Block **zeige Zahl** an.

Füge danach einen weiteren
Wenn-Dann-Ansonsten-Block hinzu.

Wenn Abstand kleiner als 30 ist:

- Zeige einen Pfeil nach Westen.

Ansonsten:

- Zeige einen Pfeil nach Norden.

Die Motoren bleiben dabei ausgeschaltet.

```blocks
input.onButtonPressed(Button.B, function () {
    if (!(Fahren)) {
        if (Abstand == 10) {
            Abstand = 40
        } else {
            Abstand = 10
        }

        basic.showNumber(Abstand)

        if (Abstand < 30) {
            basic.showArrow(ArrowNames.West)
        } else {
            basic.showArrow(ArrowNames.North)
        }
    }
})
```

Jetzt bist du der Roboter-Tester!

Starte den Simulator über die Schaltfläche 🔄
unterhalb des micro:bit neu.

Überprüfe anschließend alle Funktionen:

- Beim Start erscheint das Strichmännchen.
- Taste B erzeugt einen Testwert von 10 cm.
- Danach erscheint ein Pfeil nach Westen.
- Taste B erzeugt beim zweiten Drücken
  einen Testwert von 40 cm.
- Danach erscheint ein Pfeil nach Norden.
- Taste A+B beendet das autonome Fahren.

Warte nach jedem Tastendruck,
bis die Zahlenanzeige beendet ist.

Mit einem echten TPBot kannst du
zusätzlich die Taste A testen.

Achte darauf, dass der Roboter
ausreichend Platz hat.

Behalte den Roboter während der
gesamten Fahrt im Blick.

💡 Klicke auf die Glühbirne, um dir
das vollständige Programm anzusehen.

```blocks
let Abstand = 0
let Fahren = false

TPBot.setWheels(0, 0)
TPBot.headlightColor(0x000000)
Abstand = 0
Fahren = false
basic.showIcon(IconNames.StickFigure)

input.onButtonPressed(Button.A, function () {
    Fahren = true
})

input.onButtonPressed(Button.AB, function () {
    Fahren = false
    TPBot.setWheels(0, 0)
    TPBot.headlightColor(0x000000)
    basic.showIcon(IconNames.StickFigure)
})

input.onButtonPressed(Button.B, function () {
    if (!(Fahren)) {
        if (Abstand == 10) {
            Abstand = 40
        } else {
            Abstand = 10
        }

        basic.showNumber(Abstand)

        if (Abstand < 30) {
            basic.showArrow(ArrowNames.West)
        } else {
            basic.showArrow(ArrowNames.North)
        }
    }
})

basic.forever(function () {
    if (Fahren) {
        Abstand = TPBot.sonarReturn(TPBot.SonarUnit.Centimeters)

        if (Abstand == 0) {
            TPBot.setWheels(0, 0)
            TPBot.headlightColor(0x000000)
            basic.showIcon(IconNames.StickFigure)
        } else if (Abstand < 30) {
            TPBot.setWheels(0, 0)
            TPBot.headlightColor(0xff0000)
            basic.showArrow(ArrowNames.West)

            if (Fahren) {
                TPBot.setWheels(-30, 30)
                basic.pause(300)
                TPBot.setWheels(0, 0)
            }
        } else {
            TPBot.headlightColor(0x00ff00)
            basic.showArrow(ArrowNames.North)

            if (Fahren) {
                TPBot.setWheels(25, 25)
                basic.pause(200)
                TPBot.setWheels(0, 0)
            }
        }
    }

    basic.pause(100)
})
```

### Zusatzaufgabe - Der Roboter dreht nach rechts

⭐ Jetzt bist du der Roboter-Entwickler!

Bisher dreht sich dein Roboter
bei einem Hindernis nach links.

Kannst du ihm beibringen,
sich stattdessen nach rechts zu drehen?

Suche im Block **dauerhaft**
die Motorsteuerung für die Drehung.

Vertausche die beiden Motorwerte.

Stelle den linken Motor auf 30.

Stelle den rechten Motor auf -30.

Ändere auch die Richtung des Pfeils.

Osten ist rechts.

Passe anschließend im Testmodus
der Taste B den Pfeil für ein
nahes Hindernis ebenfalls an.

Verwende die Glühbirne,
wenn du Hilfe benötigst.

Dein Roboter sollte sich jetzt
bei einem Hindernis nach rechts drehen.

### Mission erfüllt! @showdialog

🎉 Herzlichen Glückwunsch!

Dein Roboter kann jetzt
selbstständig Entscheidungen treffen.

Du hast gelernt:

- Was eine Dauerschleife ist.
- Was Wahrheitswerte sind.
- Was der Nicht-Block bedeutet.
- Wie man autonome Programme startet
  und beendet.
- Wie Sensoren die Motorsteuerung
  beeinflussen.
- Wie man Roboterprogramme simuliert.

Du hast deinen ersten autonom
fahrenden Roboter programmiert!

Du bist bereit für deine nächste Mission:

07 - Linienverfolgung

Dort lernt dein Roboter,
einer Linie auf dem Boden zu folgen.

```package
tpbot=github:elecfreaks/pxt-TPBot#v2.0.7
```
