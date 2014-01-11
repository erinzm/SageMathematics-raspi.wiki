Ok. Compiling Sage Math isn't *that* scary, but patience will _really_ help!
So, the very first thing we need to do is take a deep breath. [sigh]. That's better.
Now, get the latest Raspbian with NOOBS (you always should build Sage on a fresh Raspbian.)
Because we need *so* much space to do stuff, let's go to Advanced Options -> Memory Split, and set it to 16 mB.
Expand your filesystem too!
Then finish. Select Reboot Now: Yes.
We need some dependencies, let's just `apt-get` them:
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

OK. Let's get the source:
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

The first 2 lines tell `make` that we need to use hard float arithmetic (hardware FPU).
Setting `$FC` prevents an error when configuring ATLAS: `Cannot execute Fortran compiler ($FC)!`
Setting `$SAGE_INSTALL_GCC` to no prevents Sage building GCC from source, which takes *way* too long.

Now, for the _*BIG MOMENT*_!!!
````bash
make
```` 

OK. Let's just wait - I'd suggest watching ~~a few~~ all of your favorite movies, or just go about life as normal (-;.

After a couple of days, it should fail on `libm4ri(e)`.
OK. Let's do a `sudo shutdown -r now` to reboot, then cd back to our build directory.
Now let's find 2 flash drives.
Preferably, these *should* be >= 1 gB.
Plug em' in!
Now you'd better know if you have anything on them - the next step will wipe them,
and make an `ext4` filesystem on each:
````bash
sudo mkfs.ext4 /dev/sda
sudo mkfs.ext4 /dev/sdb
````
If those `/dev/sd*`s aren't matching your devices, just `ls /dev/sd*` and find out how to replace them.
Answer `y` if it asks "Proceed anyway?".

Now tell Linux to swap onto them:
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

When the build stops at `tachyon`, just do
````bash
(cd local/var/tmp/sage/build/tachyon-0.98.9.p5' && '../../../../../../sage --sh')
````
from the build directory.
Do `nano spkg-install`, then find the line
````bash
armv7l)
````
and change it to `armv6l)`.
Now do ./spkg-install
After that finished, `exit`, and 
````bash
make
````
again.