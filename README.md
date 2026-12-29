# Arduino-Sketches
Few general sketches I used for testing, written in 2017 and not maintained.

Names indicate more or less what they do.

## Contents

- `Morse_code_sound/` - DHT11 temperature and humidity readings (the folder name is out of date)
- `Motor_Pot/`, `Motor_Pot_Light/` - motor speed from a potentiometer, plus a light sensor
- `ReadFromPott/` - two analog inputs printed to serial
- `TwoPins/` - potentiometer-controlled buzzer pitch
- `Fan_pot_Phot/`, `Srvo/` - Processing sketches that talk to the board over serial (`Srvo` is Tom Igoe's public-domain mouse-over example)
- `Documentation.docx` - course logbook

Some sketches need the `dht` library, and `TwoPins` needs `pitches.h` (its include is commented out).

## License

GPL-3.0, see [LICENSE](LICENSE).
