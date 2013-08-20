SLiM is a lightweight display manager, which is what you see before you log into a graphical session (typically an X session). It's lightweight and pretty customizable.

### Setup
SLiM is in the official repositories.

    $ sudo pacman -S slim

### Theming
You can either download a theme from somewhere or make your own (which is actually not too hard to do, if you use another theme as a base). I've personally made some SLiM themes of [my own](https://github.com/nejsan/SLiM-themes).

Once you have a theme, move it to `/usr/share/slim/themes/`. Then edit `/etc/slim.conf` and set the theme to the name of the directory that you just moved.