## Scripts
* Current state - PlayerControl.cs
* Movement functionality - PlayerMovement.cs

## Ignoring movement command
### When moving outside level boundaries
Player movement is constricted to boundaries of the level with 2d colliders.
To avoid jittery movement, OnCollisionEnter2D() method is called in PlayerMovement.cs
### When clicking on UI
 `EventSystem.current.IsPointerOverGameObject()`

## Controls
* **Move command** - left click/left click & hold -> move to target position.
* If player is currently locked in place (performing some action) -> remember target position & move once player is no longer locked in place.

