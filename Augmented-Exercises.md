*Here are the general steps you will have to follow in order to fulfill each exercise. These are meant to guide you in the overall direction.*

**All homework submissions must include a google drive and a screen recording of your app working**

## Exercise 1 - Object Story

### Due - 10/01 - Week 5

This exercise should be done individually.

#### Prompt

- Develop a Unity application which tells a story about an object (a 3D model) through text, images and/or sounds. Use at least 4 text fields and 4 images.

- Make your story interactive writing a script which will change the content of at least one image and/or one text field. It is up to you to decide where the user should tap to access that content.

- Highlight the cultural significance of an object through its **production**, **communication** and **consumption**.

- You can choose to be as explicit or  as you want about how the information relates to the object (e.g. is it a series of strict descriptions of the object? is it a collage of anecdotes in which the object was involved? is it a group of testimonies from different people about their experience with that object?)

#### Skills

Learn about importing images, using Text fields, basic C# scripting, and user input.

#### Troubleshooting

1. Import a 3D object in Unity from one of these collections ([British Museum](https://sketchfab.com/britishmuseum), [Rosicrucian Museum](https://sketchfab.com/egyptianmuseum)). You will need a free sketchfab account to download them, and download the `.obj` format. To import the object, see [here](https://docs.unity3d.com/Manual/HOWTO-importObject.html). 

2. You might need to unzip the file multiple times. In case the texture doesn't import properly (i.e. the object is all grey):
- Create a new **Material** (`Assets > Create > Material`)
- Click on the Material. In the Inspector window, drag and drop your **Texture** (i.e. the image file that came in the zip file), inside the little square next to `Albedo`, towards the top of the window.
- Then, click on the 3D object on which you want to put the texture. You might need to click on the arrow next to it in order to get the object which actually has the **Mesh Renderer** component. Inside that component, go to `Materials > Element 0` and drag your newly created Material into that field.

3. Create texts (GameObject -> 3D object -> text mesh pro), and click `Import TMS`. You can change the content of the Text in the Inspector Panel.
4. Create images (GameObject -> 2D object -> sprite). Then drag and drop the images you want to use in your Project panel (the one at the bottom). Once they're imported into Unity, click on the image; inside the Inspector panel, click on `Texture Type > Sprite (2d and UI)`, click `Apply` and drag the image into the scene!
5. Repeat steps 1-5 until you have enough images and texts.
7. Create a new script and attach it as a component to *the object whose text you want to change*.
8. In order to write a timer to change some text, you need a variable to hold the time at which the timer starts, and the time at which the timer should make something happen. You can see an example of it [here](https://github.com/periode/augmenting-gallery/blob/master/code/MyTimerScript.cs).

#### Extra

- Make multiple images and text change at different rates.
- Integrate audio and/or video files.

***

## Exercise 2 - Getting Started With ARKit

### Due - 10/15 - Week 7

This exercise should be done individually.

#### Prompt

- Develop an AR application which allows your user to position at least 6 different objects around the physical world. Half of those objects should be positioned on user-input, and the other half on

- The most important part of the homework this week is to be able to properly export a project from Unity into your device (iPhone or iPad). It is complicated the first time to set everything up, but if it has worked once, you're good to go for the rest of the semester!

The objects that you choose should tell a broader story through their relationship. Think of the features we discussed in class (when was it made, how was it made, where was it made, etc.), in order to choose an interesting set of relationships between objects. You can find some websites for 3D models in the [Resources](https://github.com/periode/augmenting-gallery/wiki/Resources) page.

#### Skills

- Practicing user inputs
- Practicing ARKit
- Setting up a development pipeline for mobile export

#### Steps

- Import the `AR Foundation Package` by clicking on `Window > Package Manager` and search for AR Foundation.
- Similarly, import the `ARKit XR Foundation` package, this one being specific to iOS.
- Now that the packages are successfully imported, you can create **XR** GameObjects. Specifically we need to add a `AR Session` object, and a `AR Session Origin`. The first one takes care of starting, updating, and exiting all the AR systems. The second one takes care of adapting the camera orientation to the orientation of your device.
- Don't forget to delete the `Main Camera` that is automatically created in the default scene.
- Now, in order to see the planes that are detected by AR Kit, we need to create an object which will appear to represent the recognized planes. To do so, we first add a component to the `AR Session` object: `AR Session > Add Component > AR Plane Manager`.
- Then, we create `GameObject > XR > Default Plane` and we add the created object to the component we made in the previous step, in the `Plane Prefab` field (click on the little dot next to that field to open the explorer).

We now have the bare bones of an AR App: we can look around and visualize detected planes. The next step is to set up the system which will allow us to interact with those planes.

- First, on the `AR Session Origin` object, add a `AR Raycast Manager` component. This is what will help us figure out whether we're hitting some part of the space that ARKit has recognized.
- Second, add an `InteractionManager` script, also on the `AR Session Origin` object. You can download the script [here](https://github.com/periode/augmenting-gallery/blob/master/code/AR%20Foundation%20Basics/Assets/InteractionManager.cs) (if you copy and paste that code, make sure that you indeed name your script *exactly* `InteractionManager`.
- Third, we actually need an object to create! You can create any object, but a simple one would be `GameObject > 3D Object > Cube`. (**!!!** Since Unity units are equal to meters, a cube of scale 1, 1, 1 will be 1 meter wide! You might want to make it a bit smaller.)
- Finally, set the cube you've just created as the `Object To Appear` field in the `Interaction Manager` component of the `AR Session Origin`.

You're (almost!) all set. Now we just need to export the Unity project, into XCode, and into our device.

You can find all the build steps [here](https://github.com/periode/augmenting-gallery/wiki/How-to-build-an-AR-iPhone-app).

#### Extra

- Implement a way for your users to place different objects.
- Use Text Fields to provide feedback and information to your user.

***

## Exercise 3 - Augmented Object

### Due - 11/05 - Week 10

This exercise can be done either alone or in pairs.

#### Prompt

- Develop an application with ARKit using Canvas UI to place text and images around the physical space in order to reveal the hidden life of an object of your choosing. Think about why this object, what it does to people, and how it contributes to the world. Following a cultural studies approach, you can start with the three broad inquiries of **production**, **mediation** and **reception**.

#### Skills
- Place at least ten different objects, with at least some text and some images.
- Use a Canvas UI in Screen Space to allow some interaction and some feedback to your audience.
- Use prefabs to create objects at runtime.
- Use Raycasting to interact with some of the objects that you've created.


#### Extra
- Use audio elements to reinforce your statement.
- Use colliders as triggers to make the space around the object responsive.


#### Grading Rubric

| Technical soundness | UI Design | Kinds of media (text, images, audio, video, 3D models) | Critical Inquiry ([production, mediation, consumption](https://periode.github.io/augmenting-gallery/augmenting-objects.html#objects)) |
| ------------------- | --------- | ------------ | ---------------- |
| Bugs make it impossible to use the app | No UI at all | Two kinds (text/images) | One aspect of the object is investigated
| Some bugs happen | overshadows/distracts from the rest of the scene | Three kinds | Two aspects are investigated
| Rare bugs | only noticeable when necessary but is [not diegetic](https://www.ibm.com/design/v1/language/experience/vrar/ux-patterns/non-diegetic/) | Four kinds | Three aspects are investigated
| No bugs | only noticeable when necessary, and is [diegetic](https://www.ibm.com/design/v1/language/experience/vrar/ux-patterns/diegetic/) | Five kinds | Four aspects or more (including *identity* and *regulation*)

(Further information about diegetic and non-diegetic UIs can be found [here](https://www.coursera.org/lecture/3d-interaction-design-virtual-reality/diegetic-and-non-diegetic-ui-hZxpK) and [here](https://gameuxmasterguide.com/2019-04-24-UI_Representation/))

***

## Exercise 4 - Augmented Space

### Due - 10/23 - Week 13

This exercise should be done in groups.

#### Prompt
- Develop an application with ARKit using the spatial APIs of Unity (geolocalization, compass, device orientation) in order to reveal something about at least two places in a city: stories of people living there, stories of an architecture, connections between two places, first steps of a treasure hunt, environmental storytelling, etc. Your story can be either real (documentary) or fictional.

#### Skills
  - Set your story in at least two different places and include some sort of interactivity.

#### Steps


#### Extra
  - Set your story in at least 4 places, with at least one permanent and one temporary.