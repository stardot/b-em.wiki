# How to build b-em on Linux
## Scope
These instructions are for Raspbian, which is a variant of Debian for the Raspberry Pi. Debian should be identical. Ubuntu is also very similar so it is likely that the same instructions will work for Ubuntu and it's variants. For other versions of Linux it will be necessary to install the compiler (gcc) together with automake 1.11 and the libraries - refer to the documentation for that distribution for instructions on how to do this. Package names may be slightly different, but should still be recognisable.

Please also note that the main readme has notes on compiling, and is likely to be more up to date than this page. Make sure you check it as well.

## The How To
First set up the network, either plug in a network cable or configure the wifi.

In a terminal window:
Become root and install required libraries and header files. Say Y when it asks you if you really want to, and if you want to install dependencies. You have to do an update to make sure your pi knows what packages are available, otherwise it might try to download files that no longer exist. The upgrade is good practice to do occasionally.

    sudo bash
    apt-get update
    apt-get upgrade
    apt-get install liballegro4-dev libopenal-dev libalut-dev automake1.11
    exit

The exit at the end puts you back as a normal user. Next, create a directory to work in, and change to it.

    mkdir b-em
    cd b-em

If you want stable release 2.2 get it like this:

    wget http://b-em.bbcmicro.com/B-emv2.2Linux.tar.gz
    tar xvf B-emv2.2Linux.tar.gz

If you want the development version from this repository, use:

    wget https://github.com/stardot/b-em/archive/master.zip
    unzip master.zip
    cd b-em-master
    ./autogen.sh

If you want another version, it is pretty easy to tailor the above commands, just download it however you like, unzip it, and change to the directory with the files including _configure_ or _autogen.sh_ in. If the configure command doesn't exist, then run autogen.sh as above to create it.

    ./configure
    make

After you do the configure, check it doesn't error and say you have missing libraries before running make. If you do, search the package manager for the name of the missing library and install it before continuing.

Go and get a cup of tea. It takes a while on a raspberry pi - quicker on bigger computers. Don't worry about the warnings which are typically caused by the compiler getting more picky since the code was written, it still works OK. When the prompt comes back, try it out:

    ./b-em

On a Raspberry Pi while the emulator uses almost one core which suggests it needs a slightly faster CPU, it actually seems to run at the right speed.