*Here are the general steps you will have to follow in order to fulfill each exercise. These are meant to guide you in the overall direction.*

**All homework submissions must include a google drive and a screen recording of your app working**

## Exercise 1 - Object Story

#### Prompt

- Develop a Unity application which tells a story about an object through text and images. Use at least 4 text fields and 4 images.

- Make your story change over time by writing a timer script which will change the content of at least one image and/or one text field. For example, after 10 seconds, an image could switch from the picture of a water fountain to a water bottle.

- You can choose to be as explicit as you want about how the information relates to the object (e.g. is it a series of strict descriptions of the object? is it a collage of anecdotes in which the object was involved? is it a group of testimonies from different people about their experience with that object?)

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

## Exercise 2