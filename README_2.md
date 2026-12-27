# Timers and Non-Blocking Code

Two LEDs blink independently on an Arduino Uno using `millis()`, without `delay()`.

| Part  | Arduino pin | Changes state every |
|-------|-------------|---------------------|
| LED 1 | 13          | 1 second            |
| LED 2 | 12          | 2 seconds           |

Each LED has a 220 ohm resistor in series and returns to GND.

## How to run in Wokwi
1. Open https://wokwi.com and create a new Arduino Uno project.
2. Replace `sketch.ino` with the file from this repo.
3. Replace `diagram.json` with the file from this repo.
4. Press the green Start button.

## How it works
`millis()` returns the time in milliseconds since the board started. It is driven by a hardware timer (Timer0) and its interrupt. Each LED stores the time it was last due to change. When its interval has passed, the LED is toggled. `loop()` never waits.

## Why not delay()?
`delay()` stops the program until the time is over, so the board cannot do other work such as reading a sensor or a button. With `millis()`, each task only checks whether it is due, so both LEDs keep their own timing and more tasks can be added easily.
