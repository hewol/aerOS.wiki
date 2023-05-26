In this wiki page we are going to show you how to make your own aerOS!

# Do things before starting

Before we start doing things we need to do several things, first and important part is to get archiso package you can get it by running this command: 

$ sudo pacman -S archiso

archiso only works with Arch Linux based distros except Manjaro for some reason, but it is recommended to do all this in normal Arch Linux, we need to also install zsh so that it compiles without any errors you can install it by running this command:

$ sudo pacman -S zsh

Now, If you are a bash user and want to be bash user and don't to use zsh as default, don't worry you can use zsh without setting it as default by running zsh then pressing the q key, this will quit the zsh setup then load zsh. To tell that zsh is running check weather the $ is replaced with % just like this:

Bash: [hewol@aerOS ~] $
zsh: aerOS%

Then we get git by running this command:

% sudo pacman -S git

Now we are ready to start doing actions!

# Getting the needed files

Now if you are making a custom Arch Linux then you can run this command:

% cp -r /usr/share/archiso/configs/releng/ archlive

however, if you are making a custom aerOS then you have to clone files from our iso-profile repo, you can run this command to clone all files:

% git clone https://github.com/hewol/iso-profile.git

after cloning the repo you will see few files and one folder, go to the archlive directory, now we can start customizing!

# Customizing and Information

Now before we start customizing we need to talk about some files

1. packages.x86_64 - This file contains all packages that will be installed in the archiso
2. pacman.conf (in archlive) - the pacman.conf contains the pacman config when generating the ISo, so it will not be used inside the system.
3. pacman.con (in archlive/airootfs/etc) - the pacman.conf inside the etc inside the airrootfs folder is the pacman config that will be used inside the system.

