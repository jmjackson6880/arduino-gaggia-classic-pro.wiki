## Device Status

Device status is managed within in the Arduino codebase.

| Status           	|
| --------------------- |
| STARTING_UP         	|
| READY         	|
| IN_USE                |
| WAIT         		|

## Modes

To toggle the mode, press the rotary encoder button. 

| Modes          	|
| --------------------- |
| MANUAL        	|
| AUTOMATIC         	|

## Brewing: Manual mode

To change the mode, press the rotary encoder button. Observe that the mode will change on the LCD screen.

### Flow control

The mode must be "Manual". To start a manually flow-controlled shot, turn the potentiometer to the left limit, then begin dialing to the right. The pump will not start unless the potentiometer is returned to the left limit. Observe that the shot time will begin counting on the LCD screen and that voltage is being increasingly applied to the pump. To stop the shot, return the potentiometer to the left limit.

## Brewing: Automatic mode

To change the mode, press the rotary encoder. Observe that the mode will change on the LCD screen.

### Profiles

The mode must be "Automatic". To set the profile, turn the rotary encoder. Observe that the profile will change on the LCD screen.

### Setting a shot time

The mode must be "Automatic". To set the shot time, turn the potentiometer. Observe that the shot time will change on the LCD screen. Shot times can be selected between the device minimum (7 secs) and maximum (91 secs).

### Brewing

The device status must be "Ready". To start a brew, press the Primary button.  Observe that the shot timer will begin counting on the LCD screen and that pump voltage will be applied relative to the current Profile selected for the duration of the selected shot time. When the brew time has expired, the timer and pump voltage will stop, then the device will enter "Wait" status for a few seconds, returning to "Ready".

### Stop

The device status must be "In Use". To stop an in-progress brew, press the secondary button. Observe that the pump voltage and shot time counter on the LCD screen will stop. The device will then enter "Wait" status for a few seconds, returning to "Ready".


## Clear last shot time

The device status must be "Ready". To clear the last shot time on the screen (optional), press the secondary button. Observe that the shot time displayed on the LCD screen has reset to zero. This value will also clear on its own when the next brew starts, or when the machine is powered down. 