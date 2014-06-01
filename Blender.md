Blender hacks
=============
:date: May 2014
:author: Ichthyostega

_This is a clone from Blender upstream git -- for experiments, extensions, patches_

Improving the 2D stabilisator function
--------------------------------------

Recently I tried to use Blender to prepare some video shots for editing. +

While generally speaking the tracker component of Blender is very powerful and opens endles possiblities,
I found the 2D stabilisation support somewhat lacking.

Problems
~~~~~~~~
- unpredictable bumpiness of the translation stabilisation, which just doesn't go away, even when
  adding several tracks with carefully chosen layout
- the canvas does not adapt, which makes it near impossible to deal with sidewise tracking or
  panning shots
- tracks with later onset and gaps cause hard to understand problems
- rotation stabilsation works only in a ``clean laboratory'' setup, but is unusable when
  it's needed most.

  * only a single track can be used to control rotation
  * this track doesn't pick up the angular movements in a correct way
  * when the tracking marker moves in the sky or floor area, unpredictable jumps can happen
  * when any track starts at a differing position, the rotation compensation flounders completely,
    flipping the fram upside down

A closer investigation of the Blender source code indicated some problems with the current implementation.

- so called ``median'' actually uses just two _outlier_ tracks and thus throws away most of the
  information
- ``median'' behaves instable and depends on the track configuration
- the rotation stabilisation support is added after the fact and does not integrate well with
  the rest of the code structure; this might explain why there is only one rotation track
- the well known ``acustangens formula'' is used without proper handling of the definition range
- the rotation is measured at the unfortunate ``median'' location (probably with the intention
  of using something like a weight center of tracking positions), but the determined angle
  is applied in the frame center, which leads to wrong positions and spurions movements
  basically almost everywhere in the frame.
  all but a single point in the frame

