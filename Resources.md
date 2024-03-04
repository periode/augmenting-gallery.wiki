# Technical Resources

## HTML & CSS

### General

- [Border CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/border) - how to style borders

### Flexbox and layout

- [A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - how to lay out elements nicely
- [Positioning in CSS](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Positioning) - what the position attributes (`relative`, `absolute`, `static`, etc.) really work.

### Responsive design and media queries

- [Responsive Web Design](https://web.dev/responsive-web-design-basics/) -  a guide on the principles of how to make a webpage work on desktop and mobile.
- [Practical examples of width media queries](https://www.freecodecamp.org/news/media-query-css-example-max-and-min-screen-width-for-mobile-responsive-design/) - how to write some CSS to adapt to the size of the device it's being viewed on.
- [A Beginner's Guide to Media Queries](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Media_queries) - the basics of changing the CSS when the screen changes.

## React

- [React Documentation](https://react.dev/learn/start-a-new-react-project) - general tutorials
- [Download NodeJS](https://nodejs.org/en/download)
- [Create a new react app](https://create-react-app.dev/docs/getting-started/) - how to create a new react project
- [React Router](https://reactrouter.com/en/main/start/tutorial) - how to make links in react
- [React Leaflet](https://react-leaflet.js.org/docs/start-introduction/) - making maps in react
- [Preparing the Leaflet CSS, JS and HTML](https://leafletjs.com/examples/quick-start/)

## React Native

- [Setting up a project](https://reactnative.dev/docs/environment-setup)

## Unity

- [Unity 101](https://code.tutsplus.com/tutorials/introduction-to-unity3d--mobile-10752) - From 0 to 100.
- [Unity Tutorials](https://unity3d.com/learn/tutorials/topics/interface-essentials) - Series of videos by the Unity team.
- [Unity User Manual](https://docs.unity3d.com/Manual/index.html) - Very exhaustive, and very helpful.
- [Unity UI Canvas Tutorial](https://www.raywenderlich.com/795-introduction-to-unity-ui-part-1)
- [Unity UI Manual](https://docs.unity3d.com/Manual/UISystem.html)
- [Exporting to iOS](https://unity3d.com/learn/tutorials/topics/mobile-touch/building-your-unity-game-ios-device-testing) - All steps in Unity and XCode.
- [ProBuilder](http://www.procore3d.com/probuilder/) - 3D Modeling made easy.
- [QLone](https://www.qlone.pro/) - 3D Scanning
- [GitHub Learning Lab](https://lab.github.com/) - Learn GitHub easily.
- [Triggering Audio Sources Tutorial](https://www.youtube.com/watch?v=DMJfQbgz_zo)
- [Switching scenes tutorial](https://docs.unity3d.com/2020.1/Documentation/Manual/UIBasicLayout.html)

### 3D Models

On these websites you can find free and paid 3D models (most of them require an account). When there is a choice, always try to download the `.fbx` file format for a given model.

- [SketchFab](https://sketchfab.com/features/download)
- [Clara.io](https://clara.io/library)
- [TurboSquid](https://www.turbosquid.com)
- [Thingiverse](https://www.thingiverse.com/)
- [CGTrader](https://www.cgtrader.com/)

## Programming

- [The Coding Train](https://www.youtube.com/watch?v=2VLaIr5Ckbs&list=PLRqwX-V7Uu6ZYJC7L-r6rX6utt6wwJCyi) - A language similar to C#, taught by Dan Shiffman. Check out the [variables](https://www.youtube.com/watch?v=B-ycSR3ntik&list=PLRqwX-V7Uu6aFNOgoIMSbSYOkKNTo89uf), [conditionals](https://www.youtube.com/watch?v=wsI6N9hfW7E&list=PLRqwX-V7Uu6YqykuLs00261JCqnL_NNZ_) and [functions](https://www.youtube.com/watch?v=XCu7JSkgl04&list=PLRqwX-V7Uu6ajGB2OI3hl5DZsD1Fw1WzR).
- [More Processing tutorials](https://processing.org/tutorials). The syntax is similar to C#!
- [C# tutorials](https://www.youtube.com/watch?v=gfkTfcpWqAY), addresses specifically the C# language that we use in Unity.
- [C# tutorials for Beginners, from Unity](https://unity.com/how-to/learning-c-sharp-unity-beginners)

## Other AR Software

- EyeJack: https://creator.eyejackapp.com/
- Adobe AERO: https://www.adobe.com/products/aero.html
- Spark / Instagram: https://sparkar.facebook.com/ar-studio/
- Lens: https://docs.snap.com/lens-studio/home
- ARize: https://arize.io/
- ARloopa: https://studio.arloopa.com/en/auth/login

## Building your first App

### Setup in Unity

- From the package manager, download the `ARFoundation` and `ARKit XR Plugin`, both at versions `4..1.13` if you're on iPhone (as of October 2022).
- Open the **Build Preferences** in `File > Build Settings`. Add all the scenes you want in your app by ticking the list in the `Scenes in Build` section. If you don't see your scene, you can click `Add Open Scenes` to, well, add the scene that you have currently open in the Editor.
- Make sure iOS platform is selected in the iOS section. If not, click on `iOS` and then click on `Switch Platforms`.
- Click on `Player Settings` at the bottom left.

![Unity Build Settings](https://github.com/periode/augmenting-gallery/blob/master/resources/img/build_settings_notes.png)

- At the top of the `Player Settings Window`, enter your (company) name, and the name of your App. __Avoid spaces, dashes, accents, and other kinds of special characters__.

![Unity Player Settings](https://github.com/periode/augmenting-gallery/blob/master/resources/img/player_settings_notes.png)

- In `Camera Description`, enter the message that will be displayed to the user when her approval is asked to use the camera (e.g. "Camera use required for Augmented Reality")
- For iOS, set `Target Minimum iOS Version: 11.0`. The minimum version for Android is `API Level 24`
- On the left column, go to `XR Plugin Management`, tick `ARKit required` if you're on iOS, or `ARCore required`, if you're on Android.

![Unity Build Other Settings](https://github.com/periode/augmenting-gallery/blob/master/resources/img/player_settings_other_notes.png)

- (Android) Connect your phone, and make sure that [debug mode](https://developer.android.com/studio/debug/dev-options) is enabled, and that your phone is connected to Unity.
- Click `Build and Run`. For iOS, select a location to save the project files (remember where you save it!). When the build process is done, XCode should open automatically. For Android, Unity will automatically find the phone and install the app there.
- If XCode doesn't open automatically, open the Build folder from the previous step and `Unity-iPhone.xcodeproj` file inside.

### Setup in XCode

- XCode must be at least version 13.0 (**but the latest version is preferable**), or version 14.0 if you're on iOS 16.
- In XCode, you must log in to your developer account. To do so, go to `XCode > Preferences > Accounts > Apple IDs > + > Apple ID > Continue`, then enter the email associated with your Apple ID, and your password.
- Once you've added your Apple ID, you must select it as a developer profile.

![Xcode development team](https://github.com/periode/augmenting-gallery/blob/master/resources/img/xcode_development_team.png)

- Connect your iOS device to the computer and select it in the top left corner, instead of `Generic iOS Device`. You might need to click "Trust Computer" on your iOS device before this shows up.
- Click Play (and make sure that your device trusts the computer; if it isn't the case, on your device, go to `Settings > General > Certificate Trust Settings`)
- Your app should build, install itself automatically on your device, and start playing. You will be able to see all the Debug.Log() statements inside your XCode window.

## Raycasting

### What is raycasting?

Raycasting is the name of the technique that allows the computer to project a point on a 2D plane (i.e your screen) into a 3D world (i.e. the Unity scene), by drawing a virtual ray from a single point and towards a given direction. Essentially, **raycasting allows us to figure out which object we are clicking on**. You can find a more thorough explanation by watching this [Unity video](https://www.youtube.com/watch?v=EINgIoTG8D4).

### How do we raycast?

In order to calculate a raycast, you need *at least* 3 things:
- A **ray** which will go through our scene. To construct such a ray we need:
- - A **point** to start from.
- - A **direction** in which to go.
- A **variable** to store information about any object that was hit.


The **point** that we will start from is going to be where our user has clicked (or tapped). In Unity, we achieve this by declaring:
```
Vector3 startPoint = Input.mousePosition;
```

The **direction** that we want to go towards is the *forward direction of the camera*, which is another way of saying we are pointing ahead of us. To do that, we use the function `Camera.main.ScreenPointToRay`, which turns a point into a ray, in the forward direction of the camera.
```
Ray theRay = Camera.main.ScreenPointToRay(startPoint);
```

Our ray is then going to go in a straight line, until it hits something. We can store the information about that hit in a **variable** of type `RaycastHit`. This will allows us to access information about the object that was just hit.

```
RaycastHit hitInfo;
```

### The Unity Physics.Raycast() function

Unity has a lot of different versions of the `Physics.Raycast` function, depending whether or not you want to specify a maximum distance, some objects to ignore, create the ray beforehand, etc. You can find all of them on their [documentation page](https://docs.unity3d.com/ScriptReference/Physics.Raycast.html). For now, the one we will use looks like this:
```
Physics.Raycast(theRay, out hitInfo);
```

This is a function that returns `true` if it has hit something. So we can wrap it inside an `if-statement` like this:

```
if(Physics.Raycast(theRay, out hitInfo){
//--------
//-- the code here only gets executed if the raycast has hit something
//--------

    Debug.Log("I've hit something!");
}
```

**IMPORTANT**: raycasting is a `Physics` function, which means it only takes into account objects that are physics-based, i.e. GameObjects that have a Collider on them. If you want a GameObject to react to a raycast, you must **make sure it has a Collider component** to it.

When running the code below, we will see `I've hit something!` appear in our Unity Console whenever we hover with the mouse above an object.

```
void Update(){
    Vector3 startPoint = Input.mousePosition;

    Ray theRay = Camera.main.ScreenPointToRay(startPoint);
    RaycastHit hitInfo;

    if(Physics.Raycast(theRay, out hitInfo, 100)){
      Debug.Log("We've hit something!");       
    }
}
```

But this function here only tells us **if** we've hit something, and not **what** we've hit. So now we are going to access the `hitInfo` to learn more about what we've just hit. For instance, we might want to know the name of the GameObject we've just hit.

To do that, we can access the `transform` that is connected to the [RaycastHit](https://docs.unity3d.com/ScriptReference/RaycastHit.html) type. From the `transform`, we can access the `gameObject`. From the `gameObject`, we can access the `name`. To make it shorter, we can store the `GameObject` in a variable like so:

```
GameObject objectHit = hitInfo.transform.gameObject;
```

The result would look like this:

```
void Update(){
    Vector3 startPoint = Input.mousePosition;

    Ray theRay = Camera.main.ScreenPointToRay(startPoint);
    RaycastHit hitInfo;

    if(Physics.Raycast(theRay, out hitInfo, 100)){
      GameObject objectHit = hitInfo.transform.gameObject;
      Debug.Log("The name of the object we've just hit is " + objectHit.name);       
    }
}
```

Finally, you've noticed that this would draw a ray *every single frame*. We might just want that to happen when our user clicks on the mouse. To do so, we wrap the code we already have inside another `if-statement` which checks if a mouse button has been pressed:

```
void Update(){
    if(Input.GetMouseButtonDown(0)){
      Vector3 startPoint = Input.mousePosition;

      Ray theRay = Camera.main.ScreenPointToRay(startPoint);
      RaycastHit hitInfo;

      if(Physics.Raycast(theRay, out hitInfo, 100)){
        GameObject objectHit = hitInfo.transform.gameObject;
        Debug.Log("The name of the object we've just hit is " + objectHit.name);       
      }
    }
}
```

Great! Now every time the user clicks on an object with a collider attached to it, we will see the name of the object display in the Console.

### Why would I even want to raycast?

Now that we tell which object we are hitting with our `Ray`, we can use that to our advantage by triggering functions whenever we hit an object. It's very similar to how a `Button` works: when you click on the button, a public function gets called. So let's modify our existing code so that: *when a user clicks on an object named Target, this object's size doubles*.

This will happen in two parts:
- First, we need to attach a script on our `Target` object, and inside this script will be a public function `MakeSizeDouble()` which will make our object grow. We will call that script **TargetManager.cs**.
- Second, we will need to be able to call this script from our raycasting script, which we will call **RaycastManager.cs**

Here is the function that we should have on the target object, a simple *public* function which multiplies the scale of the object by 2:

**TargetManager.cs**

```
public void MakeSizeDouble(){
  transform.localScale = transform.localScale*2f;
}
```

Now, the way we access this public function from another script is by getting its attached script just like any other Component:
```
GameObject targetObject = GameObject.Find("Target");
targetObject.GetComponent<TargetManager>().MakeSizeDouble();
```

So now, we can adapt the snippet above to call `MakeSizeDouble()` from our other script:

**RaycastManager.cs**


```
void Update(){
    if(Input.GetMouseButtonDown(0)){
      Vector3 startPoint = Input.mousePosition;

      Ray theRay = Camera.main.ScreenPointToRay(startPoint);
      RaycastHit hitInfo;

      if(Physics.Raycast(theRay, out hitInfo, 100)){
        GameObject objectHit = hitInfo.transform.gameObject;
        Debug.Log("The name of the object we've just hit is " + objectHit.name);
        
        if(objectHit.name == "Target"){
          objectHit.GetComponent<TargetManager>().MakeSizeDouble();
        }
      }
    }
}
```