## Scripts
* Current state - PlayerControl.cs
* Movement functionality - PlayerMovement.cs

## Ignoring movement command

### When clicking on UI
 `EventSystem.current.IsPointerOverGameObject()`

## Controls
* **Move command** - left click/left click & hold -> move to target position.
* If player is currently locked in place (performing some action) -> remember target position & move once player is no longer locked in place.

