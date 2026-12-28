
# TPBot Basics - Linienverfolgung

### @activities true

## 07 - Linienverfolgung

### Willkommen @showdialog

🚗 Willkommen zu deiner siebten Mission!

Dein Roboter kann bereits selbstständig
fahren und Hindernisse erkennen.

Heute lernt er, einer vorgegebenen
Fahrstrecke zu folgen.

An der Unterseite deines TPBot befinden
sich zwei optische Liniensensoren.

Diese können helle und dunkle
Oberflächen unterscheiden.

Damit kann dein Roboter erkennen,
ob er sich auf einer schwarzen
Linie befindet.

💡 Tipp:

Wenn du einmal nicht weiterkommst,
klicke auf die Glühbirne.

Dort findest du eine passende Vorlage
für deine Programmierblöcke.

Versuche aber immer zuerst,
die Aufgabe selbstständig zu lösen.

Teste zunächst alles im Simulator.

Teste den echten Roboter gemeinsam
mit einem Erwachsenen auf einer
freien und ebenen Bodenfläche.

Los geht's!

### Bereite deinen Roboter vor

Öffne die Kategorie **TPBot**.

Stelle im Block **beim Start**
beide Motoren auf 0.

Schalte die Scheinwerfer aus.

Öffne die Kategorie **Variablen**.

Erstelle eine Variable mit dem
Namen Fahren.

Setze sie mit dem Block aus der
Kategorie **Logik** auf falsch.

Du kennst diesen Wahrheitswert
bereits aus Mission 06.

Erstelle eine weitere Variable
mit dem Namen Testzustand.

Setze diese Variable auf 3.

Wir verwenden diese Variable später,
um die verschiedenen Sensorzustände
im Simulator nachzubilden.

Zeige anschließend das
Strichmännchen an.

```blocks
let Fahren = false
let Testzustand = 0

TPBot.setWheels(0, 0)
TPBot.headlightColor(0x000000)
Fahren = false
Testzustand = 3
basic.showIcon(IconNames.StickFigure)
```

### Linienverfolgung starten und beenden

Wir verwenden wieder die bekannte
Start- und Stoppsteuerung.

Öffne die Kategorie **Eingabe**.

Erstelle einen Block für die Taste A.

Setze die Variable Fahren auf wahr.

Schalte die Scheinwerfer auf Weiß.

Dein Roboter darf jetzt fahren.

Erstelle einen weiteren Block
für die Tasten A+B.

Setze die Variable Fahren auf falsch.

Stelle beide Motoren auf 0.

Schalte die Scheinwerfer aus.

Zeige anschließend das
Strichmännchen an.

```blocks
input.onButtonPressed(Button.A, function () {
    Fahren = true
    TPBot.headlightColor(0xffffff)
})

input.onButtonPressed(Button.AB, function () {
    Fahren = false
    TPBot.setWheels(0, 0)
    TPBot.headlightColor(0x000000)
    basic.showIcon(IconNames.StickFigure)
})
```

### Die Liniensensoren auswerten

Jetzt soll dein Roboter die schwarze
Linie selbstständig verfolgen.

Öffne die Kategorie **Grundlagen**.

Verwende den Block **dauerhaft**.

Öffne die Kategorie **Logik**.

Füge einen Wenn-Dann-Block hinzu.

Ziehe die Variable Fahren in das
Bedingungsfeld hinter wenn.

Damit wird die Linienverfolgung
nur ausgeführt, wenn dein Roboter
fahren darf.

Füge innerhalb dieses Bereichs
einen weiteren Wenn-Dann-Block hinzu.

Öffne die Kategorie **TPBot**.

Suche den sechseckigen Block,
der den Zustand beider
Liniensensoren überprüft.

In diesem Block gibt es vier
Auswahlmöglichkeiten.

Ein ausgefüllter Kreis bedeutet,
dass der Sensor Schwarz erkennt.

Ein leerer Kreis bedeutet,
dass der Sensor Weiß erkennt.

**Fall 1 - Beide Sensoren erkennen Schwarz**

Wähle die beiden ausgefüllten Kreise.

Stecke den Sensorblock direkt
in das Bedingungsfeld.

Stelle beide Motoren auf 30.

Dein Roboter fährt geradeaus.

**Fall 2 - Nur der linke Sensor erkennt Schwarz**

Erweitere den Logikblock über
das Pluszeichen (+).

Füge einen Bereich **sonst wenn** hinzu.

Setze dort einen weiteren
Liniensensorblock ein.

Wähle links einen ausgefüllten
und rechts einen leeren Kreis.

Stelle den linken Motor auf 0.

Stelle den rechten Motor auf 40.

Dein Roboter korrigiert seine
Fahrtrichtung nach links.

**Fall 3 - Nur der rechte Sensor erkennt Schwarz**

Erweitere den Logikblock erneut
um einen Bereich **sonst wenn**.

Wähle diesmal links einen leeren
und rechts einen ausgefüllten Kreis.

Stelle den linken Motor auf 40.

Stelle den rechten Motor auf 0.

Dein Roboter korrigiert seine
Fahrtrichtung nach rechts.

**Fall 4 - Die Linie wurde verloren**

Ergänze einen Ansonsten-Bereich.

Wenn keine der vorherigen Bedingungen
erfüllt wurde, soll dein Roboter
anhalten.

- Stelle beide Motoren auf 0.
- Setze Fahren auf falsch.
- Schalte die Scheinwerfer auf Rot.
- Zeige das Strichmännchen an.

Um weiterzufahren, musst du den
Roboter wieder auf die Linie setzen
und Taste A drücken.

Füge am Ende des Dauerhaft-Blocks
eine Pause von 20 Millisekunden hinzu.

💡 Klicke auf die Glühbirne, um dir
die vollständige Musterlösung anzusehen.

```blocks
basic.forever(function () {
    if (Fahren) {
        if (TPBot.trackLine(TPBot.TrackingState.L_R_line)) {
            TPBot.setWheels(30, 30)
        } else if (TPBot.trackLine(TPBot.TrackingState.L_line_R_unline)) {
            TPBot.setWheels(0, 40)
        } else if (TPBot.trackLine(TPBot.TrackingState.L_unline_R_line)) {
            TPBot.setWheels(40, 0)
        } else {
            TPBot.setWheels(0, 0)
            Fahren = false
            TPBot.headlightColor(0xff0000)
            basic.showIcon(IconNames.StickFigure)
        }
    }

    basic.pause(20)
})
```

### Taste B - Die Liniensensoren simulieren

Im normalen micro:bit-Simulator
kannst du die echten Liniensensoren
nicht ausprobieren.

Deshalb erstellen wir wieder
einen eigenen Testmodus.

Wir bilden die vier möglichen
Sensorzustände durch Zahlen nach.

- 0: Beide Sensoren schwarz.
- 1: Nur der rechte Sensor schwarz.
- 2: Nur der linke Sensor schwarz.
- 3: Beide Sensoren weiß.

Öffne die Kategorie **Eingabe**.

Erstelle einen Block für die Taste B.

Füge einen Wenn-Dann-Block hinzu.

Verwende den Block **nicht Fahren**
als Bedingung.

Damit funktioniert unser Testmodus
nur, wenn der Roboter nicht fährt.

Öffne die Kategorie **Variablen**.

Suche den Block **ändere Testzustand um**.

Stelle den Wert auf 1.

Mit jedem Tastendruck wird der
gespeicherte Wert um 1 erhöht.

Jetzt benötigen wir eine Bedingung.

Wenn Testzustand größer als 3 ist,
dann setze Testzustand wieder auf 0.

Dadurch wiederholen sich unsere
vier Sensorzustände immer wieder.

**Zeige die passende Fahrtrichtung an**

Erstelle einen weiteren Logikblock
mit vier Bereichen.

Wenn Testzustand gleich 0 ist:

Zeige einen Pfeil nach Norden.

Norden ist nach oben, vorwärts.

Sonst wenn Testzustand gleich 1 ist:

Zeige einen Pfeil nach Osten.

Osten ist rechts.

Sonst wenn Testzustand gleich 2 ist:

Zeige einen Pfeil nach Westen.

Westen ist links.

Ansonsten:

Zeige das Strichmännchen an.

Unser Testmodus verändert nur
die LED-Matrix.

Die Motoren bleiben ausgeschaltet.

💡 Klicke auf die Glühbirne, um dir
die Musterlösung anzusehen.

```blocks
input.onButtonPressed(Button.B, function () {
    if (!(Fahren)) {
        Testzustand += 1

        if (Testzustand > 3) {
            Testzustand = 0
        }

        if (Testzustand == 0) {
            basic.showArrow(ArrowNames.North)
        } else if (Testzustand == 1) {
            basic.showArrow(ArrowNames.East)
        } else if (Testzustand == 2) {
            basic.showArrow(ArrowNames.West)
        } else {
            basic.showIcon(IconNames.StickFigure)
        }
    }
})
```

### Teste deine Linienverfolgung

Jetzt bist du der Roboter-Tester!

Starte den Simulator über die
Schaltfläche 🔄 unterhalb des
micro:bit neu.

Drücke anschließend mehrmals
die Taste B.

Überprüfe die vier Anzeigen:

- Erster Tastendruck:
  Pfeil nach Norden, geradeaus.

- Zweiter Tastendruck:
  Pfeil nach Osten, rechts.

- Dritter Tastendruck:
  Pfeil nach Westen, links.

- Vierter Tastendruck:
  Strichmännchen, anhalten.

Beim fünften Tastendruck beginnt
die Reihenfolge wieder von vorne.

Warte nach jedem Tastendruck,
bis das Symbol angezeigt wurde.

**Teste den echten TPBot**

Verwende die schwarze Fahrstrecke,
die zu deinem Roboter gehört.

Setze den Roboter so auf die Linie,
dass beide Sensoren Schwarz erkennen.

Drücke Taste A.

Dein Roboter sollte der Linie folgen.

Wenn er die Linie verliert,
soll er automatisch anhalten.

Mit den Tasten A+B kannst du
die Linienverfolgung beenden.

Behalte deinen Roboter während
der gesamten Fahrt im Blick.

Dieses Programm überprüft noch
keine Hindernisse vor dem Roboter.

💡 Klicke auf die Glühbirne, um dir
das vollständige Programm anzusehen.

```blocks
let Fahren = false
let Testzustand = 0

TPBot.setWheels(0, 0)
TPBot.headlightColor(0x000000)
Fahren = false
Testzustand = 3
basic.showIcon(IconNames.StickFigure)

input.onButtonPressed(Button.A, function () {
    Fahren = true
    TPBot.headlightColor(0xffffff)
})

input.onButtonPressed(Button.AB, function () {
    Fahren = false
    TPBot.setWheels(0, 0)
    TPBot.headlightColor(0x000000)
    basic.showIcon(IconNames.StickFigure)
})

input.onButtonPressed(Button.B, function () {
    if (!(Fahren)) {
        Testzustand += 1

        if (Testzustand > 3) {
            Testzustand = 0
        }

        if (Testzustand == 0) {
            basic.showArrow(ArrowNames.North)
        } else if (Testzustand == 1) {
            basic.showArrow(ArrowNames.East)
        } else if (Testzustand == 2) {
            basic.showArrow(ArrowNames.West)
        } else {
            basic.showIcon(IconNames.StickFigure)
        }
    }
})

basic.forever(function () {
    if (Fahren) {
        if (TPBot.trackLine(TPBot.TrackingState.L_R_line)) {
            TPBot.setWheels(30, 30)
        } else if (TPBot.trackLine(TPBot.TrackingState.L_line_R_unline)) {
            TPBot.setWheels(0, 40)
        } else if (TPBot.trackLine(TPBot.TrackingState.L_unline_R_line)) {
            TPBot.setWheels(40, 0)
        } else {
            TPBot.setWheels(0, 0)
            Fahren = false
            TPBot.headlightColor(0xff0000)
            basic.showIcon(IconNames.StickFigure)
        }
    }

    basic.pause(20)
})
```

### Zusatzaufgabe - Die perfekte Kurve

⭐ Jetzt bist du der
Roboter-Fahrwerksentwickler!

Beobachte am echten Roboter,
wie er einer Kurve folgt.

Bisher bleibt bei einer Korrektur
immer eines der Räder stehen.

Versuche nun, beide Räder
unterschiedlich schnell drehen
zu lassen.

Verändere die Motorwerte
für die Linkskorrektur:

- Linker Motor: 20
- Rechter Motor: 40

Verändere anschließend die Werte
für die Rechtskorrektur:

- Linker Motor: 40
- Rechter Motor: 20

Welche Einstellung funktioniert besser?

Fährt dein Roboter gleichmäßiger?

Kann er noch enge Kurven bewältigen?

Verändere immer nur eine Einstellung
und beobachte das Ergebnis.

### Mission erfüllt! @showdialog

🎉 Herzlichen Glückwunsch!

Dein Roboter kann jetzt
einer schwarzen Linie folgen.

Du hast gelernt:

- Wie optische Liniensensoren funktionieren.
- Vier Sensorzustände zu unterscheiden.
- Sensorzustände als Zahlen nachzubilden.
- Variablen schrittweise zu verändern.
- Fahrtrichtungen automatisch zu korrigieren.
- Den Roboter bei Verlust der Linie anzuhalten.

Du bist bereit für deine nächste Mission:

08 - Fernsteuerung

Dort lernst du, deinen Roboter
über eine Funkverbindung zu steuern.

```package
tpbot=github:elecfreaks/pxt-TPBot#v2.0.7
```
