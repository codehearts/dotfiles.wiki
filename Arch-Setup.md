I initially had arch on an Asus Zenbook Prime (UX31A), but since that died I've switched to a Dell XPS 13 (2015). The setup is mostly the same, with a few specifics that I'll detail at the end.

# Arch Linux Installation
The first thing I did was install Arch according to the [Arch Wiki's installation guide](https://wiki.archlinux.org/index.php/Installation_guide). For partitioning, I simply removed everything aside from the EFI partition and some reserved partitions. My final partition table looked like this on a 256GB SSD, for reference:

    Device       Size   Type
    /dev/sda1    500M   EFI System
    /dev/sda2    40M    unknown
    /dev/sda3    128M   Microsoft reserved
    /dev/sda4    128G   Linux filesystem
    /dev/sda5    109.4G Microsoft basic data
    /dev/sda6    449M   Windows recovery environment

During the installation, I made sure that `/dev/sda1` was mounted at `/boot`.

For the bootloader, I decided to use rEFInd because it looks nicer than GRUB and I found it easier to configure. To install it, just run `pacman -S refind-efi` and then install it with `refind-install` (assuming you have your EFI partition mounted).

I also installed `sudo` so that my non-root user can run priviledged commands. It's as easy as `pacman -S sudo` and then `visudo` to configure who has what permissions.

## Configuring rEFInd
I really like the [rEFInd Minimal](https://github.com/EvanPurkhiser/rEFInd-minimal) theme by [@EvanPurkhiser](https://github.com/EvanPurkhiser), which can be installed easily with Git on the system. Simply `cd /boot/EFI/refind/` (or your equivalent directory) and run `git clone https://github.com/EvanPurkhiser/rEFInd-minimal.git`. Then just follow the instructions in his repo to get set up.

# Arch Linux Setup
The first thing I did was create my own user by running `useradd -m <user> && passwd <user>`. I then set up the system for my user account by installing Git (`pacman -S git`) and running `git clone https://github.com/nejsan/dotfiles.git`. Just `cd dotfiles` and `./setup.sh --arch` and everything can be set up more-or-less to my liking.

# Dell XPS 13 (2015)

## Audio
To enable audio, I had to create `/etc/modprobe.d/alsa-base.conf` with the following contents:

    options snd-hda-intel index=1,0

This changes the sound device from HDMI to PCH. The Master channel then needs to be unmuted from `xfce4-mixer` or with `alsamixer` from the `alsa-utils` package. A reboot is then necessary.