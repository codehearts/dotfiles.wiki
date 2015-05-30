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

# Dell XPS 13 (2015)

## Audio
To enable audio, I had to create `/etc/modprobe.d/alsa-base.conf` with the following contents:

    options snd-hda-intel index=1,0

This changes the sound device from HDMI to PCH. The Master channel then needs to be unmuted from `xfce4-mixer` or with `alsamixer` from the `alsa-utils` package. A reboot is then necessary.