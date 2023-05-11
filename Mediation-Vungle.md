### Vungle

If you plan to use the SAN SDK to load and display ads from Vungle via mediation, use this article for integration instructions and information unique to the ad network.

#### Supported Ad Formats

Vungle currently supports the following ad formats.

| SAN Formats    | Vungle Ad Formats |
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
    implementation "com.myadsget:mediation-vungle:6.10.2.+"// SAN mediation sdk
}
```

#### Step 2.Update Your Android Manifest
Add the Vungle key to meta-data in <application>
```xml
<application
        ...>

        <meta-data
            android:name="com.san.key.Vungle"
            android:value="your Vungle AppID" />
</application>

```

## ChangeLog
### 6.12.0.1(5.11-2023)
SAN Version:`3.13.9.12`<Br/>
Vungle Version:`6.12.0`


### 6.12.0.0(9.15-2022)
SAN Version:`3.12.6.1`<Br/>
Vungle Version:`6.12.0`

### 6.10.2.1（11.26-2021）
SAN Version:`3.3.0.1`<Br/>
Vungle Version:`6.10.2`<Br/>

- Support [Test Suite](https://github.com/san-sdk/sample/wiki/Test-Suite)

### 6.10.2.0（11.22-2021）
SAN Version:`3.2.0.5`<Br/>
Vungle Version:`6.10.2`

### 6.10.1.3（11.5-2021）
SAN Version:`3.2.0.5`<Br/>
Vungle Version:`6.10.1`

### 6.10.1.0（9.6-2021）
SAN Version:`1.3.0.+`<Br/>
Vungle Version:`6.10.1`

