IccTA is based on FlowDroid and Epicc to perform Inter-Component (and Inter-Application) Communication based Taint Analysis. The easiest way (or best practice) of running IccTA is to import all respective projects into Eclipse.

# Step 1: Preparing IccTA's running environment
More specifically, to launch IccTA, the following components are needed.
* Jasmin: https://github.com/Sable/jasmin
* Heros: https://github.com/Sable/heros
* Soot: https://github.com/Sable/soot
* soot-infoflow: https://github.com/secure-software-engineering/soot-infoflow
* soot-infoflow-android: https://github.com/secure-software-engineering/soot-infoflow-android
* soot-infoflow-android-iccta


# Step 2: Customizing configurations.

# Step 3: Launching IccTA

After you have downloaded and/or built all required components, you can run IccTA:

```
java -jar IccTA.jar -apkPath ~/github/DroidBench/apk/InterCompCommunication_startActivity1/InterCompCommunication_startActivity1.apk  -androidJars ~/github/android-platforms -iccProvider epicc -enableDB -intentMatchLevel 3
``` 