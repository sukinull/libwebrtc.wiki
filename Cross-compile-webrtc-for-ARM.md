#
See this first, [EPEL7](https://github.com/sukinull/libwebrtc/wiki/EPEL7)

# Prepare for cross compile

1. Install packages 
 * Download [JDK 7 for ARM](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-arm-downloads-2187468.html)
   Unpack into /opt/jdk-7-oracle-armhf as $JAVA_HOME
 * Get packages
  ```
  sudo yum install binutils-arm-linux-gnu gcc-arm-linux-gnu redhat-lsb
  sudo yum install debootstrap qemu-system-arm
  ```
 * If you were Ubuntu 12.04 (precise), 14.04 (trusty),  14.10 (utopic) and 15.04 (vivid)
  This script will help you much

  ```
  build/install-build-deps.sh --arm
  ```

2.  Create sysroot with debootstrap or do it by yourself: 

 ```
 sudo debootstrap --arch armhf --foreign --include=g++,libasound2-dev,libpulse-dev,libudev-dev,libexpat1- dev,libnss3-dev,libgtk2.0-dev wheezy rootfs
 sudo cp /usr/bin/qemu-arm-static rootfs/usr/bin/
 sudo chroot rootfs /debootstrap/debootstrap --second-stage
 find rootfs/usr/lib/arm-linux-gnueabihf -lname '/*' -printf '%p %l\n' | while read link target
 do
     sudo ln -snfv "../../..${target}" "${link}"
 done
 find rootfs/usr/lib/arm-linux-gnueabihf/pkgconfig -printf "%f\n" | while read target 
 do
     sudo ln -snfv "../../lib/arm-linux-gnueabihf/pkgconfig/${target}" rootfs/usr/share/pkgconfig/${target}
 done
 ```

3. Set up environmental variables

 ```
 export PATH=$HOME/Build/depot_tools:$PATH
 export JAVA_HOME=/opt/jdk-7-oracle-armhf/
 export GYP_DEFINES="target_arch=arm arm_version=6 arm_neon=0 arm_float_abi=hard"
 export GYP_CROSSCOMPILE=1
 export CC=arm-linux-gnueabihf-gcc
 export CXX=arm-linux-gnueabihf-g++
 export AR=arm-linux-gnueabihf-ar
 export CC_host=gcc
 export CXX_host=g++
 export GYP_GENERATORS="make"
 export GYP_DEFINES="$GYP_DEFINES target_arch=arm arm_version=6"
 # export GYP_DEFINES="$GYP_DEFINES target_arch=arm arm_version=6 arm_float_abi=hard clang=0 include_tests=0 sysroot=$(pwd)/rootfs werror="
 # export C_INCLUDE_PATH=/usr/include:/usr/include/arm-linux-gnueabihf
 # export CPLUS_INCLUDE_PATH=/usr/include:/usr/include/arm-linux-gnueabihf

 export CROSS_COMPILE=arm-linux-gnueabihf-
 ```

