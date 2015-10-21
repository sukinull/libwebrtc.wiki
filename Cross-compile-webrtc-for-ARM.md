#
See this first, [EPEL7](https://github.com/sukinull/libwebrtc/wiki/EPEL7)

# Prepare for cross compile

1. Install packages 
 * Download [JDK 7 for ARM](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-arm-downloads-2187468.html)
   Unpack into /opt/jdk-7-oracle-armhf as $JAVA_HOME
 * 
  ```
  sudo yum install binutils-arm-linux-gnu.x86_64 gcc-arm-linux-gnu.x86_64 
  ```
2. Set up environmental variables

 ```
 export JAVA_HOME=/opt/jdk-7-oracle-armhf/
 export PATH="$(pwd)/depot_tools:$PATH"
 export GYP_GENERATORS="make"
 export GYP_DEFINES="$GYP_DEFINES target_arch=arm arm_version=6"
 # export C_INCLUDE_PATH=/usr/include:/usr/include/arm-linux-gnueabihf
 # export CPLUS_INCLUDE_PATH=/usr/include:/usr/include/arm-linux-gnueabihf

 export CROSS_COMPILE=arm-linux-gnu-
 ```

