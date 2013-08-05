tmux is a terminal multiplexer which allows you to create split panes and "tabs" for your terminal session. It's also incredibly useful over ssh, although most servers seem to use Screen, which is also fine. Paired with [Powerline](https://github.com/Lokaltog/powerline), tmux is a great way to be productive and still keep up with the weather or email.

### Setup
tmux is available in the official repositories.

    $ sudo pacman -S tmux

My own tmux configuration is at `arch/tmux.conf`. This should be moved to `~/.tmux.conf` and modified to suit your needs.

### My configuration
I've changed the command prefix from `ctrl-b` to `ctrl-a` to be easier to reach with one hand. The terminal is set to `screen-256color` to play nice with irssi (and believe me, they play *nice*). Window indexing is set to start at 1 instead of 0 because it makes more sense when you don't have a numpad. My config then sources [Powerline](https://github.com/Lokaltog/powerline), which is a great utility that looks nice and can present the weather, unread email count, Git branch, etc, right from tmux's status bar. You can remove the last line if you don't intend to use Powerline.

### Using tmux
A lot of people set their terminal to execute `tmux` on startup, but I personally only use it in shell scripts for running certain terminal applications or when I feel like it.

Once you're in a tmux session, you can create new tabs with `ctrl-a c` (or `ctrl-b` if your config hasn't changed it), switch to the next/previous tab with `ctrl-a n`/`ctrl-a p`, or select a tab with `ctrl-a #` where # is the number of the tab. Sessions can be detached with `ctrl-a d` and then reattached later when invoking tmux.

Windows can be split vertically with `ctrl-a %` or horizontally with `ctrl-a "`. You may not be able to view your scrollback with the scrollbar/scrollwheel, in which case you can use `ctrl-a [` to enter "copy mode". Copy mode lets you scroll with `ctrl-d`/`ctrl-u` (amongst the other common scrolling shortcuts), and can be exited with by pressing `q`.

The most useful key binding to know is definitely `ctrl-a ?`, which lists all key bindings. It's also a good idea to check the man page for tmux just to see what's available from the command line.