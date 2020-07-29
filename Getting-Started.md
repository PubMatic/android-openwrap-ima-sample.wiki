This sample application shows how you can enable OpenWrap header bidding for in-stream video ad in an Android app.

## High-level process overview

<Workflow Image>

![OTT_Workflow](https://user-images.githubusercontent.com/8812283/88787634-cb648300-d1b1-11ea-939a-eec6172dbc79.png)

1. The sample app sends the video ad request to the OpenWrap server.
2. OpenWrap sends the ad call to OpenWrap partners configured by the publisher.
3. OpenWrap returns the winning ad to the application.
4. The application prepares the GAM AdTag URL with winning bid targeting attributes. 
5. IMA SDK makes an Ad request using prepared AdTag URL in step 4.
6. GAM performs an auction between OpenWrap Bid and GAM campaigns. 
7. IMA SDK renders the winning video ad.

## Ad Server configuration for OpenWrap
This step is required so the GAM ad server, based on the actual bid price, can allocate impressions to the winning partner. 
```
Please work with your PubMatic contact to complete this step.
```

## Import the sample application
1. Download source code using this repository. 
2. Open the project in Android Studio and run the application.

Note: You can reuse the [OpenWrap Module](https://github.com/PubMatic/android-openwrap-ima-sample/tree/development/SampleApp/openwrap) in your application from this source code. This module uses the [OpenWrap Video API](https://community.pubmatic.com/display/OP/OpenWrap+for+Video) to fetch video ads from Open wrap server.
(TODO: Update the link with master's repo once this doc is published in github.)

## External dependency

Below are the third party libraries added in OpenWrap module:

### 1. Google Play Services for [Advertising ID](https://developers.google.com/android/reference/com/google/android/gms/ads/identifier/AdvertisingIdClient)
[OpenWrap Module](https://github.com/PubMatic/android-openwrap-ima-sample/tree/development/SampleApp/openwrap) of this application has the below dependency of Google Play Services to get the Advertising Id and LMT state.

i. Added on build.gradle
```Java
dependencies {
    ...
    // For getting advertising ID
    implementation 'com.google.android.gms:play-services-ads:19.2.0'
}
```
ii. Also, required below meta-data in manifest.xml
```Java
<meta-data
    android:name="com.google.android.gms.version"
    android:value="@integer/google_play_services_version" />   
```

### 2. Volley library for networking

```Java
dependencies {
    ...
    implementation 'com.android.volley:volley:1.1.1'
}
```

## Integration steps
The following steps help you to understand how the sample application has been integrated with OpenWrap Video and IMA SDK. 

### Step 1: Getting Bids from OpenWrap
This application uses various classes implemented in [OpenWrap Module](https://github.com/PubMatic/android-openwrap-ima-sample/tree/development/SampleApp/openwrap) which used to fetch the video bids using [OpenWrap Video API](https://community.pubmatic.com/display/OP/OpenWrap+for+Video) and pass the bid targeting to IMA SDK to perform the auction and render the video ad. 

Note: App inventory transparency is very important to the buyers. **You must set the Google Play storeURL of your app before you request an ad.** The Store URL should be the URL where users can download your app from the Play Store. 

The integration in Activity looks like:
```Java
// Inside activity

// Class variables: Point of interaction with OpenWrap. It is responsible to request Ad to OpenWrap and pass on the response to Activity.
private ImaAdsLoader adsLoader;
private POWAdsLoader owAdsLoader;

// Player to render the content video on screen
private PlayerView playerView;
private SimpleExoPlayer player;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    
    // Initialize player view
    playerView = findViewById(R.id.player_view);

    // Update the GAM url with the required values like Ad unit id, ad size
    gamAdsUrl = getGAMAdTagUrl();

    // Initialise OpenWrap Ads Loader
    owAdsLoader = new POWAdsLoader(this);

    // Create OpenWrap request with valid params
    POWAdRequest adRequest = new POWAdRequest(Constants.PUB_ID, Constants.PROFILE_ID,
            Constants.AD_UNIT_ID, AD_SIZE);

    // Set Application details
    // App inventory transparency is very important to the buyers, so you must set the Google Play storeURL of your app before you make an ad request. 
    POWConfiguration configuration = POWConfiguration.getInstance();
    POWApplicationInfo applicationInfo = new POWApplicationInfo(this);
    applicationInfo.setStoreURL("https://play.google.com/store/apps/details?id=com.example.lite&hl=en_IN");
    configuration.setAppInfo(applicationInfo);

    // Set listener to get loader event callbacks
    owAdsLoader.setAdsLoaderListener(this);

    // Load OpenWrap ad
    owAdsLoader.loadAd(adRequest);
}

// Method to get GAM request url for IMA SDK
private String getGAMAdTagUrl() {
       // The GAM ad tag url will be like, "https://pubads.g.doubleclick.net/gampad/live/ads?iu=<GAM_AD_UNIT_ID>"
       // + "&description_url=http://pubmatic.com/&tfcd=0&npa=0&sz=<GAM_AD_SIZE>&gdfp_req=1&output=vast&unviewed_position_start=1&env=vp&impl=s";
    return "<#GAM_Ad_Tag_URL#>";
}
```

Please refer [Supported Parameters](https://github.com/PubMatic/android-openwrap-ima-sample/wiki/Supported-Parameters-and-Testing) to pass user-specific, application-specific parameters, CCPA, GDPR etc. to OpenWrap.

### Step 2: Prepare GAM URL with OW bid targeting
1. Once the OpenWrap bid is received in ```adsLoader.onAdReceived()``` callback method, get the targeting information from POWAdResponse object. 
2. Convert this targeting in the form of JSONObject using method ```response.getTargeting()```
3. Encode the targeting info string using the method ```POWUtil.generateEncodedQueryParams()``` and set as a value to gamAdsUrl query parameter of IMA ad tag URL and pass this newly formed IMA ad tag URL to IMA SDK to request ad.

```Java
@Override
public void onAdReceived(@NonNull POWAdResponse response) {
    JSONObject targetingJson = response.getTargeting();
    if (targetingJson != null) {
        this.gamAdsUrl = this.gamAdsUrl + "&cust_params=" + POWUtil.generateEncodedQueryParams(targetingJson);
    }
    //initialize IMA AdLoader using modified gamAdsUrl
    initializeAdLoader(this.gamAdsUrl);
}

@Override
public void onAdFailed(int errorCode, @Nullable String errorMsg) {
    //initialize IMA AdLoader using gamAdsUrl
    initializeAdLoader(this.gamAdsUrl);
}
```

### Step 3: Requesting GAM Ads
Once GAM AdTagURI is prepared with bids targetting from OW, continue with the [IMA SDK initialization](https://developers.google.com/interactive-media-ads/docs/sdks/android/client-side). For example:

```Java
// Create an AdsLoader with the ad tag url.
adsLoader = new ImaAdsLoader(this.getApplicationContext(), Uri.parse(this.gamAdsUrl));
...
```

## Supported Parameters and Testing
Please refer [Supported Parameters and Testing](https://github.com/PubMatic/android-openwrap-ima-sample/wiki/Supported-Parameters-and-Testing) to pass user-specific, application-specific parameters, CCPA, GDPR etc. to OpenWrap.