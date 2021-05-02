Installation of CamoDroid should be pretty straightforward. The following section provides a step-by-step guide for installing and running CamoDroid.

1- Install an Android Emulator and Android Debug Bridge (`adb`). In case you have Android Studio installed, you should already have both and you can skip to the next step. In case you do not have Android Studio installed, I suggest you use the [GenyMotion](https://www.genymotion.com/) emulator. Make sure `adb` installation directory is added to your path variable (make sure you have `adb` added to the list of commands in your terminal or command prompt). Lunch Android emulator (could be any version of Android).

2- Install [frida-tools](https://frida.re/docs/installation/) on your computer, and [frida-server](https://frida.re/docs/android/) on your emulator. Once you are done copying frida-server to the emulator, make sure frida-server is running on the it (using `"adb shell /data/local/tmp/frida-server &"`) 

3- Download CamoDroid and run it using the following command, where `com.example.application` is the package name of the Android application that you would like to analyze. \
`frida -U -f com.example.application -l CamoDroid.js --no-pause`

4- All done, You should be able to see the logs in your terminal!