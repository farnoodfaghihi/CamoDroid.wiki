Installation of CamoDroid should be pretty straightforward. The following section provides a step-by-step guide for installing and running CamoDroid.

1- Install an Android Emulator (I suggest [GenyMotion](https://www.genymotion.com/)) and [Android Debug Bridge](https://developer.android.com/studio/command-line/adb/) (`adb`). In case you have Android Studio on your system, you should have both installed already. Make sure `adb` installation directory is added to your path variable (`adb` should be present in the list of commands in your terminal or command prompt). Lunch Android emulator (you can use any version of Android).

2- Install [frida-tools](https://frida.re/docs/installation/) on your computer, and [frida-server](https://frida.re/docs/android/) on your emulator. Make sure `frida-server` process is running on the emulator (using `adb shell "/data/local/tmp/frida-server &"`) 

3- Download user data from [here](https://queensuca-my.sharepoint.com/:u:/g/personal/18sffg_queensu_ca/ERhBgWVA425AoSPnZyXvi2QBJPMF1hzgVrG_KQnl3JFL_Q), decompress it, and upload it to a folder of your choice on the device. You can use `adb` to upload folders and files to your device (`adb push 5100Files "/sdcard/Download"` where `/sdcard/Download` is the folder where you would like the files to be uploaded to). In case you do not need to have user data in your sandbox, you can skip this step. 

4- Download CamoDroid and run it using the following command. Please note that `com.example.application` is the package name of the Android application that you would like to analyze. \
`frida -U -f com. example.application -l CamoDroid.js --no-pause`

5- All done, You should be able to see the logs in your terminal!
<br/>
<br/>
<br/>
<br/>
In case you find CamoDroid useful, Please do not forget to cite our work! 

Thanks!