Banner ads usually appear at the top or bottom of your app’s screen.

##  Prerequisites

Before integrating banner ads in your app:

1. Already has a **PlacementId** using the format `Banner`.
2. Follow our steps to [Integrate the SAN SDK](https://github.com/san-sdk/sample/wiki/Integrate-the-SAN-SDK) into your project.
3. Integrated the SAN Ad SDK

### Loading Banner Ads in Your App

#### Step 1. Load an Ad Into the Banner Slot

Next, declare an instance variable for your `SANBanner`：

```java
private SANBanner banner;
```

Set your `SANBanner` placementId, then call `load()` to fetch and load the ad:

```java
banner = new SANBanner(context, placementId);
banner.setAdSize(AdSize.BANNER);
banner.setAdLoadListener(new IAdListener.AdLoadListener() {
    @Override
    public void onAdLoaded(SANAd adWrapper) {
        //the banner has successfully retrieved an ad.
    }

    @Override
    public void onAdLoadError(AdError adError) {
        //the banner has failed to retrieve an ad.
    }
});
banner.setAdActionListener(new IAdListener.AdActionListener() {
    @Override
    public void onAdImpressionError(AdError error) {

    }

    @Override
    public void onAdImpression() {
        //the banner has showed
    }

    @Override
    public void onAdClicked() {
        //the user has tapped on the banner.
    }

    @Override
    public void onAdCompleted() {

    }

    @Override
    public void onAdClosed(boolean hasRewarded) {

    }
});
banner.load();
```

#### Step 2. Show Banner Ad

You can get the banner view and add it to your container view by using the getAdView method, when the onAdLoaded method is called

```java
banner.getAdView();
```



