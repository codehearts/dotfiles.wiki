msmtp is a tool for sending email that I use in conjunction with mutt.

#### Storing credentials
I store credentials in GNOME keyring by running the `msmtp-gnome-tool.py` script in `dotfiles/general/mstmp/`. This requires the `gnomekeyring` Python library (`python2-gnomekeyring` on Arch) and is run from the command line using `$ ./msmtp-gnome-tool.py`, or `$ python2 msmtp-gnome-tool.py` on Arch. Here's a quick example of how to use it:

    $ ./msmtp-gnome-tool.py -s -u <user> -e <host>

`<user>` is the value of `user` in your `.msmtprc`, and `<host>` is the value of `host` in your `.msmtprc`. `-s` sets the password, `-g` can be used to retrieve the password again, and `-d` can be used to delete the stored password.

For gmail, I had to create an app password to use with msmtp. No idea if OAUTH is possible without too much hassle.