# TPBot Basics 

### @activities true

## 01 - Hallo TPBot

### Willkommen @showdialog

🤖 Willkommen im TPBot Robotics Lab!

Heute erweckst du deinen Roboter zum Leben.

Du lernst, wie du Symbole und Texte anzeigen
und deinen Roboter mit den Tasten steuern kannst.

Du benötigst dafür noch keinen echten Roboter.
Du kannst alles im Simulator ausprobieren.

Los geht's!

### Dein erstes Programm

Öffne die Kategorie **Grundlagen**.

Ziehe den Block **zeige Symbol** in den
Block **beim Start**.

Wähle das Herz aus.

Schau dir den Simulator an.
Leuchtet das Herz auf?

```blocks
basic.showIcon(IconNames.Heart)
```

### Taste A - Dein Roboter freut sich

Öffne die Kategorie **Eingabe**.

Ziehe den Block **wenn Knopf A gedrückt**
in deine Programmierfläche.

Füge einen Block **zeige Symbol** hinzu.

Wähle ein fröhliches Gesicht aus.

Drücke im Simulator die Taste A.

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showIcon(IconNames.Happy)
})
```

### Taste B - Dein Roboter ist traurig

Erstelle einen weiteren Block für einen Tastendruck.

Ändere die Taste von A auf B.

Füge einen Block **zeige Symbol** hinzu
und wähle ein trauriges Gesicht.

Teste die Taste B im Simulator.

```blocks
input.onButtonPressed(Button.B, function () {
    basic.showIcon(IconNames.Sad)
})
```

### Taste A+B - Dein Roboter begrüßt dich

Erstelle einen weiteren Block für einen Tastendruck.

Wähle diesmal A+B aus.

Öffne die Kategorie **Grundlagen** und füge
den Block **zeige Text** hinzu.

Schreibe den Text Hallo! hinein.

Teste A+B im Simulator.

```blocks
input.onButtonPressed(Button.AB, function () {
    basic.showString("Hallo!")
})
```

### Teste dein vollständiges Programm

Jetzt bist du der Roboter-Tester!

Überprüfe alle Funktionen:

- Beim Neustart erscheint ein Herz.
- Taste A zeigt ein fröhliches Gesicht.
- Taste B zeigt ein trauriges Gesicht.
- Taste A+B zeigt den Text Hallo!

Funktioniert alles?

```blocks
basic.showIcon(IconNames.Heart)

input.onButtonPressed(Button.A, function () {
    basic.showIcon(IconNames.Happy)
})

input.onButtonPressed(Button.B, function () {
    basic.showIcon(IconNames.Sad)
})

input.onButtonPressed(Button.AB, function () {
    basic.showString("Hallo!")
})
```

### Zusatzaufgabe - Dein eigenes Symbol

⭐ Jetzt bist du selbst der Entwickler!

Die LED-Matrix besteht aus 5 mal 5 LEDs.

Das sind insgesamt 25 LEDs, die du
einzeln ein- und ausschalten kannst.

Öffne die Kategorie **Grundlagen**.

Suche den Block **zeige LEDs**.

Ersetze testweise das traurige Gesicht
bei Taste B durch dein eigenes Symbol.

Entwirf zum Beispiel einen Buchstaben,
einen Pfeil oder einen kleinen Roboter.

```blocks
input.onButtonPressed(Button.B, function () {
    basic.showLeds(`
        . # # # .
        # . # . #
        # # # # #
        . # . # .
        . # . # .
        `)
})
```

### Mission erfüllt! @showdialog

🎉 Herzlichen Glückwunsch!

Du hast dein erstes Roboterprogramm erstellt.

Du kannst jetzt:

- Symbole anzeigen.
- Texte anzeigen.
- Auf Tastendrücke reagieren.
- Eigene LED-Symbole gestalten.

Du bist bereit für deine nächste Mission:

02 - Lichtsteuerung

Dort lernst du, die Scheinwerfer
deines TPBot zu programmieren.
