## Definitionen
- `X_STEP_COUNT`: Anzahl an Schritten, die benötigt werden, um die Breite der Platte abzufahren.
- `Z_STEP_COUNT`: Anzahl an Schritten, die benötigt werden, um die Länge der Platte abzufahren.
- `MOTOR_STEP_TIME`: Zeit in Millisekunden, für das erzeugen der Pulse für die schritt Motoren.
- `MOTOR_SLOW_STEP_TIME`: Eine Verlangsamte Zeit in Millisekunden, für die Kalibrierung der `#gotoHome` Funktion.
- `MOTOR_SLOW_STEP_FACTOR`: Ein Faktor, um wie viel der Motor langsamer fahren soll, bei der genaueren Erfassung der `#gotoHome` Funktion. 
  (Siehe `#calibrateXAxis`, `#calibrateYAxis`, `#calibrateZAxis` Funktionen für Nutzung.)

## Statische Variablen
- `positionX`: Momentane Position des Fräskopfes in x Richtung  (Zwischen 0 und 1)
- `positionY`: Momentane Position des Fräskopfes in y Richtung  (Zwischen 0 und 1)
- `drillLowered`: Boolean Wert, ob die Fräse gerade heruntergefahren und aktiv ist (true für Aktiv)

## Funktionen
### Utils
Funktionen für den allgemeinen gebrauch.

- `clamp`: 
  Eine Funktion, die einen Wert, *val*, zwischen zwei Werten bedingt.
  *@float val*: Zahl zu klampen
  *@float lowerBounds*: Minimum Wert, der *val* sein kann
  *@float topBounds*: Höchster Wert, der *val* sein kann

- `isLettersOnly`:
  Eine Funktion, die überprüft, ob ein Text nur aus Buchstaben besteht.
  *@String txt*: Text zu überprüfen

### Movement
- `moveX` / `moveY`:
  Bewegt den Fräskopf zu der angegebenen Position auf der X/Y-Achse.
  *@float coord*: Position auf der X/Y-Achse, zwischen 0 und 1

- `moveXRelative` / `moveYRelative`:
  Bewegt den Fräskopf relativ zu seiner momentanen Position.
  *@float offset*: Relative Position zum Fräskopf; Negative Zahlen können verwendet werden.

- `gotoHome`:
  Bewegt die Plattform zur "Home" Position.

