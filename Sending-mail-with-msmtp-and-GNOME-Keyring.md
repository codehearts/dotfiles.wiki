msmtp is a good choice for sending email, especially as mutt lacks in this area last I checked.

### Dependencies
Python and GNOME Keyring are necessary for using GNOME Keyring with msmtp. I believe the `keyring` library for Python may also be a dependency for the `msmtp-gnome-tool.py` utility.

### Setup
msmtp can be installed from the official Arch repositories. Alternatively, you can install the `msmtp-mta` package which creates a sendmail alias to msmtp.

    $ sudo pacman -S msmtp

`arch/msmtprc-sample` should be modified according to the comments at the top of the file and then moved to `~/.msmtprc`. The permissions on `~/.msmtprc` should be set using `$ chmod 600 ~/.msmtprc`; msmtp may refuse to read the file if permissions are not acceptable.

It's not important where `arch/msmtp/msmtp-gnome-tool.py` is located, you should hopefully only need it once. Regardless, I personally keep it in `~/.msmtp/msmtp-gnome-tool.py` for when I change my email credentials.

### Setting msmtp passwords in GNOME Keyring
This is done with `msmtp-gnome-tool.py`. The tool is run from the command line using `$ ./msmtp-gnome-tool.py`, or `$ python2 msmtp-gnome-tool.py` for me because of my Python configuration. Here's a quick example of how to use it:

    $ python2 msmtp-gnome-tool.py -s -u <user> -e <host>

`<user>` is the value of `user` in your `.msmtprc`, and `<host>` is the value of `host` in your `.msmtprc`. `-s` sets the password, `-g` can be used to retrieve the password again, and `-d` can be used to delete the stored password.