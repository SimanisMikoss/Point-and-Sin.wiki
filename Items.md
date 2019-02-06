## Properties
Possible item names, stats are stored in ItemGenerator.cs.
When a new item is created, these properties are then stored in Item class.

## Dropping

When enemy receives fatal damage, EnemyController.Die() function is called which in turn calls the method that handles item dropping. The method called depends on the enemy type.

* Regular enemies (succubi) - roll chance to drop a regular item
* Minibosses (lesser skull clerics) - roll a chance to drop a unique item. If the roll fails, a roll for a regular item is made.

### Drop chance

Drop chances of common and unique items are stored in PlayerData.cs.
If it is known that a unique item will drop, the specific unique is rolled based on the drop chances in UniqueItemProperties.cs

Special (unique) items can only drop in brutal mode from the Skull minibosses
![Imgur](https://i.imgur.com/rQc2JtF.png)
