# Setup environment

* Install last [JDK](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* Add JDK to System Variables
   - On MacOS add this to system variables, by editing ~/.bash_profile as following:
      export JAVA_HOME=`/usr/libexec/java_home`
   - On Windows - Right click on My Computer and select Properties. On the Advanced tab, select Environment 
     Variables, and then edit JAVA_HOME to point to where the JDK software is located, for example, C:\Program 
     Files\Java\jdk-x.x.x(YOUR INSTALLED VERSION)

# Setup Android Environment

* Install Android SDK and add it to System PATH or just install Android Studio(Android SDK will be installed automatically). If AutoPlay doesn't find any local install of Android SDK, he will try to use an embedded version from AutoPlay/ThirdParty folder.

# Setup iOS Environment

* Install xCode and run it for the first time. 
* Install usbmuxd - in terminal "brew install usbmuxd" 
* Install ios-deploy lib. How to install read this. 

Note: After connecting iOS device first time to this mac with xCode installed – run xCode to link symbols for your device. (to avoid problems with ios-deploy) 

