# TroubleShooting

## I get lots of compilation errors on my first sketch

Either you are trying to use a composite/cdc device from the built-in usb stack or are using arduino IDE without a proper setup. Try to run an example first, only use USBCDC as usb-serial and try platformio instead of arduinoIDE. Also check you are calling `USB_Begin();` in your Setup/once and not your loop.
More info [here](GettingStarted.md)

## My usb device is not recognized

Try increasing the `USB_CFGBUFFER_LEN` to a larger value like 256, 512,...
More info [here](Options.md#USB_CFGBUFFER_LEN=128)

## There is no data output/input or the device is there but not responding

Try enabling these options, if it works, disable one by one until you find the culprit, you can also report which library you were using in an issue so we can note this for other users:

- EP0_PACKETBUFFER_COUNT=3
- PACKETBUFFER_COUNT=5
- PACKETBUFFER_ALLOW_RXOVERWRITE=true
- PACKETBUFFER_ALLOW_TXOVERWRITE=true
- PACKETBUFFER_USE_FAST_AVAILABLE=false
- USB_SERIAL_USE_ACM_EP=true
- USB_CFGBUFFER_LEN=1024

This will use a lot of ram, make sure `USB_Begin();` is returning true and not false. If it returns false:

## My USB_Begin(); is returning false

This means the usb stack failed to set up. Either you have not enough RAM on the device in which case you can try removing other libraries/code or making the RAM footprint of the usb stack smaller (not recommended and very advanced topic). Or you are using too many endpoints for the device you have chosen. Devices with USB_OTG_FS type can only use 3 endpoints, which is just enough for USBCDC. Devices with USB type can use 7 endpoints, 4 with a USBCDC. You can however combine multiple hid devices on one endpoint, so using 5 virtual mice would only use 1 endpoint etc. Other less occuring possibilities are malfunctioning devices like cheap clones and software issues like a wrongly setup IDE config. 