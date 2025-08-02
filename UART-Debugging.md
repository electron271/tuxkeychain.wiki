So you can debug the boot process, we include a UART header. Unfortunately to keep Tux without a bunch of holes we had to make this a surface mount part, however due to how it is you should be able to solder wires to it.

If you are consistently debugging, you can solder a pin header directly onto it. [This model](https://www.digikey.com/en/products/detail/metz-connect-usa-inc/PM20204VBNN/12342877) should work, however double check before you buy as it is untested.

For UART debugging https://github.com/tio/tio is recommended (minicom has some issues, avoid minicom for this), the baud rate should be `115200`.

<img width="296" height="497" alt="image" src="https://github.com/user-attachments/assets/a43cc5e0-1a71-4c86-9cc8-85b44040f7e4" />