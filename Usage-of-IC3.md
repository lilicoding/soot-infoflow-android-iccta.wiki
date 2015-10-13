Now, you can use IC3 (under iccProvider directory), a more sophisticated tool, to build ICC links before launching IccTA. More information about IC3 can be found [website](http://siis.cse.psu.edu/ic3/) and [github](https://github.com/siis/ic3).
If you encounter any problems of IC3, you can submit them to the [issue tracker for IC3](https://github.com/siis/ic3/issues).


The usage of IC3 (as same as Epicc):
* Setup database environment.
```
1) create a database: mysql -uusername -ppassword -e 'create database db_name';
//currently the data name is recommended to be 'cc'.
2) import the scheme: mysql -uusername -ppassword cc < res/schema;    
```

* Setup IC3's configuration, the cc.properties, mainly you need to at least customise your DB username and password.

* Launch IC3.
```
./runIC3.sh $path_of_apk
```

* Launch IccTA.

~~// This time, please give value 'ic3' to -iccProvider of IccTA.~~
~~java -Xmx8192m -jar IccTA.jar -apkPath $APP -androidJars $ANDROID_JARS -iccProvider ic3 -intentMatchLevel 3~~
```
// This time, please configuring ``res/iccta.properties" for setting iccProvider=ic3
java -Xmx8g -jar IccTA.jar $APP $ANDROID_JARS
```