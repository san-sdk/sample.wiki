### Mingegral

If you plan to use the SAN SDK to load and display ads from Mintegral via mediation, use this article for integration instructions and information unique to the ad network.

#### Supported Ad Formats

Mingegral currently supports the following ad formats.

| SAN Formats    | Mingegral Ad Formats |
| -------------- | ------------------- |
| Native         | Native              |
| Banner         | Banner              |
| Interstitial   | Interstitial Video  |
| Rewarded Video | Rewarded Video      |

#### Step 1.Add the SAN Mediation SDK

Open your project and update the app module’s `build.gradle` to have the following `repositories` and `dependencies`:

```groovy
repositories {
    // ... other project repositories
    mavenCentral()// SAN mediation sdk
    maven { url  "https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea"}//Mintegral
}
//...

dependencies {
    // ... other project dependencies
    implementation "com.myadsget:mediation-mintegral:16.1.91.+"// SAN mediation sdk
}
```

#### Step 2.Update Your Android Manifest
Add the Mingegral AppKey and AppID to meta-data in <application>
```xml
<application
        ...>
        <!-- This value is the AppKey_AppId of your app application in the Mintegral platform. -->
        <!-- Example: 7c22942b749fe6a6e361b675e96b3ee9_144002 -->
        <meta-data
            android:name="com.san.key.Mintegral"
            android:value="Your Mintegral AppKey_AppID" />
</application>

```

#### Step 3.Display Native Ads
If you need to use NativeAd, You should use [SANNativeAdRenderer](https://github.com/san-sdk/sample/wiki/SANNativeAdRenderer) , which has been adapted to adpaters' native advertising requirements.

#### Step 4.If you use shrinkresource or andResguard or aabResguard, please add resource file to your whitelist.
```
"R.string.mbridge*",
"R.layout.mbridge*",
"R.drawable.mbridge*",
"R.anim.mbridge*",
"R.color.mbridge*",
"R.style.mbridge*",
"R.id.mbridge*"
```

## ChangeLog
### 16.1.91.3（2.22-2023）
SAN Version:`3.13.9.1`<Br/>
Mingegral Version:`16.1.91`<Br/>

### 16.1.91.1（8.25-2022）
SAN Version:`3.12.6.1`<Br/>
Mingegral Version:`16.1.91`<Br/>

### 15.7.41.5（11.26-2021）
SAN Version:`3.3.0.1`<Br/>
Mingegral Version:`15.7.41`<Br/>

- Support [Test Suite](https://github.com/san-sdk/sample/wiki/Test-Suite)

### 15.7.41.4（10.28-2021）
SAN Version:`3.2.0.5`<Br/>
Mingegral Version:`15.7.41`


