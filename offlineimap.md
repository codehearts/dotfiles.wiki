I use offlineimap to store mail locally in the event that I don't have a network connection. To keep my passwords secure I store them in GNOME keyring, which required me to install `python2-keyring` on Arch to handle the credentials.

#### Storing credentials
I use the `keyring` library for Python to store passwords in GNOME keyring. Simply pop open a terminal and try the following:

    $ python # Try using python2 on Arch
    >>> import keyring
    >>> keyring.set_password("offlineimap", "username@host.net", "MYPASSWORD")

That's it! As long as you have offlineimap import the keyring library, you're set. I reference `dotfiles/general/offlineimap.py` in my `offlineimaprc` to run `import keyring`, then use `remotepasseval = keyring.get_password("offlineimap", "username@host.net")` to pull the password.

To authenticate with gmail I had to enable app passwords (disabled by default) and generate a password for offlineimap. OAUTH support exists, but is a hassle to set up for offlineimap (and imapfw may make this easier in the future).

#### Running periodically
offlineimap's periodic mail retrieval seems unreliable and has been described as "flakey" by others. Most notably, it uses a *lot* of memory to do very little.

For Arch, I have a systemd service and timer that run offlineimap every 5 minutes, see `linux/config/systemd/user/`. On other systems, you may want to look into using a cron job or something similar.