### Pangle

If you plan to use the SAN SDK to load and display ads from Pangle via mediation, use this article for integration instructions and information unique to the ad network.

#### Supported Ad Formats

Pangle currently supports the following ad formats.

| SAN Formats    | Pangle Ad Formats |
| -------------- | ------------------- |
| Banner         | Banner              |
| Interstitial   | Interstitial        |
| Rewarded Video | Rewarded Video      |
| Native | Native |

#### Step 1.Add the SAN Mediation SDK

open your project and update the app module’s `build.gradle` to have the following `repositories` and `dependencies`:

```groovy
repositories {
    // ... other project repositories
    mavenCentral()// SAN mediation sdk
    maven { url 'https://artifact.bytedance.com/repository/pangle'}//Pangle
}
//...

dependencies {
    // ... other project dependencies
    implementation "com.myadsget:mediation-pangle:4.5.0.+"// SAN mediation sdk
}
```

#### Step 2.Update Your Android Manifest
Add the Pangle key to meta-data in <application>
```xml
<application
        ...>

        <meta-data
            android:name="com.san.key.Pangle"
            android:value="your Pangle App ID" />
</application>

```

#### Step 3.Display Native Ads
If you need to use NativeAd, You should use [SANNativeAdRenderer](https://github.com/san-sdk/sample/wiki/SANNativeAdRenderer) , which has been adapted to adpaters' native advertising requirements.

#### Step 4.If you use shrinkresource, please add Pangle resource file to your whitelist.
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources xmlns:tools="http://schemas.android.com/tools"
    tools:keep="@layout/tt_*,
    @layout/notification_*,
    @anim/tt_*,
    @drawable/tt_*,
    @string/tt_*,
    @color/tt_*,
    @string/ad*,
    @string/star_*,
    @dimen/tt_*,
    @integer/tt_*,
    @style/tt_*,
    @style/Theme.Dialog.TT_*,
    @style/tt_*,
    @style/quick_*,
    @style/EditTextStyle*"
    @attr/tt_*"/>
```

## ChangeLog
### 4.5.0.0（8.25-2022）
SAN Version:`3.12.6.1`<Br/>
Pangle Version:`4.5.0.6`<Br/>

### 4.1.1.1（11.26-2021）
SAN Version:`3.3.0.1`<Br/>
Pangle Version:`4.1.1.2`<Br/>

- Support [Test Suite](https://github.com/san-sdk/sample/wiki/Test-Suite)

### 4.1.1.0（11.22-2021）
SAN Version:`3.2.0.5`<Br/>
Pangle Version:`4.1.1.2`

### 3.8.1.4（11.5-2021）
SAN Version:`3.2.0.5`<Br/>
Pangle Version:`3.8.1`

### 3.8.1.1（9.6-2021）
SAN Version:`1.3.0.+`<Br/>
Pangle Version:`3.8.1`