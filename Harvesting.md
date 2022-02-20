# Static harvesting
My harvesters keep blocking my other Screeps from working on energy sources. A common solution to harvesting energy is by implementing [Static harvesting](https://wiki.screepspl.us/index.php/Static_Harvesting).
# Hauler/Koerier
In order to withdraw from harvesters, we need the Koerier to find the closest harvester with energy. 
```TS
const harvesters = creep.room.find(FIND_MY_CREEPS, { filter: { Memory: { role: 'harvester' } } })
```
And then move to the harvester.
```TS
creep.moveTo(harvesters[0], { visualizePathStyle: { stroke: '#95e0e8' } })
```
Only source creep can transfer its energy. So when a koerier is near, it should transfer its energy. 
Let us make a function to search for nearby koeriers. 
The [.lookForAtArea](https://docs.screeps.com/api/#Room.lookForAtArea) seems useful here. But this returns us an object or array containing the creep if we provide "creep" as a `LOOK_` constant. Which would take some code to restructure. 
The [.findInRange](https://docs.screeps.com/api/#RoomPosition.findInRange) would probably a much better solution. 
```TS
const nearbyKoerier = creep.pos.findInRange(FIND_MY_CREEPS, 1, { filter: { Memory: roleKoerier } })
```
Both my Koerier and harvester use the same method `transferEnergy`. Using JS prototyping we can create this method on creep itself, removing duplicate code. 


 