# Overview

In this Android programming tutorial, we will be implementing Google Mobile Ads in a Unity game project and then importing it into Android Studio. Implementing ads is a way to monetize an app. We will be implementing two types of ads in this tutorial: a banner ad in the gameplay screen (shown in the first image below) and an Interstitial ad when the player loses the game (the second image below). These ads can be applied in any app, not just in a game, but in this tutorial we will be implementing the ads in a typical mobile game that you may have seen before in an advertisement.


![image](https://user-images.githubusercontent.com/97295936/230186690-f0b22c29-1280-4e8f-8bd4-224ae9d8bf4a.png)

![image](https://user-images.githubusercontent.com/97295936/230186740-433bbbab-12a4-42c7-a18b-306ab0281809.png)

# Getting Started
Through this tutorial, Unity, Android Studio, and the Mobile Ads Unity plugin are required. For Unity the version must be higher than 2019. Unity is where we will be implementing ads in our game and building for Android while Android Studio is used to also build the app and run it in an emulator. In this tutorial we used the latest long term support at the time of this tutorial (2021.3.19f1). When deploying to Android, the Target Android API level must be level 16 or higher and Google Play Services must be 18.1.0 or higher. It’s also recommended to [create an AdMob account](https://support.google.com/admob/answer/2784575) to set up payment details and [register the Android app](https://support.google.com/admob/answer/2773509). Registering the Android App is important to obtain the App ID. Clicking on the two previous links will provide you steps on how to complete this process, so we won’t be explaining them in this tutorial. If you already have Unity and Android Studio installed, skip ahead to the Mobile Ads SDK Installation.

## Unity Installation
To install Unity, we will need to install Unity Hub. The link to install Unity Hub is: https://unity.com/download. After the installation is completed, open Unity Hub, select Installs on the left side, select Install Editor in the upper right corner, and select a version of Unity (an LTS version is recommended).

![image](https://user-images.githubusercontent.com/97295936/230186898-d512f62f-7d9b-4bed-ac69-15422e61f7db.png)
