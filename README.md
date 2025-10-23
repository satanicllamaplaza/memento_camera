# memento_camera

## Button Lay outs.
- [x] Declare an array of menu options (led brightness, led color, resolution, filters).
- [x] Use the Left and Right buttons to index through that array of options.
- [x] Have the selected array refernece a corresponding array of options.
- [x] Use the Up and down Arrows to cycle through those corresponding arrays values.

### Needs investigation, Bug in higher resolutions! Temp fix is in place only restoring partial functionality?
[Link to Git Hub open Issue](https://github.com/adafruit/Adafruit_PyCamera/issues/1)
[Link to Git Hub open Issue](https://github.com/adafruit/Adafruit_PyCamera/issues/1#issuecomment-3383575816)

### Needs investigation, can the camera support playback functionality on the display?
- [ ] establish a state variable for camera sate (capture, preview).
- [ ] Containerize the loop into if checks for camera state (capture, preview).
- [ ] Make containers restrict photo sensor use to capture state.
- [ ] build containerized (if else checks) for button presses.
- [ ] Build an array of the photos on sd when preview mode is engadged.
- [ ] Use the left diplay button to turn on and off playback.
- [ ] In Display mode use the Left and Right buttons to scroll through the photos.
- [ ] Use the Right displat button to perform a Delete or Select photo function.

## In depth filter building

Adafruit_PyCamera is a wrapper around Espressif’s esp32-camera library, which directly
talks to the OV2640/OV5640 sensor registers.
[Link to detailed options and modifications](https://randomnerdtutorials.com/esp32-cam-ov2640-camera-settings/?utm_source=chatgpt.com)
I want to experiment with options at this level. Maybe set some defaults that are more
unique and stylized but also create some hardware level filters.
#### This will require me to properly manage my filters array in a way that supports both
#### native and custom filters.
Custom filters need to lean heavily on this lower level configuration. and post processing
will result in latancy and unusable diplay functionality.

## ui

### transparent text box

```cpp
uint16_t barcolor = pycamera.color565(15, 10, 10);

for (int y = buffer_hight - text_box_hight; y < buffer_hight; y++) {
  for (int x = 0; x < buffer_width; x++) {
    // checkerboard pattern → skips ~25% of pixels
    if ((x + y) % 6 != 0) {
      pycamera.fb->drawpixel(x, y, barcolor);
    }
  }
}
```



