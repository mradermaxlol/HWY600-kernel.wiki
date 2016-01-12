# Acquiring the toolchain
It's recommended to use Linaro toolchain. You can download binary release from [here](releases.linaro.org/components/toolchain/binaries/latest-5.2/arm-eabi/), for example. Right now [this release](http://releases.linaro.org/components/toolchain/binaries/latest-5.2/arm-eabi/gcc-linaro-5.2-2015.11-x86_64_arm-eabi.tar.xz) is used to build the kernel. So, you have to download the archive and unpack it, for example, at ~/Linaro/.  
# Specifying CROSS_COMPILE
Since [this commit](https://github.com/mradermaxlol/HWY600-kernel/commit/c6a4859dcc9566e40b50a5ecfab79ffbb8e72ab8) it's **needed** to specify and environment variable to avoid weird errors. Do it with  
`$ export CROSS_COMPILE=~/Linaro/bin/arm-eabi-`  
Yup, a **-** simbol is needed. Now, you are ready to go! Don't forget to specify that variable every time you log into a shell in order to build ;)