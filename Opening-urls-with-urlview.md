urlview is a utility for creating a menu from a text file which contains urls. It's useful for things like opening links from emails in mutt.

### Setup
urlview is in the AUR, so you'll have to get it from there.

    $ yaourt -S urlview

You can create a `~/.urlview` file to specify how links should be opened. You can use my own urlview config at `arch/urlview`, which simply specifies xdg-open as the command to run. For me this opens my default browser, although you could specify lynx/firefox/chromium if you wanted.