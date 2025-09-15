## Getting started on PlatformIO (recommended)

- Include the library via [platformio](https://registry.platformio.org/libraries/levi--g/USBLibrarySTM32)
- Add `-D USBCON` and `-D HAL_PCD_MODULE_ENABLED` to your build flags in platformio.ini (check the samples)
- Add Keyboard/Mouse/Serial/joystick... instances
- Call `USB_Begin();` in your Setup
- Optionally also call `while (!USB_Running()){ delay(5); }` in your setup if you want to wait until the device actually has an usb connection, caution: if you don't connect usb, this will never exit the loop.
- Call begin() on your library instances (mouse, joystick) after being connected
- Do **NOT** include the builtin stm32 usb-composite Keyboard or mouse libraries, if you want to use mouse or keyboard include the [Arduino libraries](https://registry.platformio.org/libraries/arduino-libraries/Mouse) instead

## Getting Started on ArduinoIDE

This is currently not officially supported due to the many issues associated with the IDE just not having the required options for library developement/usage.
You can attempt to get it working like this:

- Don't select usb support in tools
- Clone the https://github.com/Levi--G/USBLibrarySTM32/tree/develop repository to the Arduino library folder.
- Add #include "USBLibrarySTM32.h" to the .ino then the library is properly recognize by the IDE
- Add a build_opt.h file with: `-DUSBCON -DHAL_PCD_MODULE_ENABLED` and any other settings you need to change

If this doesn't work, try in platformio instead first before making an issue!