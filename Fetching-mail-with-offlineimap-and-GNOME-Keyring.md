offlineimap is a good choice for syncing email between the server and your own machine, especially if you expect to be offline often or in an area with poor connectivity (like a university campus, *cough*). It plays fetch pretty well with mutt.

### Dependencies
I rely on the `keyring` library for Python to use GNOME Keyring with offlineimap. Of course, this means you'll also need Python and GNOME Keyring. I'm more comfortable doing it this way than storing my passwords in plaintext within the config file.

### Setup
offlineimap can be installed from the official Arch repositories.

    $ sudo pacman -S offlineimap

`arch/offlineimaprc-sample` should be modified according to the comments at the top of the file and then moved to `~/.offlineimaprc`. The permissions on `~/.offlineimaprc` should be set using `$ chmod 600 ~/.offlineimaprc`; offlineimap may refuse to read the file if permissions are not acceptable.

`arch/offlineimap.py` should be moved to `~/.offlineimap.py` where it will be used by `~/.offlineimaprc` to read passwords from GNOME Keyring.

### Setting offlineimap passwords in GNOME Keyring
This can be done with the `keyring` library for Python. Simply pop open a console and try the following:

    $ python2
    >>> import keyring
    >>> keyring.set_password("offlineimap", "username@host.net", "MYPASSWORD")

### Fetching mail periodically
offlineimap's periodic mail retrieval seems to be unreliable and has been described as "flakey" by others who have experienced problems with it. I personally use a [shell script that I wrote](https://github.com/nejsan/arch-shell-scripts/blob/master/getmail) to invoke offlineimap if it is not already running, and run that from cron periodically.

If you want to try that, you can download my script, mark it as executable with `$ chmod +x path/to/script`, and add the crontab entry with `crontab -e`. My crontab entry looks like `*/5 * * * * /path/to/script` to run it every 5 minutes.