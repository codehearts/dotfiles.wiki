mutt is a popular mail client for checking email from the command line. Along with offlineimap and msmtp, it can create a great workflow for staying on top of your inbox.

### Dependencies
These dependencies are optional for using mutt, but my sample config assumes that they are present.
* offlineimap
* msmtp
* vim
* urlview
* lynx
* feh (light-weight image viewer)
* zathura (PDF reader)

### Setup
I find it more convenient to have my mailbox folders presented in a sidebar, so I've installed `mutt-sidebar` from the AUR instead of the official mutt package. This is a patched version of mutt with a sidebar.

    $ yaourt -S mutt-sidebar # For the patched version with a sidebar
    $ sudo pacman -S mutt    # For plain vanilla mutt

`arch/muttrc-sample` should be modified according to the comments at the top of the file and then moved to `~/.muttrc`. You should also create a `.mutt/` directory in your home directory.

My sample muttrc has three accounts: Gmail, a school address managed through Gmail, and a custom address from my own domain. You can remove the folder-hook and account-hook entries for any of these sample accounts that you don't need. Each of these accounts will have its own directory placed in `~/Mail/`.

`~/.mutt/` will be used to store information such as email aliases and temporary mutt files. `arch/mutt/mailcap` should be moved to `~/.mutt/` to define how certain attachments should be opened. `arch/mutt/solarized-dark` can be moved to `~/.mutt/` if you want to try using that theme with mutt. The rest of my muttrc sets some keys to be more vim-like and changes some display and filter settings. The settings should be fairly well documented and are based on [Steve Losh's Homely Mutt article](http://stevelosh.com/blog/2012/10/the-homely-mutt/).

#### Account setup
Each account has its own config file which should be placed in `~/.mutt/`. This file will also set the location of the mail folder for the account, as well as the account's address, how to send mail from that address, and how certain folders should be treated for that account.

### Quick rundown of the configuration
If you installed `mutt-sidebar`, the vertical arrow keys will navigate the sidebar and the right arrow key will open the selected folder. j/k are used for navigating the inbox. If you installed plain `mutt`, you should delete the sections under `# Sidebar` and `# Sidebar Navigation` in the sample muttrc. The inbox will be sorted by threads, and vim will be started in insert mode for editing messages. Solarized dark will also be set as the theme, although your mileage may vary on how it actually looks.

#### Index view key bindings
* `R`: group reply
* `<tab>`: sync mailbox
* `<space>`: collapse thread
* `O`: sync all mail with offlineimap
* `o`: sync only the inbox with offlineimap
* `#`: mark message as unread
* `p`: begin editing any postponed messages

#### Pager view key bindings
* `j`/`k`: next/previous line
* `gg`/`G`: go to top/bottom
* `R`: group reply
* `ctrl-u`: open links with urlview

#### Compose view key bindings
* `p`: postpone message

The rest of the key bindings are left as their defaults. You can bring up a list of which keys are assigned to what functions from within mutt.

#### Mailcap settings
The mailcap file defines how to open attachments. My settings are as follows, but you should change them to use the software *you* like:
* Images are opened with: feh
* PDFs are opened with: zathura
* HTML is opened with: lynx
* Plain text is opened with: vim