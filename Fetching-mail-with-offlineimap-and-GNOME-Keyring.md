### Setup
`arch/offlineimaprc-sample` should be modified according to the comments at the top of the file and then moved to `~/.offlineimaprc`. The permissions on `~/.offlineimaprc` should be set using `$ chmod 600 ~/.offlineimaprc`; offlineimap may refuse to read the file if permissions are not acceptable.

`arch/offlineimap.py` should be moved to `~/.offlineimap.py` where it will be used by `~/.offlineimaprc` to read passwords from GNOME Keyring.

### Setting offlineimap passwords in GNOME Keyring
This can be done with the `keyring` library for Python. Simply pop open a console and try the following:

    $ python2
    >>> import keyring
    >>> keyring.set_password("offlineimap", "username@host.net", "MYPASSWORD")