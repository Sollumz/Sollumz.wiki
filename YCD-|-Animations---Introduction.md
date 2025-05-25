### Note: The new wiki is at https://docs.sollumz.org/.
***

Finally, as one person said - after 5 years, Sollumz now officially supports animation Import and Export. But before we start making animations, lets take a look on how **.YCD** works.
***
**.YCD** is a Clip Dictionary that consists of two basic parts - Animations and Clips.

> Animation by it self cant be played, it doesn't mean anything to game, animation only tells game which bone or parameter has to be changed. Usually Rockstar merges several different actions into one animation. 

Lets breakdown `move_m@generic` Clip Dictionary. It has the following clips: 
* Idle
* Run
* Sprint

They're all use <ins>the same animation</ins>, how do they appear to look different then? The answer is Clip.
> Clip only contains metadata - used animations, tags (Particles, Sounds, IK), number of frames and duration.
Clip can consist of several animations with user-defined start / end frames.

So in `move_m@generic` case single animation looks like this:
* Frames 0:30 - Idle
* Frames 30:60 - Run
* Frames 60:90 - Sprint

Idle clip will define animation with start frame 0 and end frame 30, Run clip - 30:60 and so on.

Having this simple knowledge in mind will help you to create animation of any complexity.