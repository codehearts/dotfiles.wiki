### Setup
`arch/offlineimaprc-sample` should be modified and then moved to `~/.offlineimaprc`. The permissions on `~/.offlineimaprc` should be set using `$ chmod 600 ~/.offlineimaprc`; offlineimap may refuse to read the file if permissions are not acceptable.

`arch/offlineimap.py` should be moved to `~/.offlineimap.py` where it will be used by `~/.offlineimaprc` to read passwords from GNOME Keyring.

### Setting offlineimap passwords in GNOME Keyring
This can be done with the `keyring` library for Python.
    $ python2
    >>> import keyring
    >>> keyring.set_password("offlineimap", "username@host.net", "MYPASSWORD")