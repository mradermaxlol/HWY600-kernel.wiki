### Creating an image with bootimager.sh
There is a tool in sources - a script called bootimager.sh. You can use it to make a working boot.img.  
## Preparation
Get the needed ramdisk sources from [here](https://github.com/mradermaxlol/HWY600-ramdisk) - choose the branch you need like most.  
**NOTE: There is repartitioning needed if you are using kernel/ramdisk from experimental branch!**  
## Image creation
Once you've downloaded the ramdisk, extract it to any directory you like, but make sure it is empty and without hidden files! Also, put your kernel binary (y600_kernel.bin) to ~/  
Now, open console and do:  
`cd %ramdisk_dir% && sh ~/%kernel_source%/bootimager.sh`  
This will produce a file called _boot.img_ at ~/ (your userdir).  
**Now you are ready to flash the kernel!**