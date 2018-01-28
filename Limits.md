# PowerSign Limits
You can create custom limits for players to create PowerSigns.<br><br>
**Important:**
- You need a permission system such as PermissionsEX to use this
- OPs always bypass all limits
- If the player is in multiple groups, the group with the higher limit is preferred
- If the player has multiple limit permissions, the permission with the higher limit is preferred

<br>There are currently 2 ways to create new limits:
### 1. **Group Limits:**
Groups can be created and configured in the **config.yml**. Example configuration: 
```yaml
limit:
  default: 5
  vip: 10
  mvp: 25
  admin: -1
```
- ``default``, ``vip``, ``mvp``, ``admin`` are our groups in this example. 
- The number behind the group name equals the number of PowerSigns that can be created by a player in the group. 
- In this instance, VIP's can create 10 PowerSigns.
- To add a player to the group ``vip``, give players the permission ``powersigns.limit.vip``
- Every player is in the group ``default``
- ``-1`` = no limit

### 2. **Player Limits:**
This way allows you to directly define the amount of PowerSigns a player can have with 1 single permission.<br>
Generally: ``powersigns.limit.#``<br>
Example: ``powersigns.limit.3`` - Player can create 3 PowerSigns

- **This player permission is always prioritized over the group permission**