*Here are the general steps you will have to follow in order to fulfill each exercise. These are meant to guide you in the overall direction.*

**All homework submissions must include a google drive and a screen recording of your app working**

## Exercise 1 - Object Story

This exercise should be done individually.

#### Prompt

- Develop a Unity application which tells a story about an object (a 3D model) through text and images. Use at least 4 text fields and 4 images.

- Make your story change over time by writing a timer script which will change the content of at least one image and/or one text field. For example, after 10 seconds, an image could switch from the picture of a water fountain to a water bottle.

- You can choose to be as explicit or  as you want about how the information relates to the object (e.g. is it a series of strict descriptions of the object? is it a collage of anecdotes in which the object was involved? is it a group of testimonies from different people about their experience with that object?)

#### Skills

Learn about importing images, using Text fields, and basic C# scripting.

#### Steps


1. Import a 3D object in Unity from one of these collections ([British Museum](https://sketchfab.com/britishmuseum), [Rosicrucian Museum](https://sketchfab.com/egyptianmuseum)). You will need a free sketchfab account to download them, and download the `.obj` format. To import the object, see [here](https://docs.unity3d.com/Manual/HOWTO-importObject.html). 

2. You might need to unzip the file multiple times. In case the texture doesn't import properly (i.e. the object is all grey):
- Create a new **Material** (`Assets > Create > Material`)
- Click on the Material. In the Inspector window, drag and drop your **Texture** (i.e. the image file that came in the zip file), inside the little square next to `Albedo`, towards the top of the window.
- Then, click on the 3D object on which you want to put the texture. You might need to click on the arrow next to it in order to get the object which actually has the **Mesh Renderer** component. Inside that component, go to `Materials > Element 0` and drag your newly created Material into that field.

3. Create texts (GameObject -> 3D object -> text mesh pro), and click `Import TMS`. You can change the content of the Text in the Inspector Panel.
4. Create images (GameObject -> 2D object -> sprite). Then drag and drop the images you want to use in your Project panel (the one at the bottom). Once they're imported into Unity, click on the image; inside the Inspector panel, click on `Texture Type > Sprite (2d and UI)`, click `Apply` and drag the image into the scene!
5. Repeat steps 1-5 until you have enough images and texts.
7. Create a new script and attach it as a component to *the object whose text you want to change*.
8. In order to write a timer to change some text, you need a variable to hold the time at which the timer starts, and the time at which the timer should make something happen. You can see an example of it [here](https://github.com/periode/augmenting-gallery/blob/master/code/InClass_Week_1/Assets/MyTimerScript.cs).

#### Extra

- Make multiple images and text change at different rates.
- Integrate audio and/or video files.

***

## Exercise 2 - Getting Started With ARKit

This exercise should be done individually.

#### Prompt

- Develop an AR application which allows your user to position at least 6 different objects around the physical world. Half of those objects should be positioned on user-input, and the other half on

- The most important part of the homework this week is to be able to properly export a project from Unity into your device (iPhone or iPad). It is complicated the first time to set everything up, but if it has worked once, you're good to go for the rest of the semester!

The objects that you choose should tell a broader story through their relationship. Think of the features we discussed in class (when was it made, how was it made, where was it made, etc.), in order to choose an interesting set of relationships between objects. You can find some websites for 3D models in the [Resources](https://github.com/periode/augmenting-gallery/wiki/Resources) page.

#### Skills

- Practicing user inputs
- Setting up a development pipeline for mobile export

#### Steps

- Click Build > iOS
- Import in XCode
- Build to device.

#### Extra

- Implement an input for your user to place objects
- Use Text Fields to provide feedback and information to your user

***

## Exercise 3 - Augmented Object

This exercise should be done in groups.

#### Prompt

- Develop an application with ARKit using Canvas UI to place text and images around the physical space in order to constitute your own virtual museum. Think about what kind of museums exist. Is it about a particular craft? A particular country? A particular art movement? Is it text, images, models, sound? Do they inform the user about something that happened in the past? Do they talk about what might come in the future? Are they different voices? Different styles? Does it border on fiction, documentary or poetry?

#### Skills
  - Place five different texts and five different images.

#### Steps


#### Extra
  - Use interactive UI elements (e.g. Button) to further your story once you've placed those objects.

***

## Exercise 4 - Augmented Space

This exercise should be done in groups.

#### Prompt
- Develop an application with ARKit using the spatial APIs of Unity (geolocalization, compass, device orientation) in order to reveal something about at least two places in a city: stories of people living there, stories of an architecture, connections between two places, first steps of a treasure hunt, environmental storytelling, etc. Your story can be either real (documentary) or fictional.

#### Skills
  - Set your story in at least two different places and include some sort of interactivity.

#### Steps


#### Extra
  - Set your story in at least 4 places, with at least one permanent and one temporary.