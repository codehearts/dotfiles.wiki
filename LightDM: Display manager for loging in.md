LightDM is a display manager, which is what you see before you log into a graphical session (typically an X session). You'll also need a greeter to use it, and you have choices between using GTK, WebKit, and so on for it.

### Setup
LightDM is in the official repositories. I decided to use the GTK3 greeter, but you can find [more greeters on the Arch wiki](https://wiki.archlinux.org/index.php/LightDM#Greeter). 

    $ sudo pacman -S lightdm-gtk3-greeter

### Customizing
You can customize the LightDM greeter by modifying its config file. For the GTK greater, you'll want to modify `/etc/lightdm/lightdm-gtk-greeter.conf`.