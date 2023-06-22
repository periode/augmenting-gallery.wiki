# Augmented Exercises

*Here are the general descriptions of the augmented exercises, along with the steps you will have to follow in order to fulfill each exercise. These are meant to guide you in the overall direction.*

## Submission

All homework submissions will exist as **a post on the relevant discussions topic** with:

- a google drive link to your zipped source code
- a screen recording (video) of your project working
- a short description of the project

***

## Exercise 1 - Invisible stories

### Due - 07/06

### Prompt

Develop a simple app that documents the story of a culture that you feel is under-represented in public narratives. You can define culture and public narratives the way you want it. The app should convey some information to the reader, with at least text, images, and hyperlinks, and some interactivity.

### Skills

- Develop familiarity with web development, HTML, CSS and JS.
- Get used to the UI and UX thinking
- Get familiar with manipulating and organizing digital collections

### Grading

tbd

***

## Exercise 2 - Multimedia compendium

### Due - 21/06

### Prompt

Develop an app that asks as a compendium for a knowledge field of your choice. Think about the many ways a field of knowledge is maintained: human testimonies, artefacts, library records, references to other fields, etc. You should use text, images, hyperlinks, audio, 3D objects and networked resources through APIs.

### Skills

- Include additional libraries in React Native
- Work with multimedia assets to contribute to a coherent whole
- Research on a topic and communicate it to a wide audience in a pocket format

### Grading

***

## Final project - Berlin guide

### Due - 29/06

### Prompt

This should include photo, audio, 3D objects and/or live data pulled from an API. It should act as a guide to the city, from your perspective. It can be as personal and quirky as you want, as specific as you deem it necessary, or as broad and exhaustive as you can. Try to capture the experience of arriving, living and departing in a particular place, at a particular time, and restitute it in digital form. Your app should use all of the above, along with some sort user input.

It should answer the following questions:

- what aspects of the topic did you decide to focus on? where did you find sources? and how did you arrange them into a narrative?
- what aspects of digital media have you involved? interactive, multimedia, modular, networked?

### Skills

- Learn to archive and document your stay
- Learn how to map physical space to digital space
- Learn how to handle and store user input

### Grading

tbd

<!--
## Exercise 1 - Object Story

### Due - 02/15 - Week 3

This exercise should be done individually.

#### Prompt

- Develop a Unity application which tells a story about an object (a 3D model) through text, images and/or sounds. Use at least 4 text fields and 4 images. The story should be related to the *social/economical/cultural/... context* that the object is embedded in.

- Make your story interactive writing a script which will change the content of at least one image and/or one text field. It is up to you to decide where the user should tap to access that content.

- Highlight the cultural significance of an object through its **production**, **communication** and **consumption** (Refer to the [Du Gay and Hall reading](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/DuGay_DoingCulturalStudies_SonyWalkman.pdf) for that week).

- You can choose to be as explicit or  as you want about how the information relates to the object (e.g. is it a series of strict descriptions of the object? is it a collage of anecdotes in which the object was involved? is it a group of testimonies from different people about their experience with that object?)

#### Skills

Learn about importing images, using Text fields, basic C# scripting, and user input.

#### Troubleshooting

