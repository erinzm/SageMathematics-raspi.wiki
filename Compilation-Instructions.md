Ok. Compiling Sage Math isn't *that* scary, but patience will _really_ help!
So, the very first thing we need to do is take a deep breath. [sigh]. That's better.
Now, get the latest Raspbian with NOOBS (you always should build Sage on a fresh Raspbian.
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