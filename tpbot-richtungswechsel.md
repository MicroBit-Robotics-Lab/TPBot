
# TPBot Basics - Richtungswechsel

### @activities true

## 04 - Richtungswechsel

### Willkommen @showdialog

🚗 Willkommen zu deiner vierten Mission!

Dein Roboter kann bereits vorwärts
und rückwärts fahren.

Aber wie soll er um eine Ecke fahren?

Der TPBot besitzt kein Lenkrad.

Er verändert seine Fahrtrichtung,
indem er seine beiden Räder unterschiedlich
schnell drehen lässt.

Heute lernst du:

- Linkskurven fahren.
- Rechtskurven fahren.
- Auf der Stelle drehen.

Dieses Prinzip nennt man Differentialantrieb.

Teste zunächst dein Programm im Simulator.

Teste den echten Roboter anschließend mit einem
Erwachsenen auf einer freien Bodenfläche.

Los geht's!

### Bereit zur Fahrt

Öffne die Kategorie **TPBot**.

Suche wieder den Block zur Steuerung
des linken und rechten Rades.

Ziehe ihn in den Block **beim Start**.

Stelle beide Motoren auf den Wert 0.

Füge aus der Kategorie **Grundlagen**
den Block **zeige Symbol** hinzu.

Wähle das Strichmännchen aus.

Dein Roboter steht still und wartet
auf einen Fahrbefehl.

```blocks
TPBot.setWheels(0, 0)
basic.showIcon(IconNames.StickFigure)
```

### Taste A - Linkskurve

Öffne die Kategorie **Eingabe**.

Erstelle einen Block für die Taste A.

Öffne die Kategorie **Grundlagen**
und füge den Block **zeige Pfeil** hinzu.

Wähle die Richtung Westen aus.

Westen ist links.

Füge den Motorblock aus der Kategorie
**TPBot** hinzu.

Stelle die Geschwindigkeit des linken Rades
auf 20 und die des rechten Rades auf 40.

Das rechte Rad dreht sich schneller.

Dadurch fährt dein Roboter eine Linkskurve.

Füge eine Pause von 1000 Millisekunden hinzu.

Stelle anschließend beide Motoren auf 0
und zeige wieder das Strichmännchen an.

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showArrow(ArrowNames.West)
    TPBot.setWheels(20, 40)
    basic.pause(1000)
    TPBot.setWheels(0, 0)
    basic.showIcon(IconNames.StickFigure)
})
```

### Taste B - Rechtskurve

Erstelle einen weiteren Block für
einen Tastendruck.

Wähle die Taste B.

Füge den Block **zeige Pfeil** hinzu.

Wähle die Richtung Osten aus.

Osten ist rechts.

Jetzt muss das linke Rad schneller
drehen als das rechte Rad.

Stelle die Geschwindigkeit des linken Rades
auf 40 und die des rechten Rades auf 20.

Füge wieder eine Pause von
1000 Millisekunden hinzu.

Halte danach beide Motoren an
und zeige das Strichmännchen.

```blocks
input.onButtonPressed(Button.B, function () {
    basic.showArrow(ArrowNames.East)
    TPBot.setWheels(40, 20)
    basic.pause(1000)
    TPBot.setWheels(0, 0)
    basic.showIcon(IconNames.StickFigure)
})
```

### Taste A+B - Drehen auf der Stelle

Jetzt kommt ein besonderer Trick!

Was passiert, wenn sich beide Räder
in entgegengesetzte Richtungen drehen?

Dein Roboter dreht sich auf der Stelle.

Erstelle einen weiteren Block
für die Tasten A+B.

Füge aus der Kategorie **Grundlagen**
den Block **zeige Text** hinzu.

Schreibe den Buchstaben D hinein.

D steht für Drehen.

Stelle anschließend den linken Motor
auf -30 und den rechten Motor auf 30.

Das linke Rad dreht rückwärts.
Das rechte Rad dreht vorwärts.

Dadurch dreht sich der Roboter nach links.

Füge eine Pause von 1000 Millisekunden hinzu.

Halte anschließend beide Motoren an
und zeige das Strichmännchen.

```blocks
input.onButtonPressed(Button.AB, function () {
    basic.showString("D")
    TPBot.setWheels(-30, 30)
    basic.pause(1000)
    TPBot.setWheels(0, 0)
    basic.showIcon(IconNames.StickFigure)
})
```

### Teste deine Richtungssteuerung

Jetzt bist du der Roboter-Tester!

Starte den Simulator über die Schaltfläche 🔄
unterhalb des micro:bit neu.

Überprüfe anschließend alle Funktionen:

- Beim Start erscheint ein Strichmännchen.
- Taste A zeigt einen Pfeil nach links.
- Taste B zeigt einen Pfeil nach rechts.
- Taste A+B zeigt den Buchstaben D.
- Nach jeder Fahrt erscheint wieder
  das Strichmännchen.

Im Simulator kannst du die Symbole
und die zeitlichen Abläufe überprüfen.

Mit dem echten TPBot kannst du zusätzlich
die Kurven und Drehungen überprüfen.

Warte nach jedem Tastendruck,
bis dein Roboter wieder stillsteht.

```blocks
TPBot.setWheels(0, 0)
basic.showIcon(IconNames.StickFigure)

input.onButtonPressed(Button.A, function () {
    basic.showArrow(ArrowNames.West)
    TPBot.setWheels(20, 40)
    basic.pause(1000)
    TPBot.setWheels(0, 0)
    basic.showIcon(IconNames.StickFigure)
})

input.onButtonPressed(Button.B, function () {
    basic.showArrow(ArrowNames.East)
    TPBot.setWheels(40, 20)
    basic.pause(1000)
    TPBot.setWheels(0, 0)
    basic.showIcon(IconNames.StickFigure)
})

input.onButtonPressed(Button.AB, function () {
    basic.showString("D")
    TPBot.setWheels(-30, 30)
    basic.pause(1000)
    TPBot.setWheels(0, 0)
    basic.showIcon(IconNames.StickFigure)
})
```

### Zusatzaufgabe - Kleine und große Kurven

⭐ Jetzt bist du der Fahrwerksentwickler!

Verändere testweise das Programm
für die Taste A.

Stelle den linken Motor auf 0.

Lasse den rechten Motor auf 40.

Was passiert jetzt?

Der Roboter dreht sich um sein
stehendes linkes Rad.

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showArrow(ArrowNames.West)
    TPBot.setWheels(0, 40)
    basic.pause(1000)
    TPBot.setWheels(0, 0)
    basic.showIcon(IconNames.StickFigure)
})
```

Vergleiche das Fahrverhalten
mit deiner vorherigen Einstellung.

Kannst du eine besonders enge
oder besonders weite Kurve fahren?

Versuche anschließend herauszufinden,
welche Motorwerte benötigt werden,
um auf der Stelle nach rechts zu drehen.

### Mission erfüllt! @showdialog

🎉 Herzlichen Glückwunsch!

Dein Roboter kann jetzt seine
Fahrtrichtung ändern.

Du hast gelernt:

- Beide Räder unterschiedlich schnell anzutreiben.
- Linkskurven und Rechtskurven zu fahren.
- Auf der Stelle zu drehen.
- Die Größe einer Kurve zu verändern.

Du bist bereit für deine nächste Mission:

05 - Hinderniserkennung

Dort lernt dein Roboter,
Hindernisse vor sich zu erkennen.

Dafür besitzt er einen Ultraschallsensor,
der wie zwei kleine Augen aussieht.

```package
tpbot=github:elecfreaks/pxt-TPBot#v2.0.7
```

