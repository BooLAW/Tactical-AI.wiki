# Tactical-AI wiki!

## Introduction

## How to Start

1. **Action and Reaction:** In order to make a succesful AI for a game we have to consider how many this AI will be, to do that we need to know what our main character is able to do that will affect directly the NPCs, so if our main character is just able to deal damage with melee attacks our NPCs won't be affected by the "ATTACK" action of our player, let's see how this would simply be managed in our source code in a simple way.![Most Simple AI](http://imgur.com/L3Lxvtg.png)


2. **State Machines:** If you are new in creating AI state machines are a tool that will agilize and simplify that task, an Enemy AI could be simplified into for example 4 states: wander, attack, evade, and find aid.![FSM](http://imgur.com/OgHWyD8)
Translated to our code, the 4 states would be 4 functions that will be executed depending on the transition conditions, this transitions are the arrows that connect them, and in our code it will be statements (normally controlled also by functions).

How to use them in our game code, having a FSM(finite state machine) will let us to only call the correct function in every game Update(), and call the transition function in the PreUpdate(), the idea is that this transition function should give us information about which state function the FSM will use in the following frame. 


## Interesting Links:

[State Machines Article](https://gamedevelopment.tutsplus.com/tutorials/finite-state-machines-theory-and-implementation--gamedev-11867)

[Demo of a GOAP AI System](https://gamedevelopment.tutsplus.com/tutorials/goal-oriented-action-planning-for-a-smarter-ai--cms-20793)

[Article that talks about State Machines](https://www.gamedev.net/resources/_/technical/artificial-intelligence/a-practical-guide-to-building-a-complete-game-a-r784)

[Advanced Article for Strategical and Tactical AI](http://www.cse.scu.edu/~tschwarz/COEN129/PPT/Tactical%20and%20Strategical%20AI.pdf)
