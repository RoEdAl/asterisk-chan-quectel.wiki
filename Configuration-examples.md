# Configuration examples

## Quectel EC25-E

### UAC (sound card) mode

```ini
[quectel0]
data=/dev/ttyUSB2
uac=on
```

### TTY (serial port) mode

```ini
[quectel1]
data=/dev/ttyUSB2
audio=/dev/ttyUSB1
```

## Quectel EP06

```ini
[quectel2]
data=/dev/ttyUSB2
audio=/dev/ttyUSB1
dsci=on
```

## SimCOM SIM7600G-H

This module works on **TTY mode** only

```ini
[simcom0]
data=/dev/ttyUSB2
audio=/dev/ttyUSB4
slin16=on
```

## SimCOM SIM900

```ini
[simcom1]
data=/dev/ttyUSB0
uac=ext
alsadev=hw:0
```

More details [here](Using-SIM900-board-with-analog-input-and-output).
