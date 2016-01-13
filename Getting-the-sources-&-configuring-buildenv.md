### Cloning the repo
Firstly, you have to clone the repository:  

`cd ~/ && git clone https://github.com/mradermaxlol/HWY600-kernel.git  
`This will initialize the repository in your home dir, so that it's at ~/HWY600-kernel  
### Configuring system
**You need a 64-bit OS (x86_64 aka AMD64/EM64T)**  
There are some additional packages needed. To install them, do:  
* For Debian/Ubuntu/Linux Mint/Crunchbang etc.  
`$ sudo apt-get install -y git-core gnupg flex bison gperf libsdl1.2-dev libesd0-dev libwxgtk2.8-dev squashfs-tools build-essential zip curl libncurses5-dev zlib1g-dev pngcrush schedtool g++-multilib lib32z1-dev lib32ncurses5-dev lib32readline-gplv2-dev libxml2-utils u-boot-tools libc6-dev x11proto-core-dev libx11-dev:i386 libreadline6-dev:i386 libgl1-mesa-glx:i386 libgl1-mesa-dev mingw32 tofrodos python-markdown xsltproc`
* For Arch/Manjaro etc.  
`# pacman -S gcc git gnupg flex bison gperf sdl wxgtk squashfs-tools curl ncurses zlib schedtool perl-switch zip unzip libxslt python2-virtualenv bc gcc-multilib lib32-zlib lib32-ncurses lib32-readline rsync`  
You will also need some AUR packages, like  
`libtinfo ncurses5-compat-libs`  
These packages may be installed at once using yaourt ;)  

### Creating a virtual environment  
**Only for systems with Python 3 along with Python 2**  
**Tested on Arch only**  
You need to create a virtual Python 2 environment in your workdir (~/HWY600-kernel):  
`virtualenv2 venv`  
Activate the virtual environment with  
`source venv/bin/activate`  
**This should be done every time you login into a shell in order to compile**  

**You should now read [Getting the toolchain](https://github.com/mradermaxlol/HWY600-kernel/wiki/Getting-the-toolchain) page**