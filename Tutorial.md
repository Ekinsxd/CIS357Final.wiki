# Overview

In this Android programming tutorial, we will be implementing Google Mobile Ads in a Unity game project and then importing it into Android Studio. Implementing ads is a way to monetize an app. We will be implementing two types of ads in this tutorial: a banner ad in the gameplay screen (shown in the first image below) and an interstitial ad when the player loses the game (the second image below). These ads can be applied in any app, not just in a game, but in this tutorial we will be implementing the ads in a typical mobile game that you may have seen before in an advertisement.


![image](https://user-images.githubusercontent.com/97295936/230186690-f0b22c29-1280-4e8f-8bd4-224ae9d8bf4a.png)

![image](https://user-images.githubusercontent.com/97295936/230186740-433bbbab-12a4-42c7-a18b-306ab0281809.png)

# Getting Started
Through this tutorial, Unity, Android Studio, and the Mobile Ads Unity plugin are required. For Unity the version must be higher than 2019. Unity is where we will be implementing ads in our game and building for Android. Android Studio is used to also build the app and run it in an emulator. In this tutorial, we used the latest long-term support at the time of this tutorial (2021.3.19f1). When deploying to Android, the Target Android API level must be level 16 or higher and Google Play Services must be 18.1.0 or higher. It’s also recommended to [create an AdMob account](https://support.google.com/admob/answer/2784575) and [register the Android app](https://support.google.com/admob/answer/2773509). Registering the Android App is important to obtain the App ID. Clicking on the two previous links will provide you steps on how to complete this process, so we won’t be explaining them in this tutorial. 

## Unity Installation
To install Unity, we will need to install Unity Hub first. The link to install Unity Hub is https://unity.com/download. After the installation is completed, open Unity Hub, select Installs on the left side, select Install Editor in the upper right corner, and select a version of Unity (an LTS version is recommended).

Next, we want to install the module to build an Android app. To do this, we will first create or open any project, and go the the **File** settings and select the **Build Settings**.

![image](https://user-images.githubusercontent.com/97295936/230378616-92e2ffd2-fa1d-462a-9e35-5fc68eaec049.png)


From there click on **Android** under the platform section and click on **Install with Unity Hub**
![image](https://user-images.githubusercontent.com/97295936/230378751-858bc9c1-8e34-44d2-bd6b-40b86c1f4721.png)

Make sure **Android Build Support** is select and hit **Continue**

![image](https://user-images.githubusercontent.com/97295936/230378867-f3da7c60-fc90-4f9f-8606-70c493295b46.png)

## Android Installation
To install Android Studio, go to this website: https://developer.android.com/studio and install the latest version of Android Studio. If you don’t own an Android device, you’ll want to configure an emulator to test the app. Make sure that when configuring the emulator the API is higher than 16.

## Mobile Ads SDK Installation
The last part of the installation is to install the Mobile Ads Unity plugin which can be found at: https://github.com/googleads/googleads-mobile-unity/releases/tag/v8.0.0. We recommend downloading the GoogleMobileAds-v8.0.0.unitypackage (at the time of this writing).

Before going into the main step-by-step instructions on implementing Google Ads, we recommend that you create a complete game before proceeding. 

Once you have met the requirements, you are ready to begin!

# Instructions

## Initial Set Up
First we need to import the SDK. First open your Unity project, then on the top toolbar select Assets, Import Package, Custom Package and locate the Mobile Ads SDK that you just installed.

![image](https://user-images.githubusercontent.com/97295936/230188826-b9e7d3b6-b662-4f93-b715-9ed28293005d.png)


Select all the files and click Import on the bottom right corner.

![image](https://user-images.githubusercontent.com/97295936/230188948-a535fdc9-6622-4cf5-82f7-3346d0605c57.png)


After that we need to set the AdMob app ID by going to the toolbar and selecting Assets, Google Mobile Ads, Settings and paste in our App ID (from registering our app).

![image](https://user-images.githubusercontent.com/97295936/230189067-481f4c71-44e4-419a-b2b9-f6d19d7af68d.png)

![image](https://user-images.githubusercontent.com/97295936/230189196-b16a68b1-753b-43da-a7d8-13379693c4f1.png)

To find our App ID, go to [https://apps.admob.com](https://apps.admob.com/?utm_source=internal&utm_medium=et&utm_campaign=helpcentrecontextualopt&utm_term=http://goo.gl/6Xkfcf&subid=ww-ww-et-amhelpv4) and then select Apps on the right and select View All Apps. There a table should appear and copy the App ID.

![image](https://user-images.githubusercontent.com/97295936/230189346-c5af984b-ba53-4bfa-9333-a3b81947da4c.png)

![image](https://user-images.githubusercontent.com/97295936/230189477-c9b4f203-94c1-462e-a46b-e7e68fc35de5.png)

After that we need to initialize the Mobile Ads SDK by the ```MobileAds.Initialize()``` method. This should be done once. A way to implement this is to first create a GameObject preferably an empty object and give it a script that will contain the ```MobileAds.Initalize()``` method. This is done by:

Right clicking in the Hierarchy Panel and selecting **Create Empty**

![image](https://user-images.githubusercontent.com/97295936/230189733-4f654cd9-02bf-4ae7-8f67-d639064d8db0.png)

Navigating to the Inspector Panel on the right and click **Add Component** and create a new script

![image](https://user-images.githubusercontent.com/97295936/230189933-f6d68103-88cb-4740-83e4-218ecf2a2345.png)

Opening the script by clicking on the script name. Visual Studio will open this script unless you have modified the IDE to be different.

importing the SDK with ```using GoogleMobileAds.Api;``` and call ```MobileAds.Initialize()``` method in ```public void Start()```. The Script should contain something like:

```
//OTHER IMPORTS
using GoogleMobileAds.Api;

public class SCRIPTNAME: MonoBehavior
{
   public void Start()
   {
      MobileAds.Initialize((InitializationStatus initStatus) =>{ });
   }

}

```

After that, you are ready to create Ads. The next section will show you how to implement banner and interstitial test ads. Implementing test ads are important so you don’t charge Google advertisers which may risk your account being flagged for invalid activity.

## Banner Ad Implementation

When creating a banner ad, we first want to decide where to place the banner ad. In our case, we will be creating a banner ad on the bottom of the screen on the main gameplay scene. To create the banner ad we need a GameObject to hold the script that deals with the banner ads. The process of displaying a banner is creating, loading, and then destroying the banner. So to do this we will:

Right-click in the Hierarchy Panel and Create Empty. We will call this GameObject _Banner Ad_.

![image](https://user-images.githubusercontent.com/97295936/230190444-68bfeba1-dd4d-4115-a28d-7857e928b73f.png)

Click **Add Component** on the Inspector panel to add a script called BannerAd. The end result should look like this

![image](https://user-images.githubusercontent.com/97295936/230190750-1eee5937-fb85-409c-9213-4dae8bc334ff.png)

In the script we need to import the Google Ads SDK and check whether we are serving test ads. We also need a variable that references our banner ad, and three methods to create, load, and destroy the banner ad. It’s important to destroy the banner ad to free up memory, failure to do so will result in memory leaks.

Importing the Google Ads SDK is straightforward. On the top include:

```using GoogleMobileAds.Api;```

To check whether we are serving test ads, The code below needs to be implemented in the body of our class. The variable ```_adUnitId``` is the AdMob ad unit ID which the banner ad will display.
```
#if UNITY_ANDROID
  private string _adUnitId = "ca-app-pub-3940256099942544/6300978111";
#elif UNITY_IPHONE
  private string _adUnitId = "ca-app-pub-3940256099942544/2934735716";
#else
  private string _adUnitId = "unused";
#endif
```

For a variable that references our banner ad, the type needs to be of ```BannerView```. We will call this variable ```_bannerView```. We will implement this variable in the class as an instance variable. The code to implement this show look like:

```static BannerView _bannerView;```

For the banner creation method, we will go ahead and destroy it before calling a constructor to create a new banner. Our method to create a banner will be called ```CreateBannerView()```. The constructor takes in three parameters, the AdMob ad unit ID, the size of the ad, and the position where the ad should be displayed. We will set our ad size to be the standard banner size (320 x 50) at the bottom of the screen. Below is what the method should look like to create the banner ad.
```
public void CreateBannerView()
{
   DestoryAd();
   _bannerView = new BannerView(_adUnitId, Ad.sizeBanner, AdPosition.Bottom);
}
```

Notice that there is an error with ```DestoryAd()```. We will need to implement it, which is pretty straightforward. We just need to destroy whatever ```_bannerView``` is holding and set it to null if the ```_bannerView``` isn't null already. We should check if it is null before destroying it to make sure the variable references a ```BannerView```. Below is what the method should look like. We defined the method as static to easily destroy the ad if we have another script that leaves the scene.

```
public void static DestroyAd()
{
   if(_bannerView != null)
   {
      _bannerView.Destroy();
      _bannerView = null;
   }
}
```

The last method we need to implement is loading the ad. We will need to create the ad if ```_bannerView``` is null with our ```CreateBannerView()``` method, create an ad request and then load the ad request to the banner. The method should look like this

```
public void LoadAd()
    {
        if (_bannerView == null){CreateBannerView();}

        var adRequest = new AdRequest.Builder()
            .AddKeyword("unity-admob-sample")
            .Build();

        _bannerView.LoadAd(adRequest);
    }
```

The ```.AddKeyword()``` adds a keyword for targeting purposes.

The last few things we will need to do is call the ```LoadAd()``` method in the ```Start()``` method and call the ```DestroyAd()``` when we are changing scenes.
```
public void Start()
{
   LoadAd();
}
```

## Interstitial Ad Implementation
The process of Implementing the test interstitial ads is very similar to implementing the test banner ads. It requires importing the Google Ads SDK, checking whether we are serving test ads, implementing a few methods, and having a variable that references our banner ad.  We will be implementing the interstitial ads when the player loses the game which is a common and recommended way to implement interstitial ads. In this tutorial, we will be implementing the ad in the script that loads the game over screen.

Importing the Google Ads SDK is straightforward. On the top include:

```using GoogleMobileAds.Api;```

To check whether we are serving test ads, The code below needs to be implemented in the body of our class. The variable ```_adUnitId``` is the AdMob ad unit ID that the banner ad will display.
```
#if UNITY_ANDROID
  private string _adUnitId = "ca-app-pub-3940256099942544/6300978111";
#elif UNITY_IPHONE
  private string _adUnitId = "ca-app-pub-3940256099942544/2934735716";
#else
  private string _adUnitId = "unused";
#endif
```

For a variable that references our ad, the type needs to be of ```InterstitialAd```. We will call this variable ```interstitialAd```. We will implement this variable in the class as an instance variable. The code to implement this show looks like this:

```InterstitialAd interstitialAd;```

The first method that we need to implement is one that loads the ad; we will call this method ```LoadInterstitialAd()```. The method should destroy the ad, then it should create a request to load the ad, then send a request to load the ad. The method to send the request to load the ad requires the ad unit ID, an ad request, and a handler when the ad succeeds or fails to load. The handler should have a parameter for the loaded interstitial ad. In the handler we only want to set the interstitial ad variable only if there is not an error and the parameter is not null. Below is what the code should look like.

```
public void LoadInterstitialAd()
{
   if(interstitialAd != null){DestroyAd();}

   var adRequest = new AdRequest.Builder()
                   .AddKeyword("unity-admob-sample")
                   .Build();


   InterstitialAd.Load(_adUnitId, adRequest,
           	 (InterstitialAd ad, LoadAdError error) =>
            {
                if (error != null || ad == null)
                {
                    Debug.LogError("interstitial ad failed to load an ad " +
                                   "with error : " + error);
                    return;
                }

                Debug.Log("Interstitial ad loaded with response : "
                          + ad.GetResponseInfo());

                interstitialAd = ad;
            });

}
```

Like before in the banner ad, we need to define the method ```DestroyAd()```. Which again is straightforward. We need to use the ```Destroy()``` method on the interstitial ad variable and set the variable to null. However, we should do this if the interstitialAd is not null. Below is what the method should look like.

```
public void DestroyAd()
{
   if(interstitialAd != null)
   {
      interstitialAd.Destroy();
      interstitialAd = null;
   }
}
```
The next method that needs to be defined is one that shows the Ad. We will call this method ```ShowAd()```. We only need to call the ```Show()``` method when the ```interstitialAd``` variable is not null and can be shown. To check whether the ad is ready to be shown we use the method ```CanShowAd()```. Below is what the method should look like.

```
public void ShowAd()
{
   if (interstitialAd != null && interstitialAd.CanShowAd()){interstitialAd.Show();}
}
```

Next, we need to define a way to preload the next interstitial ad. Interstitial ads are a one-time use object, so we need to create another object to request another interstitial ad. To do this, we will need a method that takes in an ```InterstitialAd``` for a parameter. We will call this method ```RegisterReloadHandler()``` The parameter is needed to hook up events to it. We should create a new interstitial ad when the user closes the ad screen using the ```OnAdFullScreenContentClosed``` event or when the ad fails to open using the ```OnAdFullScreenContentFailed``` event. Below is what the code should look like.

```
private void RegisterReloadHandler(InterstitialAd ad)
{

    ad.OnAdFullScreenContentClosed += ()
    {
        Debug.Log("Interstitial Ad full screen content closed.");
        LoadInterstitialAd();
    };

    ad.OnAdFullScreenContentFailed += (AdError error) =>
    {
        Debug.LogError("Interstitial ad failed to open full screen content " +
                       "with error : " + error);
        LoadInterstitialAd();
    };
}
```

The last thing to do is to use the created methods in the methods that load the game over screen or load a different scene. In the ```GoToMainMenu()``` method (which loads a different scene) we will only call the ```DestroyAd()``` method. In the method that loads the game over scene, we want to call ```LoadInterstitialAd()```,```ShowAd()```, and ```RegisterReloadHandler(interstitialAd)``` before displaying the game over scene. Below is an example.

```
public void GoToMainMenu()
{
   Time.timeScale = 1f;
   DestroyAd();
   BannerAd.DestroyAd();
   SceneManager.LoadScene("Start Screen");
}
public void LoadGameOver()
{
   this.LoadInterstitialAd();
   this.ShowAd();
   this.RegisterReloadHandler(interstitialAd);

   gameOverMenu.SetActive(true);
   Time.timeScale = 0f;
   isPaused = true;
 }

```

# Conclusion
Throughout this tutorial you learned how to implement banner and interstitial ads using the Google Ads SDK for Unity. It required installing Unity, Android Studio and the Google Ads SDK with Unity and the SDK being the main focus as Android Studio was only used for building the app. Although we implemented it in a simple game in Unity, their implementation of these ads can apply to any app.

For more customization of the ads such as actions to do after clicking on an ad, see the “See Also” section below.

We wish you luck in your monetization endeavors.

# See Also
https://developers.google.com/admob/unity/quick-start

https://developers.google.com/admob/unity/banner

https://developers.google.com/admob/unity/interstitial

https://www.youtube.com/watch?v=tfzwyNS1LUY

https://developers.google.com/android/reference/com/google/android/gms/ads/AdRequest.Builder#addKeyword(java.lang.String)





