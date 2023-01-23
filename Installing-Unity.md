# Installing Unity

---

**Unity and XCode will be installed on the iMacs at St. Agnes, so you should not have to install Unity on your own laptops. However, if you want to do so in order to do your homework outside of opening times, follow the instructions below!**

---

1. Download [Unity Hub](https://unity3d.com/get-unity/download?ref=personal). The Unity Hub will help you manage your Unity versions.

2. Once Unity Hub is downloaded and installed, click on `Installs` on the left and **Add**. Add the version 2021.3.11f1 (at the beginning of the 2023 Spring semester). **If you are presented with the Manage License screen, just exit it on the top left corner of the screen and you will be able to select Installs**

2b. At some point, you will be required to [create a free Unity account](https://id.unity.com/account/new), and log in to Unity with it, so might as well do it while Unity will be downloading/installing. The Individual or Student plans are fine.

![Unity Installation](https://github.com/periode/augmenting-gallery/blob/master/resources/img/unity_hub_install.png)

3. When prompted which components you should install, **make sure to tick the Build Support for your phone**. For iPhones, tick `iOS Build Support` and for Android, tick `Android Build Support` (and any other platform you would like to develop for, but the mobile platform is important).

![Unity Components Selection](https://github.com/periode/augmenting-gallery/blob/master/resources/img/unity_components.png)

---

## Android

1. When installing the Android Build Support, you will be asked if you also want to download the latest JDK and JRE. Click yes, and the Android build process will be ready as soon as this installation is done!

---

## iOS

1. Download and install [XCode](https://developer.apple.com/xcode/), which will allow Unity to communicate to your iPhone. Sign in to XCode with your Apple ID, which should be linked to a Personal Developer Account.

2. Once you build a project with Unity, Unity will generate an XCode project folder. You will then need to open the `.xproj` file, which should automatically open in XCode.

3. In XCode, press the Play button at the top left, with your iPhone tethered and the AR app should launch on the device.


# Building from Unity

1. Now that we've installed all necessary software in order to build on Android or Unity, there are a few settings we need to look at before launching the build. In Unity, select **File > Build Settings**.

2. In the bottom left list, select the platform you want to build for (Android, iOS, Desktop), and click on **Switch Platforms**. The current platform is the one with the Unity Logo next to it. It might take some time to switch from one platform to another, as assets get converted to the appropriate format.

3. Then, click on **Player Settings**. At the very top, change *Company Name* and *Product Name* to something unique (i.e., not *Google* and *Youtube* -you could pick, for example *AugmentingGallery* and *FirstTest*). This will only be public if you decide to put your AR app on the Play Store or on the App Store.

4. In **Other Settings**, change the **Bundle Identifier** so that it matches the Company Name and Product Name that you've chosen at the beginning (which would be, in our case, *com.AltReal2017.FirstTest*).

5. For Android, set the **Minimum API Level** to **19** (Android 4.4 KitKat). For iOS, set **Target Minimum iOS Version** to **11.0**.

6. Done! Click Build and Run.
