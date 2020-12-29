# Introduction
Humanoid animations need states for movement, combat and difference for weapon types. Animations in this stage of the development is to be implemented around the staffing needs meaning external tools/libraries are required. This system has in mind the idea that each animation is separate and therefore layers in Unity probably will not work as effectively. The aims are the same as a system which would be created if bespoke animations were created.

# Aims
- To allow the Player Behaviour to activate any animation based on inputs either directly or indirectly
- To allow the Player Behaviour to detect which animation is currently playing
- To play animations automatically with velocity such as idle, walking and running

# Method
## Basics
When using libraries such as Mixamo they separate the animations and tend to use all the elements on a given animation. This means layering and expecting these to work together will not work. The constraint is that animation is required for greenlight and yet creating bespoke animations would take away from the project. The method therefore is to instead use the variables to make it seem as though there is layering when in fact there is not.

We should arrange the animations such that changing weapons can interrupt and cause the animation of attack to stop if it is in that state.

# Tasks

# Risks