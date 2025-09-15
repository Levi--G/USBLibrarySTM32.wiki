# FAQ

## Why is this not in the core yet?

While the library works well on the tested libraries i want to improve the resource usage and compatibility some more before this could be a valid alternative for the existing functionality, if you want to help me do that, help is very much welcome. This also ensures updates can be done more often if needed.

## Why does my USB_Begin() return false and i have no usb connection

USB_Begin will only return false if an error occured, such as for instance if not enough ram was available to initialize the usb or your device does not have enough endpoints for the used libraries. Due to differences in the stm and arduino usb api we need to use buffers to buffer the data and allocate endpoints at runtime. With default settings and 2 endpoints in use for serial for instance this can be as much as 1536 bytes for the buffers alone. If you need larger/smaller buffers you can easily do that with compiler flags. Check out the USBOptions.h file for more info.

## Can i use x on board y?

STM32 uses 5 different usb types in their products, depending on series and number, you can check those out here: https://www.st.com/resource/en/application_note/dm00296349-usb-hardware-and-pcb-guidelines-using-stm32-mcus-stmicroelectronics.pdf

In theory all stm32 chips using a "USB" or "USB_OTG_FS" type are supported and stable, but only the ones mentioned above are actually tested. Since i don't have chips with USB_OTG_HS type i can not test these. If you encounter problems feel free to create an issue to find out what goes wrong.

## What performance can i expect?

While the builtin libraries are more perfomance optimised due to the api difference, you can easily expect 500kb/s over USBCDC which is 1/3rd of the maximum speed of the usb connection and more than 4x the speed of a traditional arduino uno R3 at 115200 baud. You can use custom hid and endpoint sizes to optimise this further.

## ADVANCED: How do i use less RAM? / Why do you use so much RAM?

We use ram buffers due to the stm implementation doing everything in interrupts which is incompatible with the AVR API and to provide better compatibility with all libraries.

How to reduce ram:
1) Important! Get you sketch working with the default settings (otherwise you can't properly test the different changes)
2) Check what the maximum EP size is your library needs, for instance Mouse needs only 5, Joystick depends on the axis and buttons, if this is lower than 64 you can set `-D USB_EP_SIZE=5` or some other value to reduce size a lot.
3) Try adding `-D PACKETBUFFER_USE_TX_BUFFERS=false` and seeing if you sketch still works, if it doesn't or it seems slower, revert the change
4) If you still need more ram you can set `-D PACKETBUFFER_COUNT=2` this might reduce performance or your controller might skip data. `-D PACKETBUFFER_ALLOW_OVERWRITE=false` might help with skipped data, but might also just cause no data to be transferred.

Compiling does not include the RAM used by USB, this is allocated dynamically upon connecting!