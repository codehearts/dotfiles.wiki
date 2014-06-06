mpd maintains a database of your music, and can be used with another client to play music. I personally use ncmpcpp to play audio from the terminal.

### Setup
On Arch, mpd is in the official repositories.

    $ sudo pacman -S mpd

After installing mpd, I created some files and directories for it to use.

    $ mkdir -p ~/.mpd/{playlists,tmp}
    $ touch ~/.mpd/{database,log,pid,state}

Then I edited `~/.mpd/mpd.conf` to use them. You can use my personal configuration file at `mpd.conf`. It uses `~/Music/` as the directory where my music is stored and the files/directories that I created for their own purposes. Nothing else is changed aside from that, so it's practically a clean slate.