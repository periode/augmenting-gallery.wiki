# ARKit remote

1. Open the scene located in `UnityARKitPlugin > ARKitRemote > UnityARKitRemote`

2. Click on `File > Build Settings` and then `Add Open Scenes`. You should then have two scenes in your build. **Untick the UnityARKit scene**.

3. Change the Bundle identifier in `Player Settings > Other Settings > Identification > Bundle Identifier`, as well as the `Product Name` at the top.

4. Go through the normal build process (Unity > Xcode > Your device). You will only have to do this once!

5. Once the app is on your device, make sure your device is still connected to your computer and open it. It should say `Waiting for connection`.

6. In Unity, open the scene that you are currently developing (UnityARKitScene).

7. Press play. A green screen appears saying `Waiting for connection`.

8. Click on the `Console` tab, then on the `Editor` dropdown menu and select your device.

9. A `Start session` button should appear on the Scene view. Click it.

10. You are now streaming the camera information from your phone! You can now test all your interactions on your phone.

11. If that doesn't work, try turning the wifi off from your device and start again from step 5.