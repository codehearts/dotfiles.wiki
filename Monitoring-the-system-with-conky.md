Conky is an extremely customizable system monitoring tool. I use it to check the date and peek on my CPU and memory usage.

### Setup
Conky is in the official repositories.

    $ sudo pacman -S conky

### Using conky
Conky's appearance is typically controlled through the `.conkyrc` file in your home directory. Conky's documentation on its [configuration settings](http://conky.sourceforge.net/config_settings.html) and [variables](http://conky.sourceforge.net/variables.html) is pretty good and will let you see what kind of things it can do for you.

Just some tips before you start hacking away at it: you can end lines with a `\` to prevent the new line from being output in the conky window. That's great for putting lots of stuff on a single line and still having a readable conkyrc. Conky also doesn't support grids very well, so the best you can do is plan to have columns wider than its contents will ever be, and then push contents around with `${goto}` and `${voffset}` variables.

### Using my conkyrc
I'm using my own conky theme, which looks like this:

![My conky theme](https://raw.github.com/nejsan/dotfiles/master/arch/screenshots/conky.png)

Really, I'm posting this theme as a reference for anyone else who's making their own. It's a bit of a pain to get it working for yourself. But, if you *really* want it, then why not:

The script and image assets for this theme are in `arch/conky`, which should be moved to `~/.conky/` on your own system. Then of course you should move `arch/conkyrc` to `~/.conkyrc`.

The background color on this theme is changeable, see the note at the top of the file for how to change it. The typeface I'm using is Avenir Next, which isn't exactly free *or* open source. Open Sans (`$ yaourt -S ttf-opensans`) might work as a replacement, although at the time of writing there's no thin weight.

If you're dead set on using this theme and found a suitable replacement for Avenir Next (or own the typeface yourself), you may also want to change `~/.conky/get_unread_mail_count.py` to scan your own maildir. Right now it checks for new mail for all mailboxes in `~/Mail/`.

This setup also assumes you're using ALSA Mixer, but you can swap the calls to my shell script with conky's `${mixer}` variable if you're using something else.

And, of course, you'll probably want to change the weather data source.

### My old conkyrc
My old conkyrc is something I hacked together immediately after installing conky. I used it as a strip across the right side of my desktop, and didn't get around to prettying it up much. It uses Helvetica Neue as the typeface.

It's not worth using as your own, but it might be of interest for anyone writing their own conkyrc. I'm also posting this here because a friend was curious.

![My old conkyrc](https://raw.github.com/nejsan/dotfiles/master/arch/screenshots/conky-old.png)