LightDM is a display manager, which is what you see before you log into a graphical session. You'll need a greeter to use alongside it, such as the webkit or GTK greeter.

### Setup
I decided to use the Webkit greeter because there's a nice range of themes you can use with it, although it might be less efficient than the other greeters; you can find [more greeters on the Arch wiki](https://wiki.archlinux.org/index.php/LightDM#Greeter). To install all of the necessary packages, I opted to simply install the Bevel theme from the AUR and have it install its dependencies.

    $ yaourt -S lightdm-webkit-theme-bevel-git