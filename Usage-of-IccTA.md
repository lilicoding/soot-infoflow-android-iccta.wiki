IccTA is based on FlowDroid and Epicc to perform Inter-Component (and Inter-Application) Communication based Taint Analysis. 

# Prepare environment
More specifically, to launch IccTA, the following components are needed.
* Jasmin: https://github.com/Sable/jasmin
* Heros: https://github.com/Sable/heros
* Soot: https://github.com/Sable/soot
* soot-infoflow: https://github.com/lilicoding/soot-infoflow
* soot-infoflow-android: https://github.com/lilicoding/soot-infoflow-android
* soot-infoflow-android-iccta: https://github.com/lilicoding/soot-infoflow-android-iccta.git
* Epicc: included in the IccTA project under the directory of soot-infoflow-android-iccta/iccProvider/epicc

The easiest way (or best practice) of running IccTA is to import all the above projects into Eclipse.

# Customise configurations.

After the IccTA's running environment is finishing, some configurations need to be customised before launch IccTA.
In detail, the following modifications are needed.

For Epicc
* iccProvider/epicc/runEpicc.sh, where you can customise the database's HOST, NAME, USERNAME and PASSWORD as well as the ANDROID_JARS.

For IccTA
* res/jdbc.xml, where you need to customise the information of your database.

# Launch IccTA

After you have downloaded and/or built all required components, you can run IccTA:

```
java -jar IccTA.jar -apkPath ~/github/DroidBench/apk/InterCompCommunication_startActivity1/InterCompCommunication_startActivity1.apk  -androidJars ~/github/android-platforms -iccProvider epicc -enableDB -intentMatchLevel 3
``` 