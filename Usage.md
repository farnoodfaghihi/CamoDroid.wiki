After completing the installation phase, you can use CamoDroid in the following way:

Let us assume that you would like to analyze Android application with package name 'com.example.application'.

1- Open your terminal (or command line on windows).

2- Install the application on the device using the command `adb install /path/to/your/apk/file`.

3- Run Frida-server on your Android device using the command `adb shell /data/local/tmp/frida-server &`.

4- Start CamoDroid using the command `frida -U -f com.example.application -l CamoDroid.js --no-pause`. 

5- All done, You should be able to see the logs (that look like the following in your terminal)!

`Call to Native API method "libc.so:fopen"`
`arg[0]: /proc/self/cmdline`
`Return value = File *`

`Call to Native API method "libc.so:__system_property_get"`
`arg[0]: ro.kernel.qemu`
`Return value = 0`

`Call to Java Reflection method "android.net.NetworkInfo$State.values"`
`arg[0]: null`
`arg[1]: `
`Return value = [Landroid.net.NetworkInfo$State;@6de448`

`Call to Java API method "android.net.ConnectivityManager.getActiveNetworkInfo[0]"`
`Return value = [type: WIFI[], state: CONNECTED/CONNECTED, reason: (unspecified), extra: "AndroidWifi", failover: false, available: true, roaming: false, metered: false]`

`Call to Java API method "android.telephony.TelephonyManager.getSubscriberId"`
`Return value = 5424643325`

`Call to Java API method "android.telephony.TelephonyManager.getDeviceId"`
`Return value = 333650816387732`

`Call to Java API method "android.telephony.TelephonyManager.getLine1Number"`
`Return value = 3334567656`
