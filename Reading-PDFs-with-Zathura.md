Zathura is a vim-inspired PDF reader which is space efficient and incredibly useful. It allows you to browse with familiar vim-like shortcuts, bookmark pages, and reloads automatically if the PDF is updated, which makes writing LaTeX files incredibly nice when paired with [LaTeX-Box](https://github.com/LaTeX-Box-Team/LaTeX-Box) for vim.

### Dependencies
Zathura appears to work best when paired with a plugin, so you basically have a choice between installing mupdf or poppler.

### Setup
I personally went with the mupdf dependency because it was either a smaller package or I had read better things about mupdf. I honestly don't remember anymore, so it might be worth it to research into which package you'll want.

    $ yaourt -S zathura-pdf-mupdf   # To use mupdf for rendering PDFs
    $ yaourt -S zathura-pdf-poppler # To use poppler for rendering PDFs

### Using Zathura
Zathura might be a little intimidating at first. Pressing `o` will start you off with opening a file. By default the height of the page will match the height of the window, but you can make the page as wide as the window by pressing `s`, and return it to be as tall as the window with `a`.

`ctrl-d`/`ctrl-u` will scroll by half the window's height, `ctrl-f`/`ctrl-b` will scroll by the window's height. `J`/`K` can be used to navigate by page, `j`/`k` by a single line. If you're familiar with vim you'll recognized that `gg` and `G` go to the top and bottom respectively, and you can go to any page with `#G` where # is the number of the page.

`ctrl-n` will show/hide the statusbar at the bottom, and `ctrl-m` will toggle the input bar. `q` will quit Zathura. Check out Zathura's man page for a better idea of what it can do!

#### Bookmarking
You can bookmark the current page with `:bmark <bookmark_name>`, and bring up a list of bookmarks with `:blist <tab>`.