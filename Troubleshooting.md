## DEBUG mode
We use syslog (err, warn) and provide a debug mode (info). To enable the debug
mode, you need to add the `DEBUG` flag to the compilation:

    make CFLAGS=-DDEBUG

Now you can start your syslog daemon and read log in the `/var/log/syslog` file.

## Known errors
