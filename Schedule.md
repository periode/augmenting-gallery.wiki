## Important notes

- Homework and readings are due *on the week they are mentioned*.
- Reading responses are due *the day before the class*.

## Table of contents
- [1 - Introduction](#week-1---introduction) - 05/02
- [2 - Unity basics](#week-2---unity-basics) - 12/02
- [3 - Interaction Design](#week-3---interaction-design) - 19/02
- [4 - Role of Museums](#week-4---role-of-museums) - 26/02
- [5 - Museum4Punkt0 I](#week-5---museum4punkt0-i) - 04/03
- [6 - Augmenting Objects](#week-6---augmenting-objects) - 11/03
- [7 - Augmenting Spaces](#week-7---augmenting-spaces) - 18/03
- Spring Break
- [8 - Offline Museums](#week-8---offline-museums) - 01/04
- [9 - Online Museums](#week-9---online-museums) - 08/04
- [10 - Museums and Education](#week-10---museums-and-education) - 15/04
- [11 - Museum4Punkt0 II](#week-11---museum4punkt0-ii) - 22/04
- [12 - Art Galleries](#week-12---art-galleries) 29/04
- [13 - Exhibiting Digital Artworks](#week-13---exhibiting-digital-artworks) - 06/05
- [14 - Work Session](#week-14---work-session) - 13/05
- [15 - Final Presentations](#week-15---final-presentations) - 20/05

***

#### Week 1 - Introduction

##### Readings
- none

##### Homework
- none

##### Lecture
- Class Introduction
- House Keeping
- The state of digital media in the world

##### Technical
- Introduction to Unity
- GameObject / Component / Script model in Unity
- Introduction to C#

***

#### Week 2 - Unity Basics

##### Readings
- [*The Ultimate Display*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Sutherland_TheUltimateDisplay.pdf), Ivan Sutherland, Proceedings of IFIP congress, 1965.
- [*A Survey of Augmented Reality*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Krevelen_SurveyOfAugmentedReality.pdf), Rick van Krevelen and Ronald Poelman, Delft University, 2010.
- [*Unity Tutorials - Interface Overview*](https://unity3d.com/learn/tutorials/topics/interface-essentials/interface-overview?playlist=17090), videos 1 - 8.

##### Homework
- Create a GitHub account.
- Setup a blog.
- Send me your GitHub username; I will add you to the website and you will be able to edit the [Blogs](https://github.com/periode/augmenting-gallery/wiki/Blog) page in order to add your blog.
- Build an application that exposes an object's story.
  - [Download the scaffolding](https://github.com/periode/augmenting-gallery/raw/master/code/01_Augmented_Scaffolding_ObjectStory.zip). Unzip it and open it in Unity.
  - When you click play, the webcam turns on, and you can click on the different buttons to bring up different texts and images.
  - **MINIMUM** Create a simple narrative in which you display at least 4 images on input and 4 snippets of text in order to provide context to that object. Follow the scaffolding for the code, but use your own assets and descriptions to create your own narrative. You will have to (1) modify the public variables on the *AppManager* GameObject and (2) import images as [sprites](https://docs.unity3d.com/Manual/Sprites.html) (to do that, drag and drop the image you want into Unity, then select it, and in the Inspector Window on the write, select *Sprite* in the dropdown menu for Texture Type, then click Apply). Once you have your image selected as a Sprite, you can add it to the *AppManager* GameObject's relevant field.
  - **EXTRA** Integrate audio/video files.

##### Lecture
- Augmented Reality, past, present and future
- Introduction to ARKit, Unity XR and IDEs

##### Technical
- ARKit and ARCore
- Build systems for iOS and Android
- Procedural instantiation and modification of GameObjects
- Importing Assets in Unity

***

#### Week 3 - Interaction Design

##### Readings
- [*The Medium is the Message*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/McLuhan_TheMediumIsTheMessage.pdf), Marshall McLuhan, Gingko Press, 2011, pp.18-35.
- [*Interaction Design*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Preece_InteractionDesign.pdf), Jenny Preece, Helen Sharp and Yvonne Rogers, Wiley and Sharp, 2019, pp. 20-27.
- [*Computers as Theater*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Laurel_ComputersAsTheater.pdf), Brenda Laurel, Addison-Wesley, 2014, pp.1-16.

##### Homework
- Develop an AR application which allows your user to position at least 8 different objects around the physical world.
  - **MINIMUM** The most important part of the homework this week is to be able to properly export a project from Unity into your device (iPhone or iPad). It is complicated the first time to set everything up, but if it has worked once, you're good to go for the rest of the semester!
  - **MINIMUM** The objects that you choose should tell a broader story through their relationship. Think of the features we discussed in class (when was it made, how was it made, where was it made, etc.), in order to choose an interesting set of relationships between objects. You can find some websites for 3D models in the [Resources](https://github.com/periode/augmenting-gallery/wiki/Resources) page.
  - **EXTRA** Implement an input for your user to place objects, and UI components to provide feedback and information.

##### Lecture
- Interaction design and interface design
- User Interfaces (UI) and User Experiences (UX)
- Technology and Media Studies

##### Technical
- UI and Canvas in Unity
- Event System and Touch Inputs
- ARKit Remote

***

#### Week 4 - Role of Museums

##### Readings
- [*Key Concepts of Museology*](https://icom.museum/wp-content/uploads/2018/07/Museologie_Anglais_BD.pdf), ed. André Desvallées and François Mairesse, Armand Colin, 2010, articles *Collection* pp. 26-28, *Exhibition* pp. 34-38, *Mediation* pp. 46-48, *Museum* pp.56-60, *Object* pp.61-64.
- [*The End of the Museum?*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Goodman_TheEndOfTheMuseum.pdf), Nelson Goodman, Journal of Aesthetic Education, University of Illinois Press, Summer 1985, pp.53-62.
- [*Museums in the Digital Age*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Bautista_MuseumsDigitalAge.pdf), Susanna Bautista, AltaMira Press, 2013, *Framing A Changing Museology In The Digital Age*, pp.7-30.

##### Homework
- Develop an application with ARKit using Canvas UI to place text and images around the physical space in order to constitute your own virtual museum. Think about what kind of museums exist. Is it about a particular craft? A particular country? A particular art movement? Is it text, images, models, sound? Do they inform the user about something that happened in the past? Do they talk about what might come in the future? Are they different voices? Different styles? Does it border on fiction, documentary or poetry?
  - **MINIMUM** Place five different texts and five different images.
  - **EXTRA** Use interactive UI elements (e.g. Button) to further your story once you've placed those objects.


##### Lecture
- The history and purpose of the museum
- The museum object, the object in the museum

##### Technical
- ARKit visualization and spatialization
- Unity Animation

***

#### Week 5 - Museum4Punkt0 I

##### Readings


- [*What Art Is and Where It Belongs*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Chan_WhatArtIs.pdf), Paul Chan, e-flux, 2009.
- [*The Poetics of Augmented Space*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Manovich_PoeticsOfAugmentedSpace.pdf), Lev Manovich, Journal of Visual Communication, 2006.
- [*Artefacts and the Meaning of Things*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Miller_Artefacts.pdf), Daniel Miller, Routledge, 1994, pp.396-147.

##### Homework
- Find a partner for the homework next week. Read through [the description of the homework](#week-6) and start developing a concept around it.
- - Post a photo of the image you chose on your blog.
- - Write a post explaining your thought process: What picture did you choose? What do you think it means? Why is it there? How do you intend to convey its message through augmented reality?

##### Lecture
- Art in space
- The purpose of the art gallery

##### Technical
- ARImage Anchor
- Unity Physics

***

#### Week 6 - Augmenting Objects

##### Readings
- [*What is an Exhibition?*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Filipovic_WhatIsAnExhibition.pdf), Elena Filipovic in *Ten Fundamental Questions of Curating*, ed. Jens Hoffman, Mousse Publishing, 2008.
- [*Show and Tell*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Storr_ShowAndTell.pdf), Robert Storr in *What Makes a Great Exhibition?*, Paul Marincola, Reaktion Books, 2007.

##### Homework
- Read the [ad/venture press release](https://github.com/periode/augmenting-gallery/blob/master/resources/ad-venture_press_release.pdf).

- Pick one artwork, either displayed in Saint Agnes, or the Academic Center. Develop an application with ARKit which recognizes, and is centered around this image. Populate it with interactable, multimedia content that relate to the image that you've chosen. Think in terms of *user-center*, or *visitor-center*. What is one supposed to learn/feel/retain/do when presented with this image? How can you use image, text, sound and objects to reinforce/redirect or subvert that message?
  - **MINIMUM** Use one AR Image Anchor.
  - **EXTRA** Use multiple AR Image Anchor, and weave a narrative thread between them.
- Write a blog post about your project, centered around these three questions:
  - **What** did you do? (description)
  - **Why** did you do it? (reasoning)
  - **How** did you do it? (design and development decisions)

##### Lecture
- Visit to Zönoteka, meeting with the curator and head of installation
- The art exhibition

##### Technical
- none

***

#### Week 7 - Augmenting Spaces

##### Readings
- [*Distinction*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Bourdieu_Distinction.pdf), Pierre Bourdieu, Distinction: Social Critique of Judgment of Taste, Introduction, MIT Press, 1984.
- [*Is a Museum a Factory?*](https://www.e-flux.com/journal/07/61390/is-a-museum-a-factory/), Hito Steyerl, e-flux, 2009.
- [*Publics and Counterpublics*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Warner_PublicsAndCounterPublics.pdf), Michael Warner, Quarterly Journal of Speech 88, 2002.

##### Homework
- Come up with a short draft of an idea for your gallery project, along with one or more pictures that you will use as ImageAnchors. Post it on your blog and be ready to talk about it in class.
- - What aspect of the exhibition do you want to highlight to the public? Which invisible parts do you relate to which visible parts?
- - Why do you think this aspect is more interesting than others?
- - How are you going to achieve it? Describe the broad technical details.

##### Lecture
- The sociology of art
- User experiences and user stories
- Group formation

##### Technical
- Unity Animations
- Unity SceneManagement

***

**SPRING BREAK**

**SPRING BREAK**

**SPRING BREAK**

***

#### Week 8 - Offline Museums

##### Readings
- [*Tlön, Uqbar, Orbis Tertius*](http://art.yale.edu/file_columns/0000/0066/borges.pdf), José Luis Borges, in Fictions, 1961.

##### Homework
- none

##### Lecture
- Meet at least once with your group and come up with a concrete idea. Come prepared to discuss and work on it in class.

##### Technical
- Work session

***

#### Week 9 - Online Museums

##### Project Presentation

**Project due**

##### Readings
- [*From Malraux's Imaginary Museum to the Virtual Museum*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Battro_VirtualMuseum.pdf), Antonia Battro in Museums in the Digital Age, ed. Ross Perry, Routledge, 2010, pp.136-147.

##### Homework
- Finish, polish and test your project!

##### Lecture
- Project review

##### Technical
- None

***

#### Week 10 - Museums and Education


##### Readings
- [*Museum Education*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/MuseumEducation.pdf), George E. Hein, in A Companion to Museum Studies, 2006, ch. 20, pp. 340-341.
- [*Art Education for A Change: Contemporary Issues and the Visual Arts*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Darts_Art_Education_Change.pdf), David Darts, Art Education vol. 59 pp. 6-12, 2006.

##### Homework
- Finish your gallery project and submit it on your blog.

##### Lecture
- The educational mission of museums
- Games for learning

##### Technical
- Beyond Unity, HTTP and APIs
- Accessing museums databases through Unity

***

#### Week 11 - Museum4Punkt0 II

##### Readings
- [*The Museum: A Refuge for Utopian Thought*](https://www.nyu.edu/classes/bkg/web/museutopia.pdf), Barbara Kirshenblatt-Gimblett, in *Die Unruhe der Kultur: Potentiale des Utopischen*, eds. Jörn Rusen, Michael Fehr, Annelie Ramsbrock, Velbruck Wissenschaft, 2004.
- [*Museum4Punkt0*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Glinka_Museum4Punkt0.pdf), Katrin Glink, in *ICOM*, vol 70, 2018.

##### Homework
- Modify the [API_Example](https://github.com/periode/augmenting-gallery/blob/master/code/API_Example.zip) project and:
- - replace the search term
- - display other information instead of/on top of the images
- - **EXTRA** make the objects that you display interactable.

##### Lecture
- Visit to Museum4punkt0

##### Technical
- none

***

### Week 12 - Art Galleries

# NO MEETING - INDIVIDUAL APPOINTMENTS WITH INSTRUCTOR

##### Readings
- None

##### Homework
- [Make an appointment](https://calendly.com/pierre-depaz/30min) with your instructor and your group to discuss your project idea and scope.
- Complete a first version of your [design document](https://github.com/periode/augmenting-gallery/blob/master/design_documents/template.md).
- Get in touch with the contact person at M4P0 regarding your project. Discuss your idea with them and see how they can help (assets, examples, code, reports, visitor studies, etc.).

##### Lecture
- None

##### Lecture
- None

***

#### Week 13 - Exhibiting Digital Artworks

##### Readings
- [*The “Virtual Museum”: New Perspectives For Museums To Present Object and Information Using the Internet as a Knowledge Base and Communication Systems*](https://saar.infowiss.net/projekte/museum/virtual_museum_isi98/), Werner Schweibenz, Internationalen Symposiums für Informationswissenschaft, 1998.
- [*Virtual museums, a survey and some issues for consideration*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Sylaiou_SurveyVirtualMuseum.pdf), Sylvia Sylaiou et. al., Journal of Cultural Heritage, 2009.

##### Homework
- Finalize your design document (due Friday 3/05)
- Start working on your technical prototype and come ready to discuss it in class.

##### Lecture
- The Virtual Museum
- Beyond the walls of the museum
- Internet and museums

##### Technical
- InDesign and Illustrator for documentation

***

#### Week 14 - Work Session

##### Readings
- [*Presenting and Preserving New Media*](http://www.neme.org/texts/preserving-new-media), Christiane Paul in *Digital Art*, Thames and Hudson, 2007.
- [*Collecting Experience: The Multiple Incarnations of Very Nervous System*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Muller_VeryNervousSystem.pdf), Lizzie Mueller, in *New Collecting: Exhibiting and Audiences after New Media Art*, Routledge, 2016.

##### Homework
- Make some progress on your prototype. Come ready to discuss it in class.

##### Lecture
- Digital technology as an artwork
- Exhibiting digital artworks
- Archiving and conserving digital artworks

##### Technical
- 3D scanning
- Photogrammetry

***

#### Week 15 - Final Presentations

##### Readings
- none

##### Homework
- Prepare your slides for in-person presentation.
- Prepare a one-page poster as a hand-out.

##### Lecture
- Course evaluations
- Trial presentations in Annette Löseke's class
- Presentation of projects

##### Technical
- none
