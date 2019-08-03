Quick discussion on the lfs issue:

Are you having a problem where images and assets are replaced with plaintext file info?

First you need to download git lfs. Type it's git-lfs on homebrew on mac and in the aur on arch. Otherwise, go to the [site](https://git-lfs.github.com/) to download it.

Then go to the repo and type $ git lfs install

Then $ git lfs fetch

Then $ git lfs pull

Then the assets should probably be loaded. If not repeat the last two steps for a while. Use cat or ranger or something to check if the image files contain plaintext.