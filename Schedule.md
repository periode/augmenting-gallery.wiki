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
- [10 - Museums, Publics and Education](#week-10---museums-publics-and-education) - 15/04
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
- [*A Cultural Approach to Interaction Design*](https://github.com/NYUAD-IM/Comm-Lab/blob/master/Assets/Readings/InventingTheMedium_JanetMurray.pdf), Janet Murray, MIT Press, 2011.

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

#### Week 4 - Augmenting Objects

##### Readings

- [*Artefacts and the Meaning of Things*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Miller_Artefacts.pdf), Daniel Miller, Routledge, 1994, pp.396-147.
- [*What is an Exhibition?*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Filipovic_WhatIsAnExhibition.pdf), Elena Filipovic in *Ten Fundamental Questions of Curating*, ed. Jens Hoffman, Mousse Publishing, 2008.
- [*Doing Cultural Studies: The Story of the Sony Walkman*](), Paul Du Gay and Stuart Hall, 

##### Homework
- Develop an application with ARKit using Canvas UI to place text and images around the physical space in order to constitute your own virtual museum. Think about what kind of museums exist. Is it about a particular craft? A particular country? A particular art movement? Is it text, images, models, sound? Do they inform the user about something that happened in the past? Do they talk about what might come in the future? Are they different voices? Different styles? Does it border on fiction, documentary or poetry?
  - **MINIMUM** Place five different texts and five different images.
  - **EXTRA** Use interactive UI elements (e.g. Button) to further your story once you've placed those objects.

##### Lecture
- The object
- The art-object
- The display

##### Technical
- ARKit visualization and spatialization
- Unity Animation

***

#### Week 5 - Augmenting Spaces

##### Readings

- [*The Poetics of Augmented Space*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Manovich_PoeticsOfAugmentedSpace.pdf), Lev Manovich, Journal of Visual Communication, 2006.
- [*The Street as A Platform 2050*](https://medium.com/butwhatwasthequestion/the-street-as-platform-2050-98bbb81016f4), Dan Hill, Medium.com,  2016.
- [*Situated Computing*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Gero_Situated_Computing.pdf), John S. Gero, University of Sidney, 2006.

##### Homework
- tbd.

##### Lecture
- Augmented Spaces
- Spatial Computing
- Smart environments

##### Technical
- tbd.

***

#### Week 6 - Museum4Punkt0 I

##### Readings

- [*Museum4Punkt0*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Glinka_Museum4Punkt0.pdf), Katrin Glinka, in *ICOM*, vol. 70, 2018.

##### Homework

- none

##### Lecture

- Visit to the Museum4Punkt0 offices.

##### Technical
- none

***

#### Week 7 - Role of Museums

##### Readings
- [*Key Concepts of Museology*](https://icom.museum/wp-content/uploads/2018/07/Museologie_Anglais_BD.pdf), ed. André Desvallées and François Mairesse, Armand Colin, 2010, articles *Collection* pp. 26-28, *Exhibition* pp. 34-38, *Mediation* pp. 46-48, *Museum* pp.56-60, *Object* pp.61-64.
- [*The End of the Museum?*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Goodman_TheEndOfTheMuseum.pdf), Nelson Goodman, Journal of Aesthetic Education, University of Illinois Press, Summer 1985, pp.53-62.
- [*Museums in the Digital Age*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Bautista_MuseumsDigitalAge.pdf), Susanna Bautista, AltaMira Press, 2013, *Framing A Changing Museology In The Digital Age*, pp.7-30.

##### Homework
- Select a couple of ideas presented by M4P0. Blog about it.

##### Lecture
- The history and role of museums
- The museum object, the object in the museum
- The place of technology in museums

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

- [*The Library of Babel*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Borges_Library_of_Babel.pdf), José Luis Borges, in Fictions, 1961.

##### Homework
- none

##### Lecture
- The different spaces of a museum
- Guides in museums
- Walking and orientations

##### Technical
- Work session

***

#### Week 9 - Online Museums

##### Readings
- [*From Malraux's Imaginary Museum to the Virtual Museum*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Battro_VirtualMuseum.pdf), Antonia Battro in Museums in the Digital Age, ed. Ross Perry, Routledge, 2010, pp.136-147.

##### Homework
- 

##### Lecture
- 

##### Technical
- None

***

#### Week 10 - Museums, Publics and Education

##### Readings
- [*Museum Education*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/MuseumEducation.pdf), George E. Hein, in A Companion to Museum Studies, 2006, ch. 20, pp. 340-341.
- [*Distinction*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Bourdieu_Distinction.pdf), Pierre Bourdieu, Distinction: Social Critique of Judgment of Taste, Introduction, MIT Press, 1984.

##### Homework
- Finish your gallery project and submit it on your blog.

##### Lecture
- The educational mission of museums
- The social mission of museums

##### Technical
- Beyond Unity, HTTP and APIs
- Accessing museums databases through Unity

***

#### Week 11 - Museum4Punkt0 II

##### Readings
- [*The Museum: A Refuge for Utopian Thought*](https://www.nyu.edu/classes/bkg/web/museutopia.pdf), Barbara Kirshenblatt-Gimblett, in *Die Unruhe der Kultur: Potentiale des Utopischen*, eds. Jörn Rusen, Michael Fehr, Annelie Ramsbrock, Velbruck Wissenschaft, 2004.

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

##### Readings
- [*Show and Tell*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/Storr_ShowAndTell.pdf), Robert Storr in *What Makes a Great Exhibition?*, Paul Marincola, Reaktion Books, 2007.
- [*Inside The White Cube*](https://github.com/periode/augmenting-gallery/blob/master/resources/readings/ODoherty_Brian_Inside_the_White_Cube_The_Ideology_of_the_Gallery_Space_Chap_1.pdf), Brian O'Doherty, University of California Press, 1999, pp. 13-34 (Chap. 1).

##### Homework

- Complete a first version of your [design document](https://github.com/periode/augmenting-gallery/blob/master/design_documents/template.md).
- Get in touch with the contact person at M4P0 regarding your project. Discuss your idea with them and see how they can help (assets, examples, code, reports, visitor studies, etc.).

##### Lecture
- The history of the art gallery
- Modern vs. Contemporary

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
