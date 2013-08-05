### Setup
Dropbox can be installed from the AUR.

    $ yaourt -S dropbox

Running `dropboxd` will start the Dropbox daemon. You can run this on startup via `~/.xinitrc` or possibly your desktop environment, but I personally launch Dropbox once netctl has successfully connected to a network. This way it's only running when I have a connection, and stops and starts as my wireless goes down and up. And trust me, as a university student it goes down and up *frequently*.

I have Dropbox start automatically with a netctl hook. If you're also using netctl, you can modify `arch/etc/netctl/hooks/dropbox_management-sample` according to the comment at the top of the file and then move it to `/etc/netctl/hooks/dropbox_management`. You may need to make it executable with `$ sudo chmod +x /etc/netctl/hooks/dropbox_management`. From then on, Dropbox should automatically start when you have a connection! Although netctl can be a bit finicky, so your mileage may vary.