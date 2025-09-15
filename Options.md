# Configuration Options

All options can be found in the USBOptions.h file. The defaults are as close to the AVR implementation as possible with a few exceptions since the platform is very different. You can find a list of options here as well.

## How to change these options

In PlatformIO these options are changed in the project build flags like this:
```
build_flags =
  (...)
  -D Option=value
```
Where option is the name of the define and value is the new value you want it to be.

## List of options

Options are listed as Name=Default

### USB_EP0_SIZE=MAX_USB_EP_SIZE

This is the endpoint 0 size used for control messages. This should really stay at max size (MAX_USB_EP_SIZE = 64), but in theory can be lowered.

### USB_EP_SIZE=MAX_USB_EP_SIZE

This definition is useful if you want to reduce the EP_SIZE to save ram. Don't forget to also make the epsize smaller in the interface definition of you endpoints. Ram usage is USB_EP_SIZE * PACKETBUFFER_COUNT + PACKETBUFFER_USE_TX_BUFFERS * USB_EP_SIZE * PACKETBUFFER_COUNT.

### EP0_PACKETBUFFER_COUNT=2

This should stay at 2, can be made larger but should not be needed.

### PACKETBUFFER_COUNT=PACKETBUFFER_COUNT_DEFAULT

Packetbuffer count determines the buffer size, this can be lowered to 2 to save ram, but more missed data may occur. 2 should be stable on USB_OTG_FS, 3 on USB. If you have missing packets, increase the size. Do not go under 2.

### PACKETBUFFER_ALLOW_RXOVERWRITE=PACKETBUFFER_ALLOW_RXOVERWRITE_DEFAULT

Allows RX buffers to be overwritten in case of data overload,
this prevents hangs but might cause data loss if polling rate is too low
recommended for stm32 with "classic" USB, not needed for stm32 with USB_OTF_FS

### PACKETBUFFER_ALLOW_TXOVERWRITE=false

Allows TX buffers to be overwritten in case of data overload,
this prevents delays for up to USB_WRITE_TIMEOUT but will cause data loss if too much data is sent

### PACKETBUFFER_USE_FAST_AVAILABLE=true

Allows a faster version of available space calculations,
some libraries might not work and not see incoming data

### PACKETBUFFER_USE_TX_BUFFERS=true

Adds TX buffers that buffer sent data,
this prevents hangs but uses more ram

### USB_WRITE_TIMEOUT=100

Sets a timeout for the USB_Send and USB_Flush function
The total timeout is USB_WRITE_TIMEOUT * (datalength / USB_EP_SIZE)

### USB_SERIAL_USE_ACM_EP=false

Enables the third ACM endpoint of USB serial wich is in this library normally
disabled to use the EP for other libraries but might not be compatible with some OSses
or programs that might need it to be enabled

### CDC_BINTERVAL=0x10U

The interval for the usb endpoints to use

### CDC_ASYNC=PACKETBUFFER_USE_TX_BUFFERS

Enables or disables CDC to use async communications
not waiting until tranfser is finished before continuing

### CDC_APPEND=PACKETBUFFER_USE_TX_BUFFERS

Enables CDC to append new data to buffers that are waiting to be send
More efficient on USB transfer time and memory
allowing buffers to be smaller but uses more CPU

### USB_CFGBUFFER_LEN=128

The size of the buffer that holds the USB descriptors in bytes
Make this larger if your device does not register completely/correctly

### DISABLE_USB_WARNINGS=false

Disables configuration checks
