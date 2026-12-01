# GDIM 31 Final: 2D
## Devlogs
### Milestone 1
One technical problem I encountered while developing my game was that the items moved upward instead of falling down when I entered Play Mode. I initially thought there was a problem with gravity, so I checked the Rigidbody2D components of the items, including their Gravity Scale and Mass. I also checked the Transform positions and the Kickable script to understand whether the problem was related to physics settings or the force applied to the items.
To solve this problem, I undid my recent changes and checked the settings again. I made sure the Rigidbody2D components were set to Dynamic with a Gravity Scale of 1. I also adjusted the items’ positions and tested the game again. After restoring the settings, the items behaved normally. This experience helped me understand how Rigidbody2D, gravity, and object positions affect the movement of GameObjects in Unity.

### Milestone 2
One technical problem I encountered was that the player’s score was only displayed at the end of the game. I wanted players to see how many common, uncommon, and rare items they had kicked during gameplay. I first checked the GameController class and found that it already tracked the number of items in each rarity category. However, the UpdatePointsText() method in the HUD class was empty.
To solve this problem, I added three serialized TMP_Text variables to the HUD class and completed the UpdatePointsText() method to update each rarity counter. I then created three TextMeshPro objects in Unity and assigned them to the corresponding fields in the Inspector. After testing the system, I added more kickable items to make the game more interesting. I kicked three common items, two uncommon items, and two rare items, and the final score correctly displayed 13 points. This process helped me understand how scripts communicate with UI components and update information during gameplay.

## Playtesting Reports
### Milestone 1
#### Report 1
The game was enjoyable, and the character movement felt smooth. The controls were simple and easy to learn.
Bug: No bugs found during playtesting.
#### Report 2
I really liked the decorations and the overall visual design of the game. The environment was creative and made the game more enjoyable.
Bug: No bugs found during playtesting.

### Milestone 2
#### Report 1
The game was fun to play, and the kicking mechanic worked properly. However, I noticed a problem with the cat's kicking animation. 
Bug: The cat doesn't lift its leg when kciking, even though the items can still explode. The kicking animation doesn't match the player's action.
#### Report 2
I have a good experience playing the game. The controls were easy to use, and everything worked as expected.
Bug: None.

## Open-Source Assets
- [Interior sprites](https://rcpstd.itch.io/interior-tileset-asset-pack-16x16)
- [Ninja cat sprites](https://opengameart.org/content/cat-fighter-sprite-sheet)
- [Food sprites](https://ghostpixxells.itch.io/pixelfood)
- [More food and item sprites](https://ipixl.itch.io/pixel-art-items-part-1)