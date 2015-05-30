tmux is a terminal multiplexer like screen. My configuration changes the command prefix from `ctrl-b` to `ctrl-a`, which is easier to reach with one hand. `$TERM` is set to `screen-256color` to play nice with certain software, and window indexing is set to start at 1 instead of 0.

#### Shortcuts

You can create new tabs with `ctrl-a c` (or `ctrl-b c` if using the default command prefix), switch to the next/previous tab with `ctrl-a n`/`ctrl-a p`, or select a tab with `ctrl-a #` where # is the number of the tab. Sessions can be detached with `ctrl-a d` and then reattached later when invoking tmux.

Windows can be split vertically with `ctrl-a %` or horizontally with `ctrl-a "`. You may not be able to view your scrollback with the scrollbar/scrollwheel, in which case you can use `ctrl-a [` to enter "copy mode". Copy mode lets you scroll with `ctrl-d`/`ctrl-u` (amongst the other common scrolling shortcuts), and can be exited with by pressing `q`.

The most useful key binding to know is definitely `ctrl-a ?`, which lists all key bindings. It's also a good idea to check the man page for tmux just to see what's available from the command line.