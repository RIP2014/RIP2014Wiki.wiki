(Idea rough draft)

# Domain

Dwarf fortress is a game centered around the construction of fortresses for
dwarves and managing the actions within such as food production, burrow
building, military expansion, and fending off any creatures hostile to the
fortress.
As such it results in cases where a large number of units exist on a complex
and mutable map which is filled with an even larger number of items.
For older fortresses this can result in a game failure stated named 'FPS
death' where the game grinds to an unplayably slow speed due to the
computation needed to advance the simulation each tick.
By and large this FPS death is attributed to the time needed to establish
pathing and the fact that all pathing is done on a single thread.

To give an idea of the scale of this game, a fortress is composed of:
- sections of 48x48 tiles
- each z level by default has 4x4 of these sections
- each map can easily have over 100 z levels
- with time a fortress can easily have 200 independent friendly units
- a single siege of the fortress can add 80 unfriendly units
- 100s to thousands of items can build up on the map which can be needed to
  satisfy individual requirements or jobs issued to friendly units

so, ~2^21 possible tiles exist in a map and the player is free to construct
whatever maze they want on this.
Current pathing at the time of the last interview with the developer indicated
that only direct A* was used to calculate per creature paths.

links if this is confusing:
- example map:   http://www.mkv25.net/dfma/map-4547-flarechannel
- game homepage: http://www.bay12games.com/dwarves/

#Applied Method

To reduce the cost of this pathing, it is proposed to investigate a
hierarchical graph segmentation robust to topological changes which can be
used to solve an initial portion of the pathing problem for the creatures
without loss of accuracy.
As these graphs that the creatures exist in are composed of outside/cave
areas, halls, and rooms segmenting the graph into these key features should
provide a means of organizing the graph into a more regular structure.
Additionally there is past work in the area of defining graph segmentation with
approximately equal area and low mincuts between segments.
If the technique permits fast recalculation or considers dynamic graph
changes, then this would allow for the construction of a precomputed path for
a coarse graph from which low level pathing could use to avoid dead end
pathways.

#Rough Plan of Work

- For this work several maps will be extracted from the public archives.
- A set of jobs will be identified.
- A* will be run on these jobs
- A hierarchical graph segmentation and preplanning will be done
- A* will be run on the hierarchical graph for improved performance
- The graph will be pseudo-randomly altered
- The segmentation will be corrected
- A* will be rerun to verify correctness

The cost of the graph segmentation and graph resegmentation will then be
compared to the gains made by running A* on the new graph representation.
There appears to be the possibility for novel work in the graph resegmentation,
though that may be due to a currently insufficient literature review.

#General Notes

So, in order to do this a bunch of research has to be done into the various segmentation algorithms out there.
A number of them are going to be just too expensive to run and they don't adapt well to changes.
For this to be a complete proposal a few methods have to be identified and so far I haven't identified anything that will exploit the 3D grid that the graph exists on all that well, so this may need some odd fusion of existing techniques.
Search for waypoint selection if you want a good starting point that relates a bit more closely to the domain (though most examples there assume that everything lies on a plane with polygon obstacles).

I would not recommend this project to individuals who have limited background in graph theory as that's the primary meat of the idea.