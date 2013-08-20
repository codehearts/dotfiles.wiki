Conky is an extremely customizable system monitoring tool. I use it to check the date and peek on my CPU and memory usage.

### Setup
Conky is in the official repositories.

    $ sudo pacman -S conky

### Using conky
Conky's appearance is typically controlled through the `.conkyrc` file in your home directory. Conky's documentation on its [configuration settings](http://conky.sourceforge.net/config_settings.html) and [variables](http://conky.sourceforge.net/variables.html) is pretty good and will let you see what kind of things it can do for you.

Just some tips before you start hacking away at it: you can end lines with a `\` to prevent the new line from being output in the conky window. That's great for putting lots of stuff on a single line and still having a readable conkyrc. Conky also doesn't support grids very well, so the best you can do is plan to have columns wider than its contents will ever be, and then push contents around with `${goto}` and `${voffset}` variables.