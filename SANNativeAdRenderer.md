## Native Ads Use the SANNativeAdRenderer

- Create an XML layout
  The icon view and the media view must use `com.san.ads.MediaView`

```
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/native_outer_view"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:background="@android:color/white">

    <com.san.ads.MediaView
        android:id="@+id/native_icon_image"
        android:layout_width="64dp"
        android:layout_height="64dp"
        android:layout_alignParentStart="true"
        android:layout_alignParentTop="true"
        android:layout_marginStart="10dp"
        android:layout_marginTop="10dp"
        android:background="@null"
        android:contentDescription="@null" />

    <TextView
        android:id="@+id/native_title"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentStart="true"
        android:layout_alignParentTop="true"
        android:layout_marginStart="84dp"
        android:layout_marginTop="32dp"
        android:layout_marginEnd="8dp"
        android:layout_toStartOf="@+id/native_button"
        android:textColor="@android:color/darker_gray"
        android:textStyle="bold" />

    <TextView
        android:id="@+id/native_text"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_below="@+id/native_icon_image"
        android:layout_alignParentStart="true"
        android:layout_marginStart="10dp"
        android:layout_marginTop="10dp"
        android:textColor="@android:color/darker_gray" />

    <com.san.ads.MediaView
        android:id="@+id/native_main_image"
        android:layout_width="match_parent"
        android:layout_height="200dp"
        android:layout_below="@+id/native_text"
        android:layout_alignParentStart="true"
        android:layout_marginLeft="10dp"
        android:layout_marginTop="10dp"
        android:layout_marginRight="10dp"
        android:background="@null"
        android:scaleType="centerCrop" />

    <Button
        android:id="@+id/native_button"
        android:layout_width="120dp"
        android:layout_height="wrap_content"
        android:layout_alignParentEnd="true"
        android:layout_marginTop="15dp"
        android:layout_marginEnd="10dp"
        android:maxLines="1"
        android:ellipsize="end"
        android:background="@drawable/ads_button_bg"
        android:clickable="true"
        android:focusable="true"
        android:textColor="#ffffff"
        android:textStyle="bold" />

    <FrameLayout
        android:id="@+id/ad_choices"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentTop="true"/>

    <ImageView
        android:id="@+id/feed_ad_badge"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:src="@drawable/ad_badge" />

</RelativeLayout>
```

- Use the SANNativeAdRenderer,It ADAPTS to the mediation adapter
> - version >= 3.13.9.1
```
private void renderNativeAdForMediation(SANNativeAd nativeAd) {
        if (mNativeContainer == null)
            return;
        mNativeContainer.removeAllViews();

        SViewBinder builder = new SViewBinder.Builder(R.layout.ad_native_layout_mediation)
                .iconImageId(R.id.native_icon_image)
                .mainImageId(R.id.native_main_image)
                .titleId(R.id.native_title)
                .textId(R.id.native_text)
                .callToActionId(R.id.native_button)
                .build();
        SANNativeAdRenderer adRenderer = new SANNativeAdRenderer(builder);
        View adView = adRenderer.createAdView(this, nativeAd.getNativeAd(), null);
        adRenderer.renderAdView(adView, nativeAd.getNativeAd());
        mNativeContainer.addView(adView);
    }
```
> - version < 3.13.9.1

```
private void renderNativeAdForMediation(SANNativeAd nativeAd) {
        if (mNativeContainer == null)
            return;

        SANNativeAdRenderer.SViewBinder builder = new SANNativeAdRenderer.SViewBinder.Builder(R.layout.ad_native_layout_mediation)
                .iconImageId(R.id.native_icon_image)
                .mainImageId(R.id.native_main_image)
                .titleId(R.id.native_title)
                .textId(R.id.native_text)
                .callToActionId(R.id.native_button)
                .build();
        SANNativeAdRenderer adRenderer = new SANNativeAdRenderer(builder);
        View adView = adRenderer.createAdView(this, nativeAd, null);
        adRenderer.renderAdView(adView, nativeAd);
        mNativeContainer.removeAllViews();
        mNativeContainer.addView(adView);
}
```