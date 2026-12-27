
# TPBot Basics - Erste Fahrt

### @activities true

## 03 - Erste Fahrt

### Willkommen @showdialog

🚗 Willkommen zu deiner dritten Mission!

Dein Roboter kann bereits Symbole anzeigen
und seine Scheinwerfer steuern.

Heute lernt er zu fahren!

Der TPBot besitzt zwei Motoren.

- Einen Motor für das linke Rad.
- Einen Motor für das rechte Rad.

Du kannst beide Motoren unabhängig
voneinander steuern.

Teste dein Programm zunächst im Simulator.

Wenn du den echten TPBot verwendest,
teste ihn mit einem Erwachsenen auf einer
freien und ebenen Bodenfläche.

Los geht's!

### Bereit zur Abfahrt

Öffne die Kategorie **TPBot**.

Suche den Block zur Steuerung der beiden Räder.

Ziehe ihn in den Block **beim Start**.

Stelle beide Motoren auf den Wert 0.

Damit steht dein Roboter beim Einschalten still.

Füge aus der Kategorie **Grundlagen**
das Strichmänchen als Symbol hinzu.

Das bedeutet: Dein Roboter ist bereit.

```blocks
TPBot.setWheels(0, 0)
basic.showIcon(IconNames.Yes)
```

### Taste A - Vorwärtsfahren

Öffne die Kategorie **Eingabe**.

Erstelle einen Block für die Taste A.

Zeige zunächst einen Pfeil nach oben an.
Norden ist nach oben, vorwärts.

Füge anschließend den Block zur
Steuerung der Räder hinzu.

Stelle beide Motoren auf den Wert 30.

Dein Roboter fährt jetzt vorwärts.

Damit er nicht endlos weiterfährt,
benötigst du eine Pause.

Öffne die Kategorie **Grundlagen**
und füge den Block **pausiere (ms)** hinzu.

Stelle die Pause auf 1000 Millisekunden ein.

1000 Millisekunden entsprechen einer Sekunde.

Füge danach einen weiteren Motorblock hinzu.

Stelle beide Motoren auf 0.

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showArrow(ArrowNames.North)
    TPBot.setWheels(30, 30)
    basic.pause(1000)
    TPBot.setWheels(0, 0)
    basic.showIcon(IconNames.Yes)
})
```

### Taste B - Rückwärtsfahren

Erstelle einen weiteren Block für
einen Tastendruck.

Wähle die Taste B.

Jetzt lernst du eine Besonderheit
der Motorsteuerung kennen.

Positive Werte bedeuten Vorwärtsfahren.

Negative Werte bedeuten Rückwärtsfahren.

Stelle beide Motoren auf -30.

Zeige zusätzlich einen Pfeil nach unten an.
Süden ist nach unten, rückwärts.

Nach einer Sekunde soll dein Roboter
wieder automatisch anhalten.

```blocks
input.onButtonPressed(Button.B, function () {
    basic.showArrow(ArrowNames.South)
    TPBot.setWheels(-30, -30)
    basic.pause(1000)
    TPBot.setWheels(0, 0)
    basic.showIcon(IconNames.Yes)
})
```

### Taste A+B - Sofort anhalten

Ein Roboter muss nicht nur fahren,
sondern auch anhalten können.

Erstelle einen weiteren Block
für die Tasten A+B.

Stelle beide Motoren auf den Wert 0.

Zeige anschließend ein Strichmänchen Symbol an.

Damit hast du eine zusätzliche Stopptaste
programmiert.

```blocks
input.onButtonPressed(Button.AB, function () {
    TPBot.setWheels(0, 0)
    basic.showIcon(IconNames.No)
})
```

### Teste deine Motorsteuerung

Jetzt bist du der Roboter-Tester!

Starte den Simulator über die Schaltfläche 🔄
unterhalb des micro:bit neu.

Überprüfe anschließend alle Funktionen:

- Beim Start erscheint ein Häkchen.
- Taste A zeigt einen Pfeil nach oben.
- Taste B zeigt einen Pfeil nach unten.
- Nach einer Sekunde erscheint wieder ein Häkchen.
- Taste A+B zeigt ein X an.

Im Simulator kannst du die Symbole
und die zeitlichen Abläufe überprüfen.

Mit einem echten TPBot kannst du zusätzlich
die Bewegung des Roboters testen.

Drücke die Tasten beim ersten Test
einzeln und warte jeweils, bis der Roboter steht.

```blocks
TPBot.setWheels(0, 0)
basic.showIcon(IconNames.Yes)

input.onButtonPressed(Button.A, function () {
    basic.showArrow(ArrowNames.North)
    TPBot.setWheels(30, 30)
    basic.pause(1000)
    TPBot.setWheels(0, 0)
    basic.showIcon(IconNames.Yes)
})

input.onButtonPressed(Button.B, function () {
    basic.showArrow(ArrowNames.South)
    TPBot.setWheels(-30, -30)
    basic.pause(1000)
    TPBot.setWheels(0, 0)
    basic.showIcon(IconNames.Yes)
})

input.onButtonPressed(Button.AB, function () {
    TPBot.setWheels(0, 0)
    basic.showIcon(IconNames.No)
})
```

### Zusatzaufgabe - Geschwindigkeit erforschen

⭐ Jetzt bist du der Testfahrer!

Verändere testweise das Programm
für die Taste A.

Stelle beide Motoren auf den Wert 40.

Verkürze anschließend die Fahrzeit
auf 500 Millisekunden.

500 Millisekunden entsprechen
einer halben Sekunde.

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showArrow(ArrowNames.North)
    TPBot.setWheels(40, 40)
    basic.pause(500)
    TPBot.setWheels(0, 0)
    basic.showIcon(IconNames.Yes)
})
```

Was hat sich verändert?

Kannst du mit einem echten TPBot
unterschiedliche Fahrstrecken erzeugen?

Verändere immer nur einen Wert
und beobachte das Ergebnis.

### Mission erfüllt! @showdialog

🎉 Herzlichen Glückwunsch!

Dein Roboter kann jetzt fahren!

Du hast gelernt:

- Beide Motoren anzusteuern.
- Vorwärts und rückwärts zu fahren.
- Geschwindigkeiten einzustellen.
- Millisekunden als Zeiteinheit zu verwenden.
- Den Roboter automatisch anzuhalten.

Du bist bereit für deine nächste Mission:

04 - Richtungswechsel

Dort lernst du, deinen Roboter
Kurven fahren und sich drehen zu lassen.

```package
tpbot=github:elecfreaks/pxt-TPBot#v2.0.7
```