1. Import a 3D object in Unity from one of these collections ([British Museum](https://sketchfab.com/britishmuseum), [Rosicrucian Museum](https://sketchfab.com/egyptianmuseum)), or any other you find online. You will need a free sketchfab account to download them, and download the `.obj` format, or any other format mentioned on the [Unity Supported 3D formats](https://docs.unity3d.com/Manual/3D-formats.html) page. To import the object, see [here](https://docs.unity3d.com/Manual/HOWTO-importObject.html). 

2. You might need to unzip the file multiple times. In case the texture doesn't import properly (i.e. the object is all grey):
- Create a new **Material** (`Assets > Create > Material`)
- Click on the Material. In the Inspector window, drag and drop your **Texture** (i.e. the image file that came in the zip file), inside the little square next to `Albedo`, towards the top of the window.
- Then, click on the 3D object on which you want to put the texture. You might need to click on the arrow next to it in order to get the object which actually has the **Mesh Renderer** component. Inside that component, go to `Materials > Element 0` and drag your newly created Material into that field.

3. Create texts (GameObject -> 3D object -> text mesh pro or GameObject -> UI -> Text).
4. Create images (GameObject -> 2D object -> sprite). Then drag and drop the images you want to use in your Project panel (the one at the bottom). Once they're imported into Unity, click on the image; inside the Inspector panel, click on `Texture Type > Sprite (2d and UI)`, click `Apply` and drag the image into the scene!
5. Repeat steps 1-5 until you have enough images and texts.
6. Write scripts to change the display of the Texts or Sprites.

#### Grading Rubric

| Technical soundness | UI Design | Kinds of media (text, images, audio, video, 3D models) | Critical Inquiry ([production, mediation, consumption](https://periode.github.io/augmenting-gallery/augmenting-objects.html#objects)) |
| ------------------- | --------- | ------------ | ---------------- |
| Bugs make it impossible to use the app | One UI button to trigger the next information | One kind (text) | One aspect of the object is investigated
| Slight bugs | Two UI buttons to trigger different informations | Two kinds (text/image) | Two aspects of the object is investigated
| No bugs at all | Three UI buttons to trigger informations | Three kinds (text/image/sound) | Three aspects of the object is investigated

#### Extra

- Make multiple images and text change on different interactions.
- Integrate audio and/or video files.

***

## Exercise 2 - Getting Started With ARKit

### Due - 03/01 - Week 5

This exercise should be done individually.

#### Prompt

- Starting from your object in your previous exercise, develop an AR application which which positions your object and the accompanying information around the physical world.

- There are two important parts in the assignment:
- - Learning how to properly export a project from Unity into your device (iPhone, iPad or Android).
- - Learning how ARFoundation positions objects relative to the camera, and how buttons work in world space in AR.

The objects that you choose should tell a broader story through their relationship. Think of the features we discussed in class (when was it made, how was it made, where was it made, etc.), in order to choose an interesting set of relationships between objects. You can find some websites for 3D models in the [Resources](https://github.com/periode/augmenting-gallery/wiki/Resources) page.

#### Skills

- Practicing user inputs
- Practicing the ARKit build process
- Practicing prefab instantiation

#### Steps

See the [full video tutorial here](https://www.youtube.com/watch?v=TNBJyZcoxQs&list=PLyQtZRmg0ogd2EDmaPrW6o7XmvTKCis5Q&index=10).

- Import the `AR Foundation Package` by clicking on `Window > Package Manager` and search for AR Foundation.
- Similarly, import the `ARKit XR Foundation` package, this one being specific to iOS; `ARCore XR Foundation` for Android.
- Now that the packages are successfully imported, you can create **XR** GameObjects. Specifically we need to add a `AR Session` object, and a `AR Session Origin`. The first one takes care of starting, updating, and exiting all the AR systems. The second one takes care of adapting the camera orientation to the orientation of your device.
- Don't forget to delete the `Main Camera` that is automatically created in the default scene.

You're (almost!) all set. If you're on Android, connect your device in debug mode and click `Build and Run`. If you're on iPhone, you just need to export the Unity project, into XCode, and into your device. You can find all the build steps [here](https://github.com/periode/augmenting-gallery/wiki/How-to-build-an-AR-iPhone-app).

#### Grading rubric

| Technical soundness             | UI Design                                                                  | Number of information | Object meaning |
| -------------------             | ---------                                                                  | ------------ | ---------------- |
| The app is not built on mobile  | No UI                                                                      | 1-2 UI elements | One of the aspects (production/mediation/consumption) of the object is addressed
| The app is built on mobile      | static, screen space UI | 3-5 UI elements | 3 aspects of the object are addressed
|                                 | Interactable UI (e.g. button)                                              | 6+ UI elements | Additional ways in which the object helps us understand the world at large are explored.

#### Extra

- Allow the user to place an object
- Display multiple objects related to the main object

***

## Exercise 3 - Augmented Object

### Due - 03/22 - Week 7

This exercise should be done individually.

#### Prompt

- Develop an application with ARKit positioning a group of objects around the physical space in order to communicate around a certain theme/idea/concept of a collection. Think about why these objects, what they mean together, what they do to people, and how they contributes to the world.
- Add text, images, videos, and/or audio in order to enrich your communication; following a cultural studies approach, you can start with the three broad inquiries of **production**, **mediation** and **reception**.
- Add at least one invisible interaction by using trigger colliders

#### Skills

- Place at least 6 different objects.
- Use a Canvas UI in Screen Space to allow some interaction and some feedback to your audience.
- Use a trigger collider to create an invisible interaction.
- Use audio elements to reinforce your statement.
- Use custom fonts and images to convey an artistic direction.

#### Extra

- Use a raycaster to interact with some of the objects that you've created.
- Use colliders as triggers to make the space around the object responsive.
- Use prefabs to create objects at runtime.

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

### No Due Date -- Additional

This exercise can be done in groups.

#### Prompt

- Develop an application with ARKit using the spatial APIs of Unity (geolocalization, compass, device orientation) in order to reveal something about at least two places in a city: stories of people living there, stories of an architecture, connections between two places, first steps of a treasure hunt, environmental storytelling, etc. Your story can be either real (documentary) or fictional.

#### Skills

  - Set your story in at least two different places and include some sort of interactivity.

#### Extra
  - Set your story in at least 4 places, with at least one permanent and one temporary.
  -->