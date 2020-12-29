# Introduction
Humanoid animations need states for movement, combat and difference for weapon types. Animations in this stage of the development is to be implemented around the staffing needs meaning external tools/libraries are required. This system has in mind the idea that each animation is separate and therefore layers in Unity probably will not work as effectively. The aims are the same as a system which would be created if bespoke animations were created.

# Aims
- To allow the Player Behaviour to activate any animation based on inputs either directly or indirectly
- To allow the Player Behaviour to detect which animation is currently playing
- To play animations automatically with velocity such as idle, walking and running

# Method
## Basics
When using libraries such as Mixamo they separate the animations and tend to use all the elements on a given animation. This means layering and expecting these to work together will not work without some modification. The constraint is that animation is required for greenlight and yet creating bespoke animations would take away from the project. The method therefore is to instead use the variables to make it seem as though there is layering when in fact there is not.

We should arrange the animations such that changing weapons can interrupt and cause the animation of attack to stop if it is in that state. This can be achieved with the Any State and then an interrupt true set on the parameters.

## Parameters
### Integers
- HandState: Set to an Enum (EAnimationHandState)
- StanceState: Set to an Enum (EAnimationStanceState)

### Floats
- Velocity: Set each fixed frame to the velocity of the character as to automatically move them between animations

### Triggers
- TriggerSheath: Triggers the player to Sheath their weapon
- TriggerUnsheath: Triggers the player to Unsheath their weapon
- TriggerJumping: Triggers the player to Jumping animation
- TriggerImpactLite: Triggers the player impact lite animation
- TriggerImpactHeavy: Triggers the player impact heavy animation
- TriggerDeath: Triggers the player death animation
- TriggerAttackStrike: Triggers a strike attack
- TriggerAttackInFront: Triggers an attack which would affect an area in front of them
- TriggerAttackSpinAttack: Triggers an attack which has a big area of attack
- TriggerJumpAttack: Triggers a jump attack

## Layers
These are in order of priority, for example a transform on the first one would be taken oven a transform on the second.

1. Crouch Movement: Movement whilst crouched. This is setup first so that you can have attacks untouched other than the legs below and yet have them work whilst crouched.
2. Stood Movement: Movement whilst stood.



# Tasks

# Risks