I use mutt-sidebar alongside offlineimap and msmtp to check email from the terminal. This is the basic setup that my config provides:

#### Sidebar
* Vertical arrow keys: select next/previous folder
* Right arrow key: opens the selected folder

#### Index view key bindings
The inbox is sorted by threads, and vim will be started in insert mode for editing messages.
* `j`/`k`: select next/previous message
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
The mailcap file defines how to open attachments. My settings are as follows:
* Images are opened with: feh
* PDFs are opened with: zathura
* HTML is opened with: firefox
* Plain text is opened with: vim 