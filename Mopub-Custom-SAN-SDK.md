# Mopub Mediation Custom SAN SDK

## Step 1.Manage Custom Native Network

> The configuration can be referred to [Add a Custom (Unsupported) Network](https://developers.mopub.com/publishers/ui/networks/#add-a-custom-unsupported-network)

![](https://tva1.sinaimg.cn/large/008i3skNgy1gt6764fxmej31580ivjuj.jpg)

**Note**: Configure **Custom event class** and **Custom event class** data  in the Mopub Service. The **"xxx"** needs to be replaced with SAN's placement id

| AD Type      | Custom event class                   | Custom event class data                                      |
| ------------ | ------------------------------------ | ------------------------------------------------------------ |
| Native       | com.mopub.nativeads.SanNative        | {"placement_id":"xxx"}              |
| Banner320x50 | com.mopub.mobileads.SanBanner        | {"placement_id":"xxx","banner_size":"banner-320x50"}|
| Banner300x250| com.mopub.mobileads.SanBanner        | {"placement_id":"xxx","banner_size":"banner-300x250"} |
| Interstitial | com.mopub.mobileads.SanInterstitial  | {"placement_id":"xxx"}        |
| Rewarded     | com.mopub.mobileads.SanRewardedVideo | {"placement_id":"xxx"}      |



## Step 2.Add the San SDK and Custom SDK

Open your project and update the app module’s build.gradle to have the following repositories and dependencies:

```groovy
repositories {
    // ... other project repositories
    mavenCentral()
}
//...

dependencies {
    // ... other project dependencies
    implementation "com.myadsget:mopub-san:5.17.0.+"// Mopub Custom SAN
}
```

## Step 3.Configure AndroidManifest.xml

Add the AppKey in meta-data in the example below


```xml
<manifest>
    <application>
         <meta-data android:name="com.san.APP_KEY"
             android:value="YOUR_APP_KEY"/>
    </application>
</manifest> 
```
> ***YOUR_APP_ID is a necessary parameter.***

## Step 4.Set Up Ad Renderers for Native Ads

1. Begin with the default `MoPubStaticNativeAdRenderer`, shown below:

```java
 // Some third party SDKs rely on the MoPub renderer as a default renderer.
MoPubStaticNativeAdRenderer moPubStaticNativeAdRenderer = new MoPubStaticNativeAdRenderer(
     new ViewBinder.Builder(R.layout.native_ad_list_item)
         .titleId(R.id.native_title)
         .textId(R.id.native_text)
         .mainImageId(R.id.native_main_image)
         .iconImageId(R.id.native_icon_image)
         .callToActionId(R.id.native_cta)
         .privacyInformationIconImageId(R.id.native_privacy_information_icon_image)
         .build()
 );
```
2. Similarly, create ad renderers for third-party ad networks.

The SanAdRender instance requires the dedicated SanViewBinder for compatibility with SAN’s MediaView:

```java
SanAdRender sanAdRender = new SanAdRender(
    new SanAdRender.SanViewBinder.Builder(R.layout.ad_item_san_layout)
        .mainImageId(R.id.native_main_image)// bind to your `com.san.ads.MediaView` element
        .iconImageId(R.id.native_icon_image)
        .titleId(R.id.native_title)
        .textId(R.id.native_text)
        .callToActionId(R.id.native_button)
        .build());
```

3. Finally, register your ad renderers, as shown below. Your `classThatRegistersAdRenderers` varies depending on which native ad integration you are using. Remember to register your `MoPubStaticNativeAdRenderer` instance last.
```java
// MoPubRecyclerAdapter
MoPubRecyclerAdapter classThatRegistersAdRenderers = new MoPubRecyclerAdapter(...);

// MoPubStreamAdPlacer
MoPubStreamAdPlacer classThatRegistersAdRenderers = new MoPubStreamAdPlacer(...);

// MoPubAdAdapter
MoPubAdAdapter classThatRegistersAdRenderers = new MoPubAdAdapter(...);

// MoPubNative
MoPubNative classThatRegistersAdRenderers = new MoPubNative(...);

classThatRegistersAdRenderers.registerAdRenderer(sanAdRender);
classThatRegistersAdRenderers.registerAdRenderer(staticAdRender);
```

> You can refer to [Integrate Third-Party Ad Networks on Android](https://developers.mopub.com/publishers/mediation/integrate-android/)

## Change Log
### 5.17.0.7（10.28-2021）
SAN Version:`3.1.0.1`<Br/>
Mopub Version:`5.17.0`

### 5.17.0.5(7.20-2021)

