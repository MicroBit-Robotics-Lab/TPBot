
# TPBot Basics - Lichtsteuerung

### @activities true

## 02 - Lichtsteuerung

### Willkommen @showdialog

💡 Willkommen zu deiner zweiten Mission!

Heute bringst du deinen Roboter zum Leuchten.

Der TPBot besitzt zwei RGB-Scheinwerfer.

RGB steht für:

- Rot
- Grün
- Blau

Durch das Mischen dieser Farben können viele
verschiedene Farben erzeugt werden.

Du lernst heute, die Scheinwerfer mit den
Tasten A und B zu steuern.

Los geht's!

### Schalte die Scheinwerfer ein

In deinen Werkzeugen findest du jetzt
die neue Kategorie **TPBot**.

Suche dort den Block für die Farbe
der Scheinwerfer.

Ziehe ihn in den Block **beim Start**.

Wähle die Farbe Weiß.

Füge anschließend aus der Kategorie
**Grundlagen** den Block **zeige Text** hinzu.

Schreibe den Buchstaben W hinein.

W steht für Weiß.

```blocks
TPBot.headlightColor(0xffffff)
basic.showString("W")
```

### Taste A - Rotes Licht

Öffne die Kategorie **Eingabe**.

Erstelle einen Block **wenn Knopf A gedrückt**.

Füge den Block für die Scheinwerferfarbe hinzu.

Wähle die Farbe Rot.

Zeige zusätzlich den Buchstaben R
auf der LED-Matrix an.

Teste die Taste A im Simulator.

```blocks
input.onButtonPressed(Button.A, function () {
    TPBot.headlightColor(0xff0000)
    basic.showString("R")
})
```

### Taste B - Blaues Licht

Erstelle einen weiteren Block für
einen Tastendruck.

Wähle diesmal die Taste B.

Stelle die Scheinwerfer auf Blau.

Zeige den Buchstaben B an.

Teste dein Programm.

```blocks
input.onButtonPressed(Button.B, function () {
    TPBot.headlightColor(0x0000ff)
    basic.showString("B")
})
```

### Taste A+B - Licht ausschalten

Erstelle einen weiteren Block für
einen Tastendruck.

Wähle A+B aus.

Stelle die Scheinwerferfarbe auf Schwarz.

Schwarz bedeutet bei einer LED,
dass kein Licht erzeugt wird.

Zeige den Buchstaben X an.

```blocks
input.onButtonPressed(Button.AB, function () {
    TPBot.headlightColor(0x000000)
    basic.showString("X")
})
```

### Teste deine Lichtsteuerung

Jetzt bist du wieder der Roboter-Tester!

Überprüfe alle Funktionen:
Starte dazu den Simulator neu (🔄)

- Beim Start leuchtet das Licht weiß.
- Taste A schaltet auf Rot.
- Taste B schaltet auf Blau.
- Taste A+B schaltet das Licht aus.

Im Simulator kannst du die Buchstaben
W, R, B und X überprüfen.

Mit einem echten TPBot kannst du zusätzlich
die Farben der Scheinwerfer kontrollieren.

```blocks
TPBot.headlightColor(0xffffff)
basic.showString("W")

input.onButtonPressed(Button.A, function () {
    TPBot.headlightColor(0xff0000)
    basic.showString("R")
})

input.onButtonPressed(Button.B, function () {
    TPBot.headlightColor(0x0000ff)
    basic.showString("B")
})

input.onButtonPressed(Button.AB, function () {
    TPBot.headlightColor(0x000000)
    basic.showString("X")
})
```

### Zusatzaufgabe - Dein eigenes Lichtdesign

⭐ Jetzt bist du der Lichtdesigner!

Was passiert, wenn du rotes und grünes
Licht miteinander mischst?

Es entsteht gelbes Licht!

Verändere testweise das Programm
für die Taste A.

Wähle Gelb als Scheinwerferfarbe
und zeige den Buchstaben G an.

```blocks
input.onButtonPressed(Button.A, function () {
    TPBot.headlightColor(0xffff00)
    basic.showString("G")
})
```

Probiere anschließend weitere Farben aus.

Welche Farbe gefällt dir am besten?

### Mission erfüllt! @showdialog

🎉 Herzlichen Glückwunsch!

Dein Roboter besitzt jetzt eine Lichtsteuerung.

Du kannst jetzt:

- Die RGB-Scheinwerfer einschalten.
- Verschiedene Farben einstellen.
- Die Beleuchtung ausschalten.
- Eine eigene Lichtsteuerung entwickeln.

Du bist bereit für deine nächste Mission:

03 - Erste Fahrt

Dort lernst du, die Motoren deines
Roboters zu steuern.

```package
tpbot=github:elecfreaks/pxt-TPBot#v2.0.7
```
