### FacebookAudienceNetwork

If you plan to use the SAN SDK to load and display ads from Facebook via mediation, use this article for integration instructions and information unique to the ad network.

#### Supported Ad Formats

Facebook currently supports the following ad formats.

| SAN Formats    | Facebook Ad Formats |
| -------------- | ------------------- |
| Banner         | Banner              |
| Interstitial   | Interstitial        |
| Rewarded Video | Rewarded Video      |
| Native         | Native              |

#### Add the SAN Mediation SDK

open your project and update the app module’s `build.gradle` to have the following `repositories` and `dependencies`:

```groovy
repositories {
    // ... other project repositories
    mavenCentral()// SAN mediation sdk
}
//...

dependencies {
    // ... other project dependencies
    implementation "com.myadsget:mediation-facebook:6.5.1.+"// SAN mediation sdk
}
```

#### Step 3.Display Native Ads
If you need to use NativeAd, You should use [SANNativeAdRenderer](https://github.com/san-sdk/sample/wiki/SANNativeAdRenderer) , which has been adapted to adpaters' native advertising requirements.

## ChangeLog
### 6.5.1.4（11.26-2021）
SAN Version:`3.3.0.1`<Br/>
Facebook Version:`6.5.1`<Br/>

- Support [Test Suite](https://github.com/san-sdk/sample/wiki/Test-Suite)

### 6.5.1.3（11.5-2021）
SAN Version:`3.2.0.5`<Br/>
Facebook Version:`6.5.1`

### 6.5.1.0（9.6-2021）
SAN Version:`1.3.0.+`<Br/>
Facebook Version:`6.5.1`