Welcome to the CamoDroid wiki!

CamoDroid is an open-source and open-architecture Android application analysis environment (sandbox) that is resilient against emulator evasion. 

CamoDroid sandbox is capable of mimicking real devices considering various levels and features. It reconstructs the properties of real smartphones both at Java and native code layer and . 
- CamoDroid can mimic actual devices to running applications by cloaking the existence of the analysis environment. It monitors Java and native (C++) APIs that can be used for the identification of Android sandbox and provides return values similar to those provided by real devices.
- It simulates sensors to running applications and provides sensor reading to running apps. 
- CamoDroid mimics the actual user data (by benefiting from a dataset of files that contains various file types).
- It logs the execution of permission-protected API calls made by applications. 
- It benefits from an open architecture. Please feel free to contribute!

# Installation
For the installation manual and usage example, you can refer to the [Installation page](https://github.com/farnoodfaghihi/CamoDroid/wiki/Installation).

# Scientific publication
Please do not forget to cite our work.
### CamoDroid: An Android Application Analysis Environment Resilient Against Sandbox Evasion