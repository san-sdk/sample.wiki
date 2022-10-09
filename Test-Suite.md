## SAN Test Suite 

SAN Ad Mediation Test Suite allows you to test whether you have correctly configured your app and ad units to be able to display ads from third-party networks through mediation. This guide outlines how to use the SAN Ad Mediation Test Suite in your Android app by integrating the tool into your app.


## Main features.
- You can check the waterfall information of your placement ID
- Check exceptions for sdk integration
- You can make requests for single-level ads in the waterfall



## Prerequisites

Ensure you have the SAN SDK integrated

Copy the following required dependencies into your apps `build.gradle` file:

```groovy
dependencies {
    // You should already have the ads dependency in your app.
    implementation "com.myadsget:san-sdk:+"
    implementation "com.myadsget:test-suite:1.0.2"
}
```

Include the mavenCentral() repository in your top-level build.gradle file:

```groovy
buildscript {

   repositories {
       google()
       mavenCentral()
   }
   dependencies {
       classpath 'com.android.tools.build:gradle:3.2.1'
   }
}

allprojects {
   repositories {
       google()
       mavenCentral()
   }
}
```

## Launching the SAN Test Suite
> Once the SAN SDK has been initialised, use the following code where you need it

```java
 SANTestSuite.launch(activity);
```

You will open the following screen

![image-20211118165303690](https://tva1.sinaimg.cn/large/008i3skNgy1gwjekisopej30u01o0jus.jpg)

If you do not find a red exception indication, your SAN access is fine

If you find a red alert, fix it



