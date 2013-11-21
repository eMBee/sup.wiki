See an example with msmtp in a complete setup in
[[Complete gmail configuration#Configuring-msmtp]].

Using plain msmtp has one drawback: sup waits for msmtp to complete sending the mail
before returning to work.

msmtpq and msmtpQ are two scripts supplied with the source code of msmtp that solve this problem.
th q/Q stands for queue, they are bash scripts implementing a mail send queue.

After putting them on a directory on your path and making them executable (chmod +x),
change the send line in your config.yaml to
```yaml
  :sendmail: msmtpQ --account=account_name -t
```
and msmtpQ will queue the mail for you.

msmtpq is the send script, invoced as msmtpq -r to flush all mail.
I'm using in in conjunction with [incron](http://incron.sourceforge.net) and a short wrapper script:
incrontab:
```sh
/home/me/.msmtp.queue IN_CLOSE_WRITE /path/to/msmtp_wrapper.sh $@/$#
```
and msmtp_wrapper.sh:
```sh
#!/bin/bash
# wrapper around msmtpq -r for use with incron.
# otherwise first call to msmtpq fails due to missing *.msmtp file,
# second call fails due to still existing lock file of first call

ls ${1%msmtp}mail 2>&1 > /dev/null && /home/ruthard/bin/msmtpq -r
```

## See also

* [[Securely Store Password]] - never store password clear text.
* [Archlinux's wiki page for msmtp](https://wiki.archlinux.org/index.php/Msmtp)
