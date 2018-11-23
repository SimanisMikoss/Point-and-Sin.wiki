### Mouse click
Detected by DetectPlayerInteraction.cs

### Mouse hover
Detected by DetectPlayerInteraction.cs

### Melee attack
Handled mainly by PlayerController.cs:
1. Listen to right mouse input - if current active ability is MeleeSword, call next method
2. Lock movement and play attack animation
3. If enemy is within melee range, deal damage

Legacy:
* PlayerEnemyDetector.cs
* DetectPlayerInteraction.cs