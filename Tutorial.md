# Overview

In this Android programming tutorial, we will be implementing Google Mobile Ads in a Unity game project and then importing it into Android Studio. Implementing ads is a way to monetize an app. We will be implementing two types of ads in this tutorial: a banner ad in the gameplay screen (shown in the first image below) and an interstitial ad when the player loses the game (the second image below). These ads can be applied in any app, not just in a game, but in this tutorial we will be implementing the ads in a typical mobile game that you may have seen before in an advertisement.


![image](https://user-images.githubusercontent.com/97295936/230186690-f0b22c29-1280-4e8f-8bd4-224ae9d8bf4a.png)

![image](https://user-images.githubusercontent.com/97295936/230186740-433bbbab-12a4-42c7-a18b-306ab0281809.png)

# Getting Started
Through this tutorial, Unity, Android Studio, and the Mobile Ads Unity plugin are required. For Unity the version must be higher than 2019. Unity is where we will be implementing ads in our game and building for Android. Android Studio is used to also build the app and run it in an emulator. In this tutorial, we used the latest long-term support at the time of this tutorial (2021.3.19f1). When deploying to Android, the Target Android API level must be level 16 or higher and Google Play Services must be 18.1.0 or higher. It’s also recommended to [create an AdMob account](https://support.google.com/admob/answer/2784575) and [register the Android app](https://support.google.com/admob/answer/2773509). Registering the Android App is important to obtain the App ID. Clicking on the two previous links will provide you steps on how to complete this process, so we won’t be explaining them in this tutorial.

## Unity Installation
To install Unity, we will need to install Unity Hub first. The link to install Unity Hub is https://unity.com/download. After the installation is completed, open Unity Hub, select Installs on the left side, select Install Editor in the upper right corner, and select a version of Unity (an LTS version is recommended).

When the version is installed, click the settings Icon and select **Add modules**
![image](https://user-images.githubusercontent.com/97295936/230463148-cb0e98c9-4f6e-44ac-949e-181a3ee13780.png)

![image](https://user-images.githubusercontent.com/97295936/230463260-33c49bc8-e231-4aea-9a2b-7d0fb061421d.png)

Make sure **Android Build Support** is selected and hit **Continue**

![image](https://user-images.githubusercontent.com/97295936/230378867-f3da7c60-fc90-4f9f-8606-70c493295b46.png)

## Mobile Ads SDK Installation
The last part of the installation is to install the Mobile Ads Unity plugin which can be found at: https://github.com/googleads/googleads-mobile-unity/releases/tag/v8.0.0. We recommend downloading the GoogleMobileAds-v8.0.0.unitypackage (at the time of this writing).

# Instructions

## Game Set up
Let's first create the project by going to the **Projects** on the left and clicking on **New Project**.

![image](https://user-images.githubusercontent.com/97295936/230463658-86b71564-1a7f-4913-bead-4bd1834b1ee8.png)

In the search bar type "Mobile" and select the **3D Mobile**. Give the Project and name and a place to store the project before hitting **Create project** button.

![image](https://user-images.githubusercontent.com/97295936/230464268-06cefca1-dba8-45b6-b6c4-dfd4377437ca.png)

After that double-click on the project, and you are ready to start creating the game.

### Start Scene
Let's first start by renaming the current scene we are at. To do this go to the Project panel and select the **Assets** folder. Locate the scene name that is displayed in the hierarchy and rename it to _Start Screen_. If a pop-up appears to reload the scene, hit **OK**. The Hierarchy panel should look like this after.
![image](https://user-images.githubusercontent.com/97295936/230466899-b5f08ee9-b51e-453f-ac5f-7655350f9560.png)

#### Creating Start Scene UI
Next, we will create a canvas for the UI. We do this by right-clicking on the Hierarchy panel and selecting **UI > Canvas** 
![image](https://user-images.githubusercontent.com/97295936/230467683-f727dec6-a443-4214-beaf-342950bbc2fb.png)

On the Inspector panel on the right select the **UI Scale Mode** to **Scale With Screen Size**

![image](https://user-images.githubusercontent.com/97295936/230469589-b71e7f00-638e-49d5-b515-5a7ceb52e39d.png)

Next right-click on the Canvas and go to **UI > Panel** to create a background. We will rename this panel to **Background** for readability. We will also go to the right and change the background color to Black in the Inspector panel; however, you are free to change the background as you wish.

![image](https://user-images.githubusercontent.com/97295936/230469033-87f4728f-71a2-48aa-84e8-34b7073211be.png)

Next, we will add the game title and the play button.

Let's first create the game title by right-clicking on **Background** in the Hierarchy Panel and selecting **UI > Text - TextMeshPro**. To stylize the text, go to the Inspector panel and change what you wish. We will be changing the font size to 48, and coloring the text red. We will also be moving the text up by clicking on the text in the Scene view and moving it slightly upwards.

To see what the screen will look like, Select the **Game** and select **Simulator** on the first drop-down on the left.

![image](https://user-images.githubusercontent.com/97295936/230471799-b3ee82b7-c22e-4573-88a5-27c1ede378e8.png)

After that, you are able to see what the UI looks like on a certain device. You can change the device by selecting the phone of your choice on the second drop-down. Here is what our screen looks like so far on the Google Pixel 5.

![image](https://user-images.githubusercontent.com/97295936/230472310-293a70db-1b3f-48ce-95d6-5ab28514a08c.png)

Now for the play button, right-click on the **Background** and go to **UI > Button - TextMeshPro**. Style the button on the Inspector panel on the right. To change the button text, select the game object **Text (TMP)** that is nested under the button and change the text input in the Inspector panel. We've also renamed the button to **Play Button**.

![image](https://user-images.githubusercontent.com/97295936/230474095-bb6a5886-ce53-470b-bc1c-110efe52d933.png)

![image](https://user-images.githubusercontent.com/97295936/230474159-9a24ed54-13df-41b5-9434-dd950d3b8393.png)

We resized the button by selecting the button in the View scene and selecting the rect tool.

![image](https://user-images.githubusercontent.com/97295936/230474398-ecbbfaa5-10e8-4cde-b343-c17c746340f9.png)

#### Start Scene UI functionality

Now that we have the UI displayed, let's add some functionality to it by clicking on the **Canvas** in the hierarchy and clicking **Add Component** in the Inspector panel on the right. Here let's type in the name of the script (we called it **UIMainMenuController**) and click **New Script** and hit **Create and Add**.

![image](https://user-images.githubusercontent.com/97295936/230476804-de9e10d5-3a2d-4272-ba8f-093cdaa170de.png)

In the script, we can remove all the class methods and just create one method called ```StartGame()```. Before writing the method body, we need to import the scene manager in our script by having ```using UnityEngine.SceneManagement;``` on the top of the script.

After that we can call ```SceneManger.LoadGame("game");``` in the ```StartGame()``` function. ```"game"``` is what we will name our scene. You are free to change it but make sure that when you create a new scene you name the scene accordingly.

Below is what the script should look like.

```
...
using UnityEngine.SceneMangement;

public class UIMainMenuController: MonoBehavior
{
   public void StartGame(){ SceneManager.LoadScene("game");}
}

```
The last thing we need to do is to hook it up to our button. We will need to click on the button in the Hierarchy panel and on the Inspector panel, scroll down until you see **OnClick** property.

![image](https://user-images.githubusercontent.com/97295936/230479718-9adcd71b-3bac-4497-a2ce-209756ebe195.png)

From there click the **+** and select the circle icon and find the **Canvas** game object.

![image](https://user-images.githubusercontent.com/97295936/230480602-f7197f23-9c36-4ec2-88dd-40eda072919f.png)

Next click on the right drop-down and find the method ```StartGame()``` (or what you named it to).

![image](https://user-images.githubusercontent.com/97295936/230480976-4872039c-c142-418a-81a9-612a58e01378.png)

Next we will be implementing the game scene.

### Game Scene

Let's first create a new scene by right-clicking on the Project panel and going to **Create > Scene**. Be sure to rename the scene appropriately. In this case our scene is called **game**.

![image](https://user-images.githubusercontent.com/97295936/230481693-aad78c26-306a-4ebd-8373-58b02990d6c2.png)

Let's save the current scene before changing it to the game scene by going to **File > Save**. 

![image](https://user-images.githubusercontent.com/97295936/230637384-33cd6093-7ac3-4295-85b5-08665f73c6c7.png)

Double-click on the new scene in the Project panel to change scenes.

Let's first change the background by clicking on the camera in the Hierarchy and then go to the drop-down next to **Clear Flags** and select **Solid Color**. We will then click on the input next to the background and set it to black.

![image](https://user-images.githubusercontent.com/97295936/230637193-9facd0f1-a636-4435-b040-15f61e8291a8.png)

#### Game Scene UI

Like before let's create a canvas by right-clicking anywhere in the Hierarchy panel and navigate to **UI > Canvas**. Let's also set the **UI Scale Mode** to **Scale with Screen Size** in the Properties Panel.

![image](https://user-images.githubusercontent.com/97295936/230630675-6c69fbf3-9dae-4945-8727-751f529fb55b.png)

In this canvas, we will be creating text to keep track of the score and a settings button that when clicked, pauses the game and allows the user to resume the game or return to the Start Screen.

Let's first create the Score label by right-clicking the **Canvas** in the Hierarchy panel and going to **UI > Text - TextMeshPro**. For readability, we'll name the text **ScoreLabel**, change the text to white with a font size of 48 in the Inspector panel, and set the alignment to **middle**.

![image](https://user-images.githubusercontent.com/97295936/230636372-be000a75-1773-4a46-8939-8b73145b6c6c.png)
 
Now we will be moving the text slightly below the top left corner of the screen. Let's first anchor the text by clicking the square on under the **Rect Transform** property.

![image](https://user-images.githubusercontent.com/97295936/230632214-4020d90c-c632-4d8a-ad2a-acc06b7ae7bd.png)

From here we will **Alt + Click** the Top Left option.

![image](https://user-images.githubusercontent.com/97295936/230632350-7145a9b0-2a24-48f1-9def-8aa303ec3874.png)

We'll then click on the text in the View and move it slightly downwards. It should look something like this.

![image](https://user-images.githubusercontent.com/97295936/230632711-0bcc84b0-788c-486d-bdc8-797f317b87b7.png)

Next, it's time for the button.

Again, let's right-click on **Canvas** and go to **UI > Button - TextMeshPro**. We'll name this button **Pause Button**. We will then change its anchor point by clicking on the square in the **Rect Transform** and **Alt+Click** the Top Right option.

![image](https://user-images.githubusercontent.com/97295936/230635900-e0c77a52-f6ac-496c-a89d-a94f2e7dde83.png)

Let's delete its child (**Text (TMP)**) and add an image instead by right-clicking the button and going to **UI > Image**. We will then select the image in the Hierarchy, go to the Inspector panel, and make it stretch to fit the entire space by clicking on the square in the **Rect Transform** and selecting the square in the bottom right corner.

![image](https://user-images.githubusercontent.com/97295936/230634126-991285cd-5a4b-44dd-bf1b-189844b22a5c.png)

Before we add the image to the button we need to make sure the texture is a sprite. To do this find and select the image in the Project panel, and change the **Texture Type** to **Sprite (2D & UI)** in the Inspector panel.

![image](https://user-images.githubusercontent.com/97295936/230634971-c263a170-54e0-40a4-9028-82f0322a5b7c.png)

After that, we click on the image game object in the Hierarchy panel and drag the image to the **Source Image** property.

![image](https://user-images.githubusercontent.com/97295936/230635488-edcde0a6-1e40-4741-8a83-ae37d6297712.png)

Let's click on the button in the View to move it slightly downwards. We'll also resize the button to 83x83 by modifying the width and height in the Inspector panel.

![image](https://user-images.githubusercontent.com/97295936/230636691-a0a119d1-f9ad-4479-a9c5-4c76cea3e0b5.png)

Now we will be creating the UI for the Pause and Game Over screen. We'll implement it in this scene.

Let's first right-click on the camera and create another canvas. We are creating a canvas under the camera so that the backdrop doesn't clip any of the game objects that the player can see. Make sure the created canvas **Scales with UI**.

Next, create a panel by right-clicking on our new canvas and go to **UI > Panel**. Select the created panel and rename this to **Pause Menu**. We will also set the background of the panel to white with some transparency. Make sure the Panel stretches to cover the entire canvas.

![image](https://user-images.githubusercontent.com/97295936/230639142-85ffbea5-609a-47ae-ab41-63610e8c76f0.png)

Next, we will create another panel called **White Background** that is white but completely opaque. We'll set the stretch to **middle stretch** with 200 from the left and right. We'll also set the height to around 585.

![image](https://user-images.githubusercontent.com/97295936/230639653-f6768d04-e2aa-4c52-8e95-f267d3f7d3b6.png)

From there we will create a text label, call it **Settings Label**, set the text to **Settings**, change text color to black, increase the font to 36, and set the **Anchor Presets** to **Top Center** by **Alt+Click** Top Center.

![image](https://user-images.githubusercontent.com/97295936/230640556-179339be-76ca-48d9-a297-87dc397b0f3b.png)

We'll add a button and set the **Anchor Point** to **Stretch Middle** with 20 on the left and right size, and a height of 80. We'll call this button **Resume Button** and set its child **Text (TMP)** to "Resume". We will then move the button slightly upwards by clicking on the button on the View.

We'll clone this button by clicking the button on the Hierarchy and pressing **Ctrl+D**. We'll then select the duplicate and move it slightly downwards and change the name to **Main Menu Button** and the text label to "Main Menu". Below is the end result.

![image](https://user-images.githubusercontent.com/97295936/230645370-aa11de04-9fbf-4bda-abc4-a469198289f2.png)

The last thing is creating the game over screen. We can easily do this by duplicating the **Pause Menu** object with **Ctrl + D**.

To avoid seeing the Pause Menu, we can deactivate it in the Inspector panel by unchecking the top checkbox.

![image](https://user-images.githubusercontent.com/97295936/230644603-b32f7015-4e5d-432b-99aa-09b4c634ff0d.png)

Now rename the duplicate to **Game Over Overlay** and change the text from "Settings" to "Game Over!" and the button text from "Resume" to "Retry". You also might want to rename the changed game objects. We will then change the backdrop to red. Below is the end result.

![image](https://user-images.githubusercontent.com/97295936/230645278-e6bc1973-bd3a-4add-bb70-1f464a0ef2d0.png)

#### Game Scene UI Functionality

To make the buttons work, we first need to have a script and store it in a game object. Let's first create an empty object by right-clicking the hierarchy and go to **Create Empty**. Let's call this object **Menu Manager.** Now select the game object and add a script by going to the Inspector panel and **Add Component**. We will create a script called **MenuFunction** by typing it in the search bar and pressing **Create and Add**.

The first thing we need to do is to import ```UnityEngine.SceneManager```. The next thing we need to do is get a reference to the **Pause Menu** and **Game Over Overlay** game objects. To do this we need to create field variables of ```GameObject``` and that has the property ```[SerializeField]```. Below is an example. Another field variable that we might need is one that let other scripts know that the game is paused.

```
[SerializeField] GameObject pauseMenu;
[SerializeField] GameObject gameOverMenu;
public static bool isPaused = false;
```

After that, we will create the methods ```PauseGame()```, ```RestartGame()```, ```GoToMainMenu()```, ```ResumeGame()```, and ```LoadGameOver()```.

For the ```PauseGame()``` method we need to show the pause menu, let other scripts know the game is paused, and pause the game. To do this we set the pause menu object to true, set the timescale to 0 and set the variable to true. Below is what the method should look like.

```
public void PauseGame()
{
   pauseMenu.SetActive(true);
   Time.timeScale = 0f;
   isPaused = true;
}
```

The ```ResumeGame()``` method is the opposite of ```PauseGame()```, so we just need to undo the changes. Below is what the method should look like.

```
public void ResumeGame()
{
   pauseMenu.SetActive(false);
   Time.timeScale = 1f;
   isPaused = false;
}
```

For the ```GoToMainMenu()``` method, we want to unpause the game, and then load then navigate to the main menu/start screen. Below is what the method should look like. Make sure the augment of ```LoadScene()``` references to the start scene.

```
public void GoToMainMenu()
{
   Time.timeScale = 1f;
   isPaused = false;
   SceneManager.LoadScene("Start Screen");
}
```

For the ```LoadGameOver()``` method we need to display the game over menu, and pause the game. Below is what the function should look like.

```
public void LoadGameOver()
{
   gameOverMenu.SetActive(true);
   Time.timeScale = 0f;
   isPaused = true;
}
```

For the ```RestartGame()``` method we should resume the game, and reload the scene again. Below is what the function should look like.

```
public void RestartGame()
{
   Time.timeScale = 1f;
   isPaused = false;
   SceneManager.LoadScene("game");
}
```

Now it's time to link the methods to the buttons. To do this we just select the buttons in the Hierarchy Panel, and on the **On Click()**, we press the **+**, find the **Menu Manager** game object and select the appropriate method in the drop-down.

![image](https://user-images.githubusercontent.com/97295936/230726911-b6af167f-12cc-4369-a1a9-eca51cfbb862.png)

![image](https://user-images.githubusercontent.com/97295936/230726932-e5c163a0-e4b8-4b3b-9ed9-f1d246b6070c.png)

![image](https://user-images.githubusercontent.com/97295936/230726944-621e8961-c873-4fdf-b026-787c4d4fb5f2.png)

![image](https://user-images.githubusercontent.com/97295936/230726957-24289492-23c0-4fee-8004-2429c615edc7.png)

Next, we need to set the **Game Over Overlay** and **Pause Menu** to non-active so they don't show up when the scene starts. We do this by checking the first checkmark.

![image](https://user-images.githubusercontent.com/97295936/230727011-5423c960-f282-4a0e-88b2-9126d7f47640.png)

![image](https://user-images.githubusercontent.com/97295936/230727020-b5371e40-84b5-4505-b02a-b6a01b71c1f0.png)

Now, we need to link the scenes together. To do this go to **File > Build Settings**. A pop-up should appear, and from there click on **Add Open Scenes** and add the **Start Screen** and **game** respectively. 

![image](https://user-images.githubusercontent.com/97295936/230727211-6e7d6853-b3e8-47bb-99a1-73ee848eb931.png)

## Ad Set Up
First we need to import the SDK. On the top toolbar select Assets, Import Package, Custom Package and locate the Mobile Ads SDK that you just installed.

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

Right-clicking in the Hierarchy Panel and selecting **Create Empty**

![image](https://user-images.githubusercontent.com/97295936/230189733-4f654cd9-02bf-4ae7-8f67-d639064d8db0.png)

Navigating to the Inspector Panel on the right and click **Add Component** and create a new script. We will call this script **AdInitalizer**. We will also rename the Empty Object **Ad Initalizer** to make it easier to understand what the object is for.

![image](https://user-images.githubusercontent.com/97295936/230189933-f6d68103-88cb-4740-83e4-218ecf2a2345.png)

Opening the script by clicking on the script name. Visual Studio will open this script unless you have modified the IDE to be different.

importing the SDK with ```using GoogleMobileAds.Api;``` and call ```MobileAds.Initialize()``` method in ```public void Start()```. The Script should contain something like:

```
//OTHER IMPORTS
using GoogleMobileAds.Api;

public class AdInitalizer: MonoBehavior
{
   public void Start()
   {
      MobileAds.Initialize((InitializationStatus initStatus) =>{ });
      MobileAds.RaiseAdEventsOnUnityMainThread = true;
   }

}

```

After that, you are ready to create Ads. The next sections will show you how to implement banner and interstitial test ads. Implementing test ads are important so you don’t charge Google advertisers which may risk your account being flagged for invalid activity.

### Banner Ad Implementation

Let's navigate to the **game** scene and create a new empty object called **Banner Ad**. Give it a script called **BannerAd**.

In the script, we need to check whether we are serving test ads. We also need a variable that references our banner ad, and three methods to create, load, and destroy the banner ad. It’s important to destroy the banner ad to free up memory, failure to do so will result in memory leaks. Make sure to include the import.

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

### Interstitial Ad Implementation
The process of Implementing the test interstitial ads is very similar to implementing the test banner ads. It requires importing the Google Ads SDK, checking whether we are serving test ads, implementing a few methods, and having a variable that references our banner ad.  We will be implementing the interstitial ads when the player loses the game which is a common and recommended way to implement interstitial ads. In this tutorial, we will be implementing the ad in the script that loads the game over screen. In this case the script is called ```MenuFunctions```.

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

The last thing to do is to use the created methods in the appropriate methods. In the ```GoToMainMenu()``` method (which loads a different scene) we will only call the ```DestroyAd()``` method. In the ```Start()``` method we want to give it time to load/retrieve the ad since that method is called first and once. In the method that loads the game over scene, we want to call,```ShowAd()```, and ```RegisterReloadHandler(interstitialAd)``` before displaying the game over scene. Below is an example.

```
public void Start(){this.LoadInterstitialAd();}

public void GoToMainMenu()
{
   Time.timeScale = 1f;
   DestroyAd();
   BannerAd.DestroyAd();
   SceneManager.LoadScene("Start Screen");
}
public void LoadGameOver()
{
   
   this.ShowAd();
   this.RegisterReloadHandler(interstitialAd);

   gameOverMenu.SetActive(true);
   Time.timeScale = 0f;
   isPaused = true;
 }
```

## Creating the Game
In order to create the game We need the following components:
- Player
- Enemy
- Buff/Debuff
- World
- Game Controller

### Player
When creating the player, We need a couple of components:  
![image](https://user-images.githubusercontent.com/55798068/233439870-d8089a50-e084-4c5c-b1b4-8e40983d9686.png)  
These Components are all important in their own way. The Transform keeps track of the position, rotation, and scale. The RigidBody takes care of physics. The Collider ensures the rigidbody will collide with other objects. The script is the code for controlling the Player. The animator was given by an asset, but it makes the model move smoothly.  
The Player can be created by right clicking the hierarchy menu and creating a new 3D > Capsule. Then, fill give the capsule a collider.  
![image](https://user-images.githubusercontent.com/55798068/233658013-3cf111e4-b225-429a-9599-38babea58046.png)
![image](https://user-images.githubusercontent.com/55798068/233441802-7038556d-5232-48e8-9372-dd2fe426cd8e.png)  
The Script is then added using the same menu.  
The main parts of the script are Player Movement, Collision detection, weapon firing, and updating the game manager.  
  
  
The script for player movement can be seen as follows:  
![image](https://user-images.githubusercontent.com/55798068/233445332-78c363bd-925a-4f25-9de7-3bb2402d2c4d.png)   
Since we do not want to move the player forward and backwards, we only modify the x position of the transform. The code above translate the touch from x,y from your phone to a point in the world. From there, we can determine how far we should move the character.   
In order to shoot a bullet from the character we can create a bullet in front of the player with a set velocity.  
![image](https://user-images.githubusercontent.com/55798068/233445787-77256bab-0631-4d0d-80e0-dbdd6028872a.png)   
When it comes to collision detection, Unity has a built in function that you use. It can be overriden and the tags of objects can be checked to know what objects you have come into collision with. Our code is the following:  
![image](https://user-images.githubusercontent.com/55798068/233446129-3be70eb9-63fc-4c84-8bf9-03324935d97f.png)   
The same is done for triggers, which are also colliders, but don't interact physically. In order to change the state of the game a gamecontroller reference has been found in the player to interact with the controller. In the image above we can see that when the player is hit by an enemy, the controller sets the game to lost.
  

### Enemy
Moving on to the enemy, It follows the same format for creating gameobject, but the script is somewhat different.   
The Enemy has a collision check for bullets, and it's main form of movement checking is with a unity function to look at the player and walk forward. It also checks it's health to determine whether or not to delete itself and add points. This can be seen in the figure below:   
![image](https://user-images.githubusercontent.com/55798068/233447107-25e030fe-f029-476c-83b2-b0fa30527d8d.png)    
  
  

### Buff/Debuff    
The Buff is a simple Object with a trigger collider that the player script interacts with in order to set the rate of fire in his gun. The game object as well as the particle effects parameters can be seen below:
![image](https://user-images.githubusercontent.com/55798068/233659407-96d875ec-98c6-4c6e-9934-fd2db2694541.png)
![image](https://user-images.githubusercontent.com/55798068/233659581-213d205c-ba97-41db-9d33-b12a2089bd20.png)
  
  
### World
The world comprises of a platform, a de spawning platform, and a script that ensures that the platform stays under the player and zombies. The platform is scripted to inch forward every time the player reaches a threshold of distance away from the edge of the platform. When this update occurs, the script will also randomly spawn enemy, buffs, and de buffs around the newly placed platforms. The script can be seen below:   
![image](https://user-images.githubusercontent.com/55798068/233448903-30d1354f-fac9-44d0-97e2-7783bd343f22.png)    
  
  
### Game Controller   
The game controller is a script to bind all aspects of the game to one central location. The player provides the alive/dead state to the GC (game controller), the UI displays the score from the GC, the zombies, buffs, and debuffs update the score of the GC. The GC also switches the scenes when appropriate.  
An example of using the game controller to update the UI's score section can be seen below.  
![image](https://user-images.githubusercontent.com/55798068/233659182-052a33c9-bcb3-46f4-b75d-f4f1d6469060.png)
  
  

## Building to Android

To build the app, we first need to replace the test ad id with ours. To do this we need to first create one.

To create an Ad id, go to the **Ad units** in the Google AdMob website.

![image](https://user-images.githubusercontent.com/97295936/230748551-217373db-2a22-47bf-a2b4-5d5c856fd542.png)

From here press the **Add ad unit** and select the appropriate ad type.

![image](https://user-images.githubusercontent.com/97295936/230748575-44c09c93-485f-4837-b38a-68306611b0bf.png)

![image](https://user-images.githubusercontent.com/97295936/230748580-2ee7e252-4286-4202-b016-e915d1403b6d.png)

Give it a name and press **Create ad unit**

![image](https://user-images.githubusercontent.com/97295936/230748594-96066a68-e23b-461f-88fb-c58c9c82ceea.png)

From there copy the ad and replace the test ad id in the script.

![image](https://user-images.githubusercontent.com/97295936/230748603-1d93cd74-4e14-430e-8a0e-a179a8e2c5b7.png)

Now in Unity go to **Edit > Project Settings > Player** to change the Minimum API Level to **Android 7.0 'Nougat' (API level 24)**.

![image](https://user-images.githubusercontent.com/97295936/230748657-89f8781c-791a-4fd7-adcd-90da263082f6.png)

Then go to **Assets > External Dependency Manager > Android Resolver > Force Resolve**. Give it some time to resolve.

![image](https://user-images.githubusercontent.com/97295936/230748666-550ba6ac-aa38-4314-86f7-a0787dbf5c52.png)

After that, you can build the project by going to **File > Build Settings** and selecting on **Build** or **Build And Run**. **Build and Run** will run the app on the **Run Device**.

![image](https://user-images.githubusercontent.com/97295936/230748709-776c4bc8-3f2c-42b7-87a9-ac719bac7877.png)

# Conclusion
Throughout this tutorial you learned how to implement banner and interstitial ads using the Google Ads SDK for Unity. It required installing Unity and the Google Ads SDK. Although we implemented it in a simple game in Unity, their implementation of these ads can apply to any app.

For more customization of the ads such as actions to do after clicking on an ad, see the “See Also” section below.

We wish you luck in your monetization endeavors.

# See Also
https://developers.google.com/admob/unity/quick-start

https://developers.google.com/admob/unity/banner

https://developers.google.com/admob/unity/interstitial

https://www.youtube.com/watch?v=tfzwyNS1LUY

https://developers.google.com/android/reference/com/google/android/gms/ads/AdRequest.Builder#addKeyword(java.lang.String)





