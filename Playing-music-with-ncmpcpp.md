ncmpcpp is an mpd client which runs from the terminal and is fairly full-featured.

### Setup
On Arch, ncmpcpp is in the official repositories.
    
    $ sudo pacman -S ncmpcpp

I copied the sample config from `/usr/share/doc/ncmpcpp/config` to `~/.ncmpcpp/config` and modified the `mpd_host`, `mpd_port`, and `mpd_music_dir` for my configuration. If you're using my `mpd.conf`, you can move `ncmpcpp/{config,keys}` to `~/.ncmpcpp/`.

I changed the `song_list_format` and `song_columns_list_format` in my config to be more colorful, and tweaked a few other settings to my liking. I also modified `~/.ncmpcpp/keys` to allow `ctrl-d`/`ctrl-u` for scrolling.

### Using ncmpcpp
ncmpcpp has 10 screens, accessible by number. Pressing `1` will show you a list of all available keyboard shortcuts. `2` is the playlist, which is what you'll actually listen to. ncmpcpp tells you all of this when you execute it, but if you ever forget how to use it the best thing to do is press `1`.

### Configuring media keys to control ncmpcpp
I've set up a few shortcuts to control ncmpcpp with fn keys. The commands you'll want to execute are as follows:

* Play/pause
  * `ncmpcpp toggle`
* Next/previous track
  * `ncmpcpp next`/`ncmpcpp prev`
* Stop
  * `ncmpcpp stop`