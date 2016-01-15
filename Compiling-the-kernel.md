### Compiling kernel binary
Once you are done with all the preparations, you can build the kernel. Providing your environment is configured, do  
`./mk -o=TARGET_BUILD_VARIANT=user y600 n k` (at workdir)  
to build a kernel binary, which is located at out/Download/flash/y600_kernel.bin.  
### Compiling U-Boot binary
Pretty same - the difference is that there is **lk** instead of **k** in the command:  
`./mk -o=TARGET_BUILD_VARIANT=user y600 n lk`  
The binary should be in the same dir as the kernel, if not - search for it in **out**.