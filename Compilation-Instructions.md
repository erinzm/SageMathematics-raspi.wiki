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
Do all of those annoying `export ...` commands again, now let's find 2 flash drives.
Preferably, these *should* be >= 1 gB.
Plug em' in!
Let's make some mount points:
````bash
sudo mkdir /mnt/stick1
sudo mkdir /mnt/stick2
````
Now you'd better know if you have anything on them - the next step will wipe them,
and make an `ext4` filesystem on each:
````bash
sudo mkfs.ext4 /dev/sda1
sudo mkfs.ext4 /dev/sdb1
````
If those `/dev/sd*`s aren't matching your devices, just `ls /dev/sd*` and find out how to replace them.
Answer `y` if it asks "Proceed anyway?".

Figure out how much space each stick has available by `df -h <device location in /dev/sd** format>`.
Now you need to write those sizes down - They'll be important.
Mount each stick:
````bash
sudo mount -t ext4 /dev/sda1 /mnt/stick1
sudo mount -t ext4 /dev/sdb1 /mnt/stick2
````

Now multiply each of those sizes by 7/8, and drop everything after the decimal.
##BE VERY CAREFUL WITH `dd`: YOU CAN WIPE YOUR COMPUTER COMPLETELY:
###You'll lose *ALL* the files.
Then `cd` to each `/mnt/stick*` mount point, and while there, do:
````bash
dd if=/dev/zero of=swap bs=1M count=<insert computed size here>
````
It may take awhile.

Now we need to tell Linux that each is a swap file and they need to be used.
You'll need to do this every time you reboot:
````bash
sudo mkswap /mnt/stick1/swap
sudo mkswap /mnt/stick2/swap
sudo swapon /mnt/stick1/swap
sudo swapon /mnt/stick2/swap
````

Check that it's working:
````bash
swapon -s
free -k
````
Each command should report *lots* of swap.




