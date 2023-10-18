## Definitionen
- `X_STEP_COUNT`: Anzahl an Schritten, die benötigt werden, um die Breite der Platte abzufahren.
- `Z_STEP_COUNT`: Anzahl an Schritten, die benötigt werden, um die Länge der Platte abzufahren.
- `X_STEP_CHAR_COUNT`: Anzahl an Schritten, die benötigt werden, um die Breite eines Charakterfeldes abzufahren.
- `Y_STEP_CHAR_COUNT`: Anzahl an Schritten, die benötigt werden, um die Länge eines Charakterfeldes abzufahren.  

- `X_STEPPER_MOTOR`, `Y_STEPPER_MOTOR`, `Z_STEPPER_MOTOR`: Repräsentation der Schrittmotoren in der "[AccelStepper](https://github.com/waspinator/AccelStepper)" Library.  

- `CHAR_MAP`: Koordinaten paare aller Buchstaben.
- `CHAR_INDEXES`: Array der Indexe, die angeben, wo ein Buchstabe beginnt in der `CHAR_MAP` Matrix.

- `MOVE_STEP_SPEED`: Die reguläre Geschwindigkeit, mit der sich der Motor bewegt, beim regulären Fahren.
- `DRILL_STEP_SPEED`: Die Geschwindigkeit, mit der sich der Motor bewegt, wenn die Fräse im Material ist.
- `MOTOR_SLOW_STEP_SPEED`: Eine verlangsamte Geschwindigkeit, für die Kalibrierung der `#gotoHome` Funktion.
- `MOTOR_SLOW_STEP_FACTOR`: Ein Faktor, um wie viel der Motor langsamer fahren soll, bei der genaueren Erfassung der `#gotoHome` Funktion. 
  (Siehe `#calibrateXAxis`, `#calibrateYAxis`, `#calibrateZAxis` Funktionen für Nutzung.)  
  
*Alle angaben der Geschwindigkeiten sind in `steps/sec`.*

## Statische Variablen
- `positionX`: Momentane Position des Fräskopfes in x Richtung  (Zwischen 0 und 1)
- `positionY`: Momentane Position des Fräskopfes in y Richtung  (Zwischen 0 und 1)
- `drillLowered`: Boolean Wert, ob die Fräse gerade heruntergefahren und aktiv ist (true für Aktiv)

## Funktionen
### Utils
Funktionen für den allgemeinen gebrauch.

- `charTooCoords`:
  Eine Funktion, die die Koordinaten für einen gewissen Buchstaben zurück geben.
  *@char c*: Ein Buchstabe, "A" bis "Z", für den die Koordinaten zu finden sind

- `getCoordLength`:
  Eine Funktion, welche die Länge der Koordinaten für einen Buchstaben zurück gibt.
  *char c*: Ein Buchstabe, "A" bis "Z", für den die Koordinatenlänge zu finden sind

- `clamp`: 
  Eine Funktion, die einen Wert, *val*, zwischen zwei Werten bedingt.
  *@float val*: Zahl zu klampen
  *@float lowerBounds*: Minimum Wert, der *val* sein kann
  *@float topBounds*: Höchster Wert, der *val* sein kann

- `isLettersOnly`:
  Eine Funktion, die überprüft, ob ein Text nur aus Buchstaben besteht.
  *@String txt*: Text zu überprüfen

### Drill Charakter
- `drillChar`:
  Eine Funktion, die einen Buchstaben an einer bestimmten Position fräst.
  *@char c*: Der Buchstabe zu fräsen
  *@uint charIndex*: Position des Buchstaben im Namen.  
  Z.B.: `drillChar('C', 0)`, um das "C" von "Conor" zu fräsen.

### Movement
- `moveToOnBoard`:
  Eine Funktion, mit der sich der Fräskopf zu einer gewissen Position auf dem Brett bewegt.
  *float x*: X Position des Fräskopfes, zwischen 0 und 1
  *float y*: Y Position des Fräskopfes, zwischen 0 und 1

- `moveRelativeOnBoard`:
  Eine Funktion, mit der sich der Fräskopf, relativ zu seiner aktuellen Position, auf dem Brett bewegt.
  *float x*: Relative x Position des Fräskopfes
  *float y*: Relative y Position des Fräskopfes

- `moveRelativeInCharField`:
  Eine Funktion, die den Fräskopf in einem Charakterfeld, relativ zu seiner aktuellen Position, bewegt.
  *float x*: Relative x Position des Fräskopfes
  *float y*: Relative y Position des Fräskopfes

- `gotoHome`:
  Bewegt die Plattform zur "Home" Position.

