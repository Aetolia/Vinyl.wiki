# Introduction
Mixamo is animation library which is free to use in our project. It only requires we take the fbx files, import them and then export the animations. The assets we use within our project do not perfectly fit within Mixamo but almost do (there are a few settings) and this page will walk you through the process. Mixamo is only for humanoids so do not look for animal based creatures.

# Mixamo Website
 1. Go to this link: [mixamo.com](https://www.mixamo.com/) to visit the site
 2. Use the login information provided to login to this site.
 3. If a model is not uploaded, then upload the model contained here within the project: **Assets\Imports\PolygonPrototype\SK_Character_Male_Face_01.fbx**
 4. Once upload hit next as the default rigging is correct
 5. Select an animation from the options on the left
 6. Ensure the animation is played "In Place" using the options on the right
 7. Download the animation
 8. In the options the box should look as below:
[![Download options](https://i.imgur.com/uzxYCyi.png)](https://i.imgur.com/uzxYCyi.png)

[![Guide on Mixamo](https://i.imgur.com/Eb3rNQx.png)](https://i.imgur.com/Eb3rNQx.png)

# Integration with Unity
 1. Take the file and add it to the project within an animation folder, it should be an FBX file.
 2. Click on the file and observe the properties. Under Rig -> Animation Type -> Humanoid. Then select apply.
 3. Under Configure -> Head -> Jaw. Set it to None.
 4. Under Configure -> Left Hand
   i. Set Little Proximal -> Set it to None.
   ii. Set Little Intermediate -> Set it to None.
   iii. Set Little Distal -> Set it to None.
   iv. Set Middle Proximal -> Set it to Finger_01**_l**
   v. Set Middle Intermediate -> Set it to Finger_02**_l**
   vi. Set Middle Distal -> Set it to Finger_03**_l**
 5. Repeat step 4 with the right hand however set the fingers to **_r** not **_l**
 6. Click Apply then Done
 7. Under Animation in the Properties of the FBX
 8. Change the clip from maximo.com to whatever name suits the animation
 9. Tick "Loop Time" at the top
 10. Tick bake into pose under Rotation, Position and Position (XZ).
 11. Click Apply
 12. Open the Animator Window with the body you'd like to animate (assuming it has a controller)
 13. Drag the FBX Animation on to the Animator and use as you would normally.

[![How the Animator should look](https://i.imgur.com/AOrH8PR.png)](https://i.imgur.com/AOrH8PR.png)

# Links
[How to animate a character with Mixamo for Unity - (Tutorial) by #SyntyStudios](https://www.youtube.com/watch?v=9H0aJhKSlEQ&ab_channel=syntystudios)