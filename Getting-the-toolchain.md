# Acquiring the toolchain
It's recommended to use Linaro toolchain. You can download binary release from  
**http://snapshots.linaro.org/android/~linaro-android/** (see _toolchain-%ver%_ dir)  
for example. Right now [this release](https://android-build.linaro.org/builds/~linaro-android/toolchain-5.2-2015.10/#build=2) is used to build the kernel. So, you have to download the archive and unpack it, for example, at ~/Linaro/.  
# Specifying CROSS_COMPILE
Since [this commit](https://github.com/mradermaxlol/HWY600-kernel/commit/c6a4859dcc9566e40b50a5ecfab79ffbb8e72ab8) it's **needed** to specify and environment variable to avoid weird errors. Do it with  
`$ export CROSS_COMPILE=~/Linaro/bin/arm-linux-androideabi-`  
and  
`$ export TOOLCHAIN_PREFIX=~/Linaro/bin/arm-linux-androideabi-`  
Yup, a **-** simbol is needed. Now, you are ready to go! Don't forget to specify that variable every time you log into a shell in order to build ;)