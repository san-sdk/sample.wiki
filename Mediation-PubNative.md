### PubNative

If you plan to use the SAN SDK to load and display ads from PubNative via mediation, use this article for integration instructions and information unique to the ad network.

#### Supported Ad Formats

PubNative currently supports the following ad formats.

| SAN Formats    | PubNative Ad Formats |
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
    maven { url 'https://verve.jfrog.io/artifactory/verve-gradle-release' }//PubNative
}
//...

dependencies {
    // ... other project dependencies
    implementation "com.myadsget:mediation-pubnative:2.14.0.+"// SAN mediation sdk
}
```
#### Step 2.Update Your Android Manifest
Add the PubNative key to meta-data in <application>
```xml
<application
        ...>

        <meta-data
            android:name="com.san.key.PubNative"
            android:value="your PubNative App token" />
</application>

```


## ChangeLog
### 2.14.0.2（8.25-2022）
SAN Version:`3.13.9.1`<Br/>
PubNative Version:`2.14.0`<Br/>

### 2.14.0.0（8.25-2022）
SAN Version:`3.12.6.1`<Br/>
PubNative Version:`2.14.0`<Br/>

### 2.6.1.4（11.26-2021）
SAN Version:`3.3.0.1`<Br/>
PubNative Version:`2.6.1`<Br/>

- Support [Test Suite](https://github.com/san-sdk/sample/wiki/Test-Suite)

### 2.6.1.3（11.5-2021）
SAN Version:`3.2.0.5`<Br/>
PubNative Version:`2.6.1`

### 2.6.1.0（9.6-2021）
SAN Version:`1.3.0.+`<Br/>
PubNative Version:`2.6.1`

