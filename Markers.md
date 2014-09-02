Here is a list of all the various markers you'll see in Creation Kit.

- `xMarker` = Mark a specific location such as to tell an NPC where to stand
- `xMarkerHeading` = Mark a specific location with a specific direction such as to tell an NPC where to stand and in which direction to look
- `xMarkerActivator` = Link a bunch of objects such that when the marker is activated, all of its linked objects are activated
- `CollisionMarker` = An invisible wall that the player can not go through.  These are used to prevent the player from accessing a certain area before a certain portion of a quest has been completed, or to prevent the player from accidentally getting into an area where she would get stuck, etc.
- `PatrolIdleMarker` = A location for an NPC on patrol to stop and look around

![idle marker](https://cloud.githubusercontent.com/assets/1313618/4113702/bb4303dc-3254-11e4-8df8-acbdf1addd23.PNG)
- Sound Marker = The location where a certain ambient sound will emanate from.

![sound marker](https://cloud.githubusercontent.com/assets/1313618/4113701/bb3fc884-3254-11e4-88b0-536e365271c1.PNG)
- Leveled Monster Marker = The location a leveled monster will spawn at.

![leveled monster marker](https://cloud.githubusercontent.com/assets/1313618/4113703/bb49d7ac-3254-11e4-93c7-ad974caa022c.PNG)
- Enable Parent = Set an object to match the enabled/disabled setting of another object.  In the below example, the leek object's enable parent is the barrel, so it will be enabled and disabled whenever the barrel is.

![enable parent](https://cloud.githubusercontent.com/assets/1313618/4113205/1ae0263e-3247-11e4-92bc-ef3042696c5e.PNG)
- Critter Spawn Markers = Locations for bugs to spawn.  See `critterSpawnPond`* and `critterSpawnInsects`*.

![critter spawn](https://cloud.githubusercontent.com/assets/1313618/4113751/6b70c90a-3256-11e4-9e06-94a70bbae0e0.PNG)
![critter spawn](https://cloud.githubusercontent.com/assets/1313618/4113750/6b6b93b8-3256-11e4-9a87-b2e146be1af5.PNG)
- Critter Landing Marker = Location where bugs can land.  See `critterLandingMarker`*.

![critter spawn](https://cloud.githubusercontent.com/assets/1313618/4113752/6b712936-3256-11e4-87a6-acde9173668b.PNG)