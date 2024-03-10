Coming Soon...

## How it Will Work
### On Battery Power:
1. **Press the touch sensor to activate**: The device will generally be in a low power mode with everything deactivated except for the touch sensor. When a touch is sensed, it will wake up the device and activate the voice assistant routine.
2. **Wait for the chirp**: Because the Comms Badge is intended to be worn, it will be most functional to hear a tone to notify the user that it is ready for a command. In keeping with the theme, I intend to use the chirp made by the comms in Farscape as this alert. At least for initial testing purposes, having the status LED lit as a visual indicator as well will be of benefit, though, for regular use, I am inclined to leave it off to conserve battery power. Every little bit counts.
3. **Say your command**
4. **Wait for a response**
5. **After a short delay, go back to sleep**
### On USB Power:
Please note that since there is only one little microphone, it is most likely that any use of the wake-word function will have to be within a few feet. The intention of this mode is not for it to be used as a full-fledged stationary satellite to cover a whole room but rather that it could be charging nearby, say on a side table, and it might as well have some functionality while doing so.
1. **Say the wake word**: Since wearing a device while charging it isn't going to be very feasible, the Comms Badge will automatically sense that it is on USB power and switch to using wake word detection to activate the voice assistant routine. The touch sensor function will be disabled as it is unnecessary. Because the device is built around an ESP32-S3 with extra flash and PSRAM, the Comms Badge should be more than capable of supporting on-device wake word detection using the newly released microWakeWord.
2. **Wait for the chirp**: Just as on battery, having an audible signal is beneficial when you aren't directly next to the charging Comms Badge. The status LED will also turn on as a visual cue which will change color and pattern depending on what step in the process it is currently running.
3. **Say your command**
4. **Wait for a response**
5. **After a delay, go into power-saving mode**