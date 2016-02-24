## DEBUG mode
We use syslog (err, warn) and provide a debug mode (info). To enable the debug
mode, you need to add the `DEBUG` flag at the compilation:

    make CFLAGS=-DDEBUG

Now you can start your sys log daemon and read log into the `/var/log/syslog`
directory.

## Known errors
