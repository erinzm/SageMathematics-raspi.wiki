Ok. Compiling Sage Math isn't *that* scary, but patience will _really_ help!

Get the latest Raspbian (NOOBS is fine. You always should build Sage on a fresh Raspbian.)

Because we need *so* much RAM to do stuff, let's go to Advanced Options -> Memory Split in the `raspi-config` menu, and set it to 16 MB.
Expand your filesystem too! Then reboot.

We need some dependencies, just `apt-get install` them:
````bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install imagemagick
sudo apt-get install gcc-4.7
sudo apt-get install g++-4.7
sudo apt-get install gfortran-4.7
sudo apt-get install texlive-latex-base
sudo apt-get install m4
sudo apt-get install ffmpeg
sudo apt-get install dvipng
````

Grab the source (you should probably update this with the latest version):
````bash
wget http://boxen.math.washington.edu/home/sagemath/sage-mirror/src/sage-6.0.tar.gz
````

Extract it and `cd` in:
````bash
tar zxvf sage-6.0.tar.gz
cd sage-6.0
````

##BEFORE EVERY BUILD ATTEMPT,
##RUN THESE COMMANDS!
````bash
export CFLAGS="-mfloat-abi=hard $CFLAGS"
export CXXFLAGS="-mfloat-abi=hard $CXXFLAGS"
export FC="gfortran-4.7"
export SAGE_INSTALL_GCC=no
````

The first 2 lines tell `gcc` and `g++` to use hard float arithmetic (hardware FPU).
Setting `$FC` lets the ATLAS (and other Fortran libraries) build system to use `gfortran-4.7` as the Fortran compiler.
Setting `$SAGE_INSTALL_GCC` to no prevents Sage building its own copy of GCC from source, which takes *way* too long.

Kick off the build:
````bash
make
```` 

Time to wait. This isn't your normal make-and-drink-a-cup-of-coffee build time; it's a "watch ~~your favorite movie~~ every movie you own" build time.

After a couple of days, it should fail on `libm4ri(e)`.
This is OK. Let's do a `sudo shutdown -r now` to reboot, then cd back to our build directory.
Find 2 flash drives, preferably >= 1 GB. Plug them in. They *will* be wiped and *might* be harmed since we'll use them as swap space; don't use devices you have data on that you need.

Now tell Linux to make swap partitions and swap onto the drives:
````bash
sudo mkswap /dev/sda
sudo mkswap /dev/sdb
sudo swapon /dev/sda
sudo swapon /dev/sdb
````

Check that it's working:
````bash
swapon -s
free -k
````
Each command should report *lots* of swap.

Do all of those annoying `export ...` commands again, then just do the magic command in the build directory:
````bash
make
````

It'll *probably* fail again on `cvxopts`, just do
````bash
sudo ln /usr/lib/gcc/arm-linux-gnueabihf/4.7/libgfortran* /usr/lib
````

and `make` again.

When the build stops at `tachyon`, we need to `cd` to `build/pkgs/tachyon`.
Then `nano spkg-install`, and replace the line `armv7l)` with `armv7l|armv6l)`.
Save, `cd` back to the build directory, and
````bash
make
````

That'll finish. The build is now done 😈.
You can just run `./sage` to get a REPL now.

> liam
