dict is a dictionary client that can look up words from a collection of online databases. It's a fairly good and lightweight dictionary/thesaurus/translation reference.

### Setup
dict is in the official Arch repositories.

    $ sudo pacman -S dictd

### Using dict
Of course, the best thing you can do is `$ man dict`. I only really look up words through different databases and filter the output through colorit (`$ dict "colorful" | colorit`). I've written a few [shell scripts](https://github.com/nejsan/arch-shell-scripts/blob/master/define) to use the different available databases to do things like look up a word in a thesaurus or translate a word from English to Swedish.

`$ dict -D` will give you a list of available databases to get started. I personally like gcide for my dictionary and use moby-thes as my thesaurus.