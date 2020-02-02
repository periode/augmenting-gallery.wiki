*Here are the general steps you will have to follow in order to fulfill each exercise. These are meant to guide you in the overall direction.*

**All homework submissions must include a google drive and a screen recording of your app working**

## Exercise 1 - Object Story

This exercise should be done individually.

#### Prompt

- Develop a Unity application which tells a story about an object through text and images. Use at least 4 text fields and 4 images.

- Import a 3D object in Unity from one of these collections ([British Museum](https://sketchfab.com/britishmuseum), [Rosicrucian Museum](https://sketchfab.com/egyptianmuseum)). You will need a free sketchfab account to download them, and download the `.obj` format. To import the object, see [here](https://docs.unity3d.com/Manual/HOWTO-importObject.html) (don't worry if the textures don't import correctly).

- Create texts (gameobject -> 3D object -> text mesh pro), and images (gameobject -> 2D object -> sprite).

- Make your story change over time by writing a timer script which will change the content of at least one image and/or one text field. For example, after 10 seconds, an image could switch from the picture of a water fountain to a water bottle. You can find some steps on how to write a timer [here](https://techwithsach.com/how-to-add-a-simple-countdown-timer-in-unity/).

- You can choose to be as explicit or  as you want about how the information relates to the object (e.g. is it a series of strict descriptions of the object? is it a collage of anecdotes in which the object was involved? is it a group of testimonies from different people about their experience with that object?)

#### Skills

Learn about importing images, using Text fields, and basic C# scripting.

#### Steps

1. Import images by drag and dropping them into the Unity window. Use at least 
2. Position your images in space.
3. Create a Text Field by clicking on `GameObject > UI > Text`. Position the text in space and edit its contents.
4. Repeat steps 1-3 until you have enough images and texts.
5. Create a new game object to hold your script.
6. Create a new script and attach it as a component to your new object.
7. In your script, include a `public` variable to refer to the image or text which will be changed after a given number of seconds. Make sure your variable is of the correct type.
8. Write a timer inside the `Update()` loop, using the built-in `Time.time` variable, as well as two variables you create `startTime` and `timerDuration`. They will all work together inside an `if-statement`.
9. Inside the `if-statement`, do the change you intend to (switching the content of a text field, or the content of an image), by using the public variable declared in step 7. Don't forget to update the `startTime` variable.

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

- Importing 3D objects
- Setting up a development pipeline for mobile export

#### Steps

- Steps to export, etc.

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