# Welcome to the aerOS wiki!

You can help us make aerOS wiki better by emailing us at hewol@proton.me or join our Discord Sever: https://discord.gg/haTmcAtKCP

![aerOS](https://hewol.github.io/assets/img/aeros-pic.png)

# Steps to build

Create a directory where the resulting files of `mkarchiso` will go eg: `mkdir ~/iso`.<br>
You can replace `~/iso` with your own directory of your choice.

- `git clone https://github.com/hewol/aerOS`
- `cd aerOS`
- `sudo mkarchiso -v -w ~/iso/aerOS/ -o ~/iso archlive`

**NOTE**: Make sure `chaotic-mirrorlist` is present in `/ect/pacman.d/`.

**NOTE**: Make sure to clean the `~/iso/` directory before rebuilding: `yes | rm -r ~/iso/aerOS*`.

**NOTE**: Our package repository is hosted on github pages which might not work all the time
so keep trying until it works :).
