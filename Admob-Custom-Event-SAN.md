## Add SAN to AdMob's mediation

### Create mediation

#### Step 1.Click `Mediation` -> `CREATE MEDIATION GROUP` to create a mediation group.

![image-1](https://tva1.sinaimg.cn/large/008i3skNgy1gt66odb8qvj30wu0p1taq.jpg)

#### Step 2.Select the same ad format which created on SAN side.

![image-2](https://tva1.sinaimg.cn/large/008i3skNgy1gt66ov2020j317r0l6dhg.jpg)

#### Step 3.After select the ad unit you created on AdMob which you want to embed mediation, click `ADD CUSTOM EVENT` to set with SAN.

![image-3](https://tva1.sinaimg.cn/large/008i3skNgy1gt66qk3gq4j31h10dqdgz.jpg)

#### Step 4.Add a custom event

> For more information please refer to [Add a custom event](https://support.google.com/admob/answer/3083407?hl=en&ref_topic=7383089)

| Class Name                                              | Parameter                              |
| ------------------------------------------------------- | -------------------------------------- |
| com.google.ads.mediation.san.customevent.SanCustomEvent | Fill in the ad placement id of the SAN |


Add `com.google.ads.mediation.san.customevent.SanCustomEvent` to Class Name.

Add `"your placement ID"` to Parameter，for example:1234

![image-4](https://tva1.sinaimg.cn/large/008i3skNgy1gt66roqntej30y30ikmyo.jpg)


## Add the SAN Admob Custom SDK

Open your project and update the app module’s build.gradle to have the following repositories and dependencies:

```groovy
repositories {
    // ... other project repositories
    mavenCentral()
}
//...

dependencies {
    // ... other project dependencies
    implementation "com.myadsget:admob-san:20.4.0+"// Admob Custom SAN(Admob Version 20.2.0)
    implementation "com.myadsget:san-sdk:3.12.6.+"// SAN sdk
}
```

## Configure AndroidManifest.xml

Add the AppKey in meta-data in the example below


```xml
<manifest>
    <application>
         <meta-data android:name="com.san.APP_KEY"
             android:value="YOUR_APP_KEY"/>
    </application>
</manifest> 
```

> ***YOUR_APP_KEY is a necessary parameter.***

## Optionally Use ProGuard
If you are using ProGuard, add all lines from below to your ProGuard configuration.

```
-keep class * extends com.san.ads.base.SANBaseAd { *; }
```

## About the test
If you are using [AdMob Mediation Test Suite](https://developers.google.com/admob/android/mediation-test-suite) and it shows that the Adapter is **not ready**, this is **normal**.

We looked at the source code for mediation-test-suite and since SANCustom is not part of the adapter, so the initialization status of the adapter is not ready. 
![AdMob Mediation Test Suite Code](https://tva1.sinaimg.cn/large/008i3skNgy1gu857vmmeqj60r70bj0v602.jpg)


## Change Log
### 20.4.0.0（9.15-2022）
SAN Version:`3.12.6.1`<Br/>
AdMob Version:`20.4.0`

### 20.2.0.7（10.28-2021）
SAN Version:`3.1.0.0`<Br/>
AdMob Version:`20.2.0`

### 20.2.0.6(9.15-2021)
[update san-sdk to 1.3.0.+](https://github.com/san-sdk/sample/wiki/Integrate-the-SAN-SDK#step-1-download-the-san-android-sdk)

### 20.2.0.6(8.18-2021)

