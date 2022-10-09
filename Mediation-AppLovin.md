### AppLovin

If you plan to use the SAN SDK to load and display ads from AppLovin via mediation, use this article for integration instructions and information unique to the ad network.

#### Supported Ad Formats

AppLovin currently supports the following ad formats.

| SAN Formats    | AppLovin Ad Formats |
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
    implementation "com.myadsget:mediation-applovin:11.3.3.+"// SAN mediation sdk
}
```
#### Step 2.Update Your Android Manifest
Add the applovin key to meta-data in <application>
```xml
<application
        ...>

        <meta-data android:name="applovin.sdk.key"
            android:value="your applovin SDK Key"/>

</application>

```
## ChangeLog
### 11.3.3.0（8.25-2022）
SAN Version:`3.12.6.1`<Br/>
AppLovin Version:`11.3.3`<Br/>

### 10.3.3.4（11.26-2021）
SAN Version:`3.3.0.1`<Br/>
AppLovin Version:`10.3.3`<Br/>

- Support [Test Suite](https://github.com/san-sdk/sample/wiki/Test-Suite)

### 10.3.3.3（11.5-2021）
SAN Version:`3.2.0.5`<Br/>
AppLovin Version:`10.3.3`

### 10.3.3.0（9.6-2021）
SAN Version:`1.3.0.+`<Br/>
AppLovin Version:`10.3.3`