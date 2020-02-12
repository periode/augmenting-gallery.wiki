# In Unity

- Open the **Build Preferences** in `File > Build Settings`. Add all the scenes you want in your app by ticking the list in the `Scenes in Build` section. If you don't see your scene, you can click `Add Open Scenes` to, well, add the scene that you have currently open in the Editor.
- Make sure iOS platform is selected in the iOS section. If not, click on `iOS` and then click on `Switch Platforms`.
- Click on `Player Settings` at the bottom left.

![Unity Build Settings](https://github.com/periode/augmenting-gallery/blob/master/resources/img/build_settings_notes.png)

- At the top of the `Player Settings Window`, enter your (company) name, and the name of your App.

![Unity Player Settings](https://github.com/periode/augmenting-gallery/blob/master/resources/img/player_settings_notes.png)

- In `Player > Other Settings > Bundle Identifier`, make sure to choose a unique name, such as `com.YOURNAME.THENAMEOFYOURAPP`. (It should be auto-populated by the previous step).
- In `Architecture`, select `ARM64`.
- In `Camera Description`, enter the message that will be displayed to the user when her approval is asked to use the camera (e.g. "Camera use required for Augmented Reality")
- `Target Minimum iOS Version: 11.0`.

![Unity Build Other Settings](https://github.com/periode/augmenting-gallery/blob/master/resources/img/player_settings_other_notes.png)

- Click `Build and Run`. Select a location to save the project files (remember where you save it!). When the build process is done, XCode should open automatically.
- If XCode doesn't open automatically, open the Build folder from the previous step and `Unity-iPhone.xcodeproj` file inside.


# In XCode

- XCode must be at least version 9.0 (**but the latest version is preferable**)

- In XCode, you must log in to your developer account. To do so, go to `XCode > Preferences > Accounts > Apple IDs > + > Apple ID > Continue`, then enter the email associated with your Apple ID, and your password.

- Once you've added your Apple ID, you must select it as a developer profile.

![Xcode development team](https://github.com/periode/augmenting-gallery/blob/master/resources/img/xcode_development_team.png)

- Connect your iOS device to the computer and select it in the top left corner instead of `Generic iOS Device`.

- Click Play (and make sure that your device trusts the computer; if it isn't the case, on your device, go to `Settings > General > Certificate Trust Settings`)

- Your app should build, install itself automatically on your device, and start playing. You will be able to see all the Debug.Log() statements inside your XCode window.