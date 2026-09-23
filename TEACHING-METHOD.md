# A relationship-first way to teach a 3×3 cube

## The central loop

**Identify the piece → locate its home → predict the move → make the move → inspect the side effects → restore borrowed pieces.**

Avoid starting with six colored faces. Start with the physical pieces that make the faces. The mental model should be “this connected object is traveling to its unique address,” not “I need more white stickers together.”

The app’s visuals form a coordinated explanation: the solid cube preserves physical intuition; the unfolded net reveals hidden surfaces; the movement circles reduce one turn to a small, readable permutation.

## Lesson sequence

### 1. Centers are addresses

Ask the learner to identify the home of a two-color edge using the two matching centers. Ask the same question for a corner using three centers. Turn a face and ask which of those reference points changed position.

Success: the learner can identify an edge or corner’s destination without relying on its current location.

### 2. One physical piece can appear on several faces

Select a corner. Compare its three circled stickers in the flat view with the same corner in separated-piece mode. Explain that the net has cut the drawing of the surface, not the physical corner.

Success: the learner tracks all stickers of a piece together rather than reasoning about an isolated sticker.

### 3. A face turn has a predictable motion pattern

Use the circular view to separate the four-edge loop from the four-corner loop. Predict a selected piece’s next position before committing a turn. Reverse the turn and inspect the result. Compare a half-turn with two quarter-turns.

Success: the learner knows which pieces are affected, which stay still, and how reversing direction reverses the route.

### 4. Round trips can have a small net effect

The four-phase demonstration makes one trip, changes the shared area, reverses the trip, and reverses the change. It changes exactly three corners and restores the other 17 movable pieces. In the intermediate frames, more pieces are disturbed.

The teaching point is not to memorize the eight turns. It is to see why “undoing the first trip” need not undo the entire effect when the shared area has changed in between.

Success: the learner distinguishes temporary damage from the net effect at an action boundary.

### 5. Build a cross that matches both colors

In the prepared example, white edges are lined up over matching side centers. Half-turns carry them down. Inspect the side colors as well as the white cross.

Success: the learner can explain why a white cross with mismatched side colors is not yet a solved cross.

### 6. Insert a corner through working space

Use the top layer to bring the target to an opening. Close the side that was opened. Follow the target’s three-color identity and the cross pieces that return at the end of the action.

Success: the learner can state the destination, the working area, and the restoration checkpoint before replaying the example.

### 7. Fit the middle edges

Select an edge without white or yellow. Identify its two side centers. Follow the transfer into its slot, then verify that the whole first layer has returned.

Success: the learner can identify which edges belong in the middle and why the working layer can be used without permanently abandoning earlier work.

### 8. Separate facing from position; finish with cycles

A piece can occupy its home but be flipped or twisted. A yellow face can look complete while its side colors are wrong. The full solve coach therefore handles facing and placement as separate goals. The prepared final example cycles three edges while restoring everything else.

Success: the learner checks both position and orientation, and does not mistake a completed color face for a completed layer.

### 9. Complete a solve, then reduce the help

Run the goal-based coach. Start by playing one complete action at a time. On the next solve, preview a turn, state a prediction, then commit it. Later, pause at action boundaries and explain what was restored before advancing.

The final transfer test belongs in Explore: can the learner identify a target, construct a useful local route, and use undo to study a failed prediction? Finishing a guided route alone is not a sufficient test of independent mastery.

## Instructor prompts

Use a small number of repeated questions rather than a growing vocabulary of algorithms:

- “Which whole piece are we moving, and where is its unique home?”
- “What else will this turn move, and what stays still?”
- “Where is our working space?”
- “At what point will the borrowed pieces come back?”

A useful wrong answer is an opportunity to compare the predicted route to the actual route. Preview and undo make this comparison inexpensive and reversible.

## What the coach guarantees at a checkpoint

Completed sections are protected at the end of the complete action, not after every individual turn. The state counter may decrease during an insertion. That is expected. Do not imply that preserving every solved piece after every single move is generally possible.

The coach’s phases are: matched white cross, white corners, middle edges, yellow-edge orientation, yellow-corner orientation, corner placement, and edge placement. Earlier goals are restored at each applicable action boundary. A short sequence may help several pieces at once.

## Design boundaries

This approach removes required notation memorization by keeping the move sequence external and visible. It does not remove the need for procedural understanding, practice, or structured multi-turn operations. The last-layer coach includes such operations rather than pretending that every last-layer case is a one-turn intuitive fix.

The commutator lesson is conceptually related to Ryan Heise’s explanation of limited net effects from reversible sequences. The full layered coach in this prototype is not a complete implementation of Heise’s separate solving method. Sources are linked in the app and README.
