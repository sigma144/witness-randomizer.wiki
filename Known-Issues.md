# Randomizer Freezing

I have found that there are a number of seeds that cause the randomizer to freeze. (One freezing issue has been fixed in 1.0.6) If this happens, close both the game and randomizer, restart them, and try again.

# Game Crashing

Occasionally, something might go wrong and the game might crash. If this happens, reload the game and randomize again. It should put you very close to where you were when it crashed.

# Normal Difficulty

## Desert
<details>
<summary>Outside rotating panel: It seems to move faster than usual.</summary>
This was done to reduce waiting time. If you have trouble getting to the right perspective quick enough, activate the rotation control from a distance.
</details>

## Jungle
<details>
<summary>Dot puzzles: The wall was popped up even though I didn't solve the previous puzzles.</summary>
Since the previous puzzles aren't randomized, I popped the wall up ahead of time so that you can skip them.
</details>

## Keep
<details>
<summary>Last puzzle: I solved it, but the laser didn't turn on.</summary>
You must also solve the pressure plate side.
</details>
<details>
<summary>Last puzzle: I understand the puzzle, but the correct path isn't a valid solution.</summary>
There must be an alternate solution to one of the other puzzles that would result in a correct path.
</details>

## Mountain
(None)

## Quarry
<details>
<summary>Multi-eraser puzzle: The erasers aren't erasing all the symbols.</summary>
Multiple erasers have weird behavior in The Witness. However, there is a consistent solution. Check the "Hints" wiki page if you can't figure out what to do.
</details>

## Swamp
<details>
<summary>Negative Poly Puzzles: The game sometimes won't accept a solution even though it should be correct.</summary>
The game won't accept any solution that requires polyominoes to extend past the edges of the grid. Find a solution that allows all polyominoes to stay inside the grid. The algorithm that generates these types of puzzles should guarantee that such a solution exists.
[[https://github.com/sigma144/witness-randomizer/blob/master/polyex.png]]
</details>

## Symmetry
<details>
<summary>Last puzzle before the laser: The symmetry doesn't seem right.</summary>
This puzzle throws a curveball, just like in the original game.
</details>

## Town
<details>
<summary>Church Star Door: When I solved it, the door didn't open.</summary>
This is because the perspective puzzle behind it isn't randomized. So instead, I just had the church door directly turn on the wire to the tower.
</details>
<details>
<summary>Red glare panel: Solving it did nothing.</summary>
The door was already opened for you, since none of the puzzles in that series are randomized.
</details>

## Treehouse
(None)

## Tutorial
(None)

## Vaults
(None)




# Expert Difficulty

## Desert
<details>
<summary>Outside rotating panel: It seems to move faster than usual.</summary>
This was done to reduce waiting time. If you have trouble getting to the right perspective quick enough, activate the rotation control from a distance.
</details>

## Jungle
<details>
<summary>Dot puzzles: The wall was popped up even though I didn't solve the previous puzzles.</summary>
Since the previous puzzles aren't randomized, I popped the wall up ahead of time so that you can skip them.
</details>

## Keep
<details>
<summary>Purple Pressure Plates: The only valid solution requires passing through an obstructed edge.</summary>
This is intentional. You'll need to think outside the box to progress.
</details>
<details>
<summary>Green Pressure Plates: The only valid solution is not doable because of having to step on a certain edge when entering the grid.</summary>
This is intentional. You'll need to think outside the box to progress.
</details>
<details>
<summary>Blue Pressure Plates: The symmetry isn't working.</summary>
I removed the symmetry for this puzzle.
</details>
<details>
<summary>Last puzzle: When I got to the top, the panel wasn't turned on.</summary>
You must solve all four pressure plate puzzles for the panel to activate.

*NOTE: A bug causing the panel to not activate when it is supposed to has been patched in version 1.0.1. If you are using version 1.0, please download the latest release and verify the issue still exists before continuing with any of the steps below.*

If you're certain you solved all four of them correctly and the panel still won't turn on, perform the following steps:

1. Close and reopen the game.

2. Reset and solve the blue puzzle the normal way.

3. Climb the tower and solve the laser puzzle the normal way.

4. Re-randomize. 
</details>
<details>
<summary>Last puzzle: I solved it, but the laser didn't turn on.</summary>
You must also solve the pressure plate side.
</details>
<details>
<summary>Last puzzle: I understand the puzzle, but the correct path isn't a valid solution.</summary>
There must be an alternate solution to one of the other puzzles that would result in a correct path.
</details>

## Mountain
<details>
<summary>Dual Bridge Puzzle: I erased my bridge and got stranded on the other side.</summary>
The puzzle is solvable from that side.
</details>
<details>
<summary>Mountain Floor: Discontinuous shapes don't work.</summary>
I don't know how to fix this. However, the intended solution shouldn't require discontinuous shapes.
</details>

## Quarry
<details>
<summary>Triangle Puzzles: The triangles don't disappear when they are erased.</summary>
I don't know why this happens. However, the game will still treat the triangles as erased.
</details>

## Swamp
<details>
<summary>Negative Poly Puzzles: The game sometimes won't accept a solution even though it should be correct.</summary>
The game won't accept any solution that requires polyominoes to extend past the edges of the grid. Find a solution that allows all polyominoes to stay inside the grid. The process that generates these types of puzzles should guarantee that such a solution exists.
[[https://github.com/sigma144/witness-randomizer/blob/master/polyex.png]]
</details>

## Symmetry
<details>
<summary>Glass factory symmetry: One puzzle doesn't accept my solution for some reason.</summary>
There is a reason for this. Check the "Hints" wiki page for more information.
</details>

## Town
<details>
<summary>Yellow Glass Door: When I solved it, the door didn't open.</summary>
This is intentional. In expert mode, the church star door opens the yellow glass door.
</details>
<details>
<summary>The tower door connected to the perspective puzzle won't open.</summary>
You have to solve the RGB room in the other building.
</details>
<details>
<summary>Red glare panel: Solving it did nothing.</summary>
The door was already opened for you, since none of the puzzles in that series are randomized.
</details>

## Treehouse
<details>
<summary>Orange bridge: One of the panels didn't turn on.</summary>
This is intentional. However, there is still a way to get to the laser. The panel will turn itself on when you activate the laser.
</details>

## Tutorial
<details>
<summary>Two-exit puzzle: One of the exits seems inaccessible.</summary>
There is a special trick to getting out of the tutorial area on expert mode. See the "Hints" wiki page if you are still stuck.
</details>

## Vaults
<details>
<summary>Shipwreck: The dot sizes seem to make this puzzle impossible.</summary>
The puzzle is still possible. Check the "Hints" wiki page for more information.
</details>

# Known Problem Seeds

These seeds cause problems in the current version and cannot be used until I fix the underlying issues.

This is not a comprehensive list - there are probably many more seeds with the same issues.

**Normal:** 6933, 7224 (infinite loop after jungle puzzles)

**Expert:** 16580 (infinite loop after jungle puzzles)