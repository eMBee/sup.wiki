Following `mailto://` links in HTML documents, the browser will call the mail client that it is configured to use with the email address as sole command line argument.

To follow these links with sup, we have to wrap sup in a little script to call it correctly:

```bash
#!/usr/bin/env bash
# sup-wrapper -- shell script to wrap sup for browsers not able to use command
# line options like firefox
# usage:
#      sup-wrapper email.address@isp.tld

xterm -e sup --compose $1
```

Of course everybody's invited to use their favorite terminal emulater instead of xterm.
On the console you would have to use a terminal multiplexer like screen or tmux, or open sup on another virtual terminal using openvt.

Now, the favorite browser can be configured to call sup-wrapper (don't forget making the script executable)

Configuring the browser: 

* [firefox](https://support.mozilla.org/en-US/kb/change-program-used-open-email-links)