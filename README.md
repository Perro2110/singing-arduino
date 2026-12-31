# Singing Arduino

An Arduino that plays two songs on a buzzer while the LEDs follow the music. Each of the two buttons starts one song: *'O surdato 'nnammurato* and *Tequila*.

A high school project, from the fourth year.

![Circuit with an Arduino, a buzzer, LEDs and two buttons](Arduino%20Canterino%20.png)

## How it works

Every note is a call to `tone(buzzer, frequency, duration)`, followed by a `delay` that covers the note and the pause after it.

| Note | Frequency (Hz) |
|---|---|
| C | 262 |
| D | 294 |
| D# | 311 |
| E | 330 |
| F | 349 |
| G | 392 |
| G# | 415 |
| A | 440 |
| B | 494 |
| C (high) | 524 |
| D (high) | 588 |

Note lengths go from 100 to 1200 ms.

## Wiring

| Pin | Part |
|---|---|
| 10 | piezo buzzer |
| 9 | LED, first voice |
| 11 | LED, second voices |
| A0 | button, *'O surdato 'nnammurato* |
| A1 | button, *Tequila* |

## Run

Open [`Codice Arduino Canterino.ino`](Codice%20Arduino%20Canterino.ino) in the Arduino IDE and upload it to the board.
