# Communication methods

SC Controller can use three ways to communicate with controllers.

## Evdev

This mode is exclusive to Linux.

Communicating through evdev is the default mode that you should use when possible.<br>
In this mode, most of the processing is done by the kernel and its drivers, so SC Controller only handles mapping gamepad inputs to profile actions.

The disadvantage of evdev is that while SC Controller can claim exclusive access, it cannot make the original controller device disappear.<br>
That means you will have one additional controller visible and although it provides no inputs, it can confuse some games.

## HID

This mode is exclusive to Linux.

Your device needs to be accessible to SCC, non-portable builds come with [udev rules](https://github.com/C0rn3j/sc-controller/blob/main/packaging/69-sc-controller.rules) for a couple of the most common controllers, if yours isn't in that list and HID is greyed out for you, you may need to add a rule for it and run `sudo udevadm control --reload-rules`.

In HID mode, SC Controller grabs exclusive access of the device and communicates with it directly using the HID protocol.<br>
That means no other application can see it and become confused.

Sadly, many controllers do not adhere to the HID standard and rely on a driver fixing their inputs on the fly.<br>
For most of them, the Linux kernel works around this issue and provides a sane interface with evdev.<br>
That means that such controller will work only if the evdev option is selected.

## HIDAPI

TODO - currently an experimental backend.
