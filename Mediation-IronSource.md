### IronSource

If you plan to use the SAN SDK to load and display ads from IronSource via mediation, use this article for integration instructions and information unique to the ad network.

#### Supported Ad Formats

IronSource currently supports the following ad formats.

| SAN Formats    | IronSource Ad Formats |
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
    maven { url 'https://android-sdk.is.com/'}//IronSource
}
//...

dependencies {
    // ... other project dependencies
    implementation "com.myadsget:mediation-ironsource:7.2.3.+"// SAN mediation sdk
}
```

#### Step 2.Update Your Android Manifest
Add the IronSource key to meta-data in <application>
```xml
<application
        ...>

        <meta-data
            android:name="com.san.key.IronSource"
            android:value="your IronSource App key" />
</application>

```

## ChangeLog
### 7.2.3.0（8.25-2022）
SAN Version:`3.12.6.1`<Br/>
IronSource Version:`7.2.3`<Br/>

### 7.1.8.6（1.20-2022）
SAN Version:`3.5.2`<Br/>
IronSource Version:`7.1.8`<Br/>

### 7.1.8.5（11.26-2021）
SAN Version:`3.3.0.1`<Br/>
IronSource Version:`7.1.8`<Br/>

- Support [Test Suite](https://github.com/san-sdk/sample/wiki/Test-Suite)

### 7.1.8.4（11.5-2021）
SAN Version:`3.2.0.5`<Br/>
IronSource Version:`7.1.8`

### 7.1.8.0（9.6-2021）
SAN Version:`1.3.0.+`<Br/>
IronSource Version:`7.1.8`