Find USB port

    $ dmesg | grep usb | grep ttyUSB

Install minicom

    $ sudo apt-get install minicom

Set up minicom port

    $ sudo minicom -s
    A – Serial Device : /dev/ttyUSB0

If you want to quit minicom, press CTRL+”a”, and press “x”, and select “yes” in the dialog.