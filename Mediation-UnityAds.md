### UnityAds

If you plan to use the SAN SDK to load and display ads from UnityAds via mediation, use this article for integration instructions and information unique to the ad network.

#### Supported Ad Formats

UnityAds currently supports the following ad formats.

| SAN Formats    | UnityAds Ad Formats |
| -------------- | ------------------- |
| Banner         | Banner              |
| Interstitial   | Interstitial        |
| Rewarded Video | Rewarded Video      |

#### Step 1.Add the SAN Mediation SDK

open your project and update the app module’s `build.gradle` to have the following `repositories` and `dependencies`:

```groovy
repositories {
    // ... other project repositories
    mavenCentral()// SAN mediation sdk
}
//...

dependencies {
    // ... other project dependencies
    implementation "com.myadsget:mediation-unityads:4.4.0.+"// SAN mediation sdk
}
```

#### Step 2.Update Your Android Manifest
Add the UnityAds key to meta-data in <application>
```xml
<application
        ...>

        <meta-data
            android:name="com.san.key.UnityAds"
            android:value="your UnityAds Game ID" />
</application>

```

## ChangeLog
### 4.4.0.0(2.1-2023)
SAN Version:`3.13.9.7`<Br/>
UnityAds Version:`4.4.0`<Br/>

### 4.3.0.0(8.25-2022)
SAN Version:`3.12.6.1`<Br/>
UnityAds Version:`4.3.0`<Br/>

### 3.7.5.5（1.20-2022）
SAN Version:`3.5.2`<Br/>
UnityAds Version:`3.7.5`<Br/>

### 3.7.5.4（11.26-2021）
SAN Version:`3.3.0.1`<Br/>
UnityAds Version:`3.7.5`<Br/>

- Support [Test Suite](https://github.com/san-sdk/sample/wiki/Test-Suite)

### 3.7.5.3（11.5-2021）
SAN Version:`3.2.0.5`<Br/>
UnityAds Version:`3.7.5`

### 3.7.5.0（9.6-2021）
SAN Version:`1.3.0.+`<Br/>
UnityAds Version:`3.7.5`

