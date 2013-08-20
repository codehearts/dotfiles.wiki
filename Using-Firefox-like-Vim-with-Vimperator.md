Vimperator is a Firefox plugin that heavily modifies Firefox to make it function a bit more like Vim. I use it because I personally can not stand the trackpad on my laptop.

### Setup
Like Vim, Vimperator uses a config file. My `.vimperatorrc` is configured to disable all UI chrome except the tab bar and use my own color scheme because the Vimperator default is a bit garish (not that my own theme is that much better, yet). I've also changed some keybindings to make Vimperator more enjoyable for me.

The `.vimperatorrc` should go in your home directory. I've also created a `~/.vimperator/colors/` directory to put my own color schemes.

### Using Vimperator
I recommend reading Vimperator's documentation, but to get your started: `ctrl-d`/`ctrl-u`/`ctrl-f`/`ctrl-b` all work for scrolling, and `j`/`k` can also be used to scroll by a single line. `f` will place numbers next to all visible links on the page; just type the number of the link you want to follow. Using `F` will do the same thing but open the link in a new tab.

`o` can be used to open a page, and `t` can be used to open a new page. If you press `i` in normal mode, the next keystroke will be handled by Firefox and not Vimperator. You can also use the `insert` key to disable Vimperator's keybindings until you press `insert` again. This can be useful when Vimperator starts getting in the way instead of making things easier.