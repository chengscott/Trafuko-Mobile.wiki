## Bugs

1. [fbsdk](https://github.com/facebook/react-native-fbsdk): ```error: can't find node_module/react-native-fbsdk```

- The turtorial is wrong, ```react-native install react-native-fbsdk``` is not valid in command line.
```
npm i -S react-native-fbsdk
react-native link react-native-fbsdk
```

2. ```can't find index.android.js in any entry root```
```
npm start -- -reset-cache
```

3. ```java.io.IOException: Could not delete path```
	1. ```cd andriod && ./gradlew clean```
	2. Uninstall app in AVD
	3. Close any possible file handler

4. Some Android 5.0+ device error
- default settings
```
classpath 'com.android.tools.build:gradle:2.2.3' (project/build.gradle
distributionUrl=https\://services.gradle.org/distributions/gradle-2.14.1-all.zip (android/gradle/**.properity)
```
- specific settings for Android 5.0+
```
classpath 'com.android.tools.build:gradle:1.2.3' (project/build.gradle
distributionUrl=https://services.gradle.org/distributions/gradle-2.2-all.zip (android/gradle/**.properity)
```

5. [tinder-swipe-cards](https://github.com/meteor-factory/react-native-tinder-swipe-cards) [Issue #90](https://github.com/meteor-factory/react-native-tinder-swipe-cards/issues/90): ```Error while updating property 'transform' of a view managed by: RCTView```

- Already fixed in a merged [PR #61](https://github.com/meteor-factory/react-native-tinder-swipe-cards/pull/61), but not yet deploy to npm.


## Tips
1. Show key of```debug.keystore``` for Windows
```
keytool -exportcert -alias androiddebugkey -keystore %HOMEPATH%\.android\debug.keystore | openssl sha1 -binary | openssl base64
```

2. clean cache
```
yarn cache clean
```

3. May Try
```
react-native link
gradlew clean
```

4. Physical device
```
adb reverse tcp:8081 tcp:8081
```
