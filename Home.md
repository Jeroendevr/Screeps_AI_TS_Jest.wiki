Story to my development of Screeps AI

# Handling errors
When running my creeps with `creep.run` and the code has an error, all further execution is halted. This leads to a complete breakdown of my AI. How to handle the error gracefully while continue to run the other code?

One solution is to use a `try catch` [statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch).
The `console.error` unfortunately does not work in Screeps, so how to handle the error. Refactor it to `console.log(error)`

```TS
try {
  roleBuilder.run(creep as Builder);
} catch (error) {
  console.log(creep.memory.role + error)
}
```

The error message receiving states that I perform a .Filter operation on null or undefined. This error wasn't generated while running my test. So first make sure my test fires the same issue. I suspect that my creep has it `BuilderMemory.building` set to `True`. When true the following statement executes

```TS
if (creep.memory.building) {
  work_on_construction_sites(creep)
} else {
  gather_resource(creep)
}
```

So first write a test which will call `work_on_construction_sites`.
After some experimenting, it seems that testing this function is quite complicated/impossible. 
Within the function `work_on_construction_sites` the following line is executed. 
```TS
const extensions = creep.room.find(FIND_CONSTRUCTION_SITES, { filter: { structureType: STRUCTURE_EXTENSION } })
```
Question is how to test that this function behaves correctly? Here my error was originated because the `filter` parameter was not implemented well. In my test code I can create a mock for example. 
```TS
  it('moves towards construction site, while it has energy but is out of range and has only roads', () => {
    const creep = mockInstanceOf<Builder>({
      store: { energy: 50 },
      memory: {
        building: true,
        role: 'builder'
      },
      room: { find: () => [cs2] },
      build: () => ERR_NOT_IN_RANGE,
      moveTo: () => OK
    })
    const targets = creep.room.find(FIND_CONSTRUCTION_SITES)
    roleBuilder.run(creep);
    expect(creep.memory.building).toBeTruthy();
    expect(move_to_target).toHaveBeenCalledWith(creep, targets)
  });
```
Within this mock I hardcode result of the find function. Because of this the 
```TS
const extensions = creep.room.find(FIND_CONSTRUCTION_SITES, { filter: { structureType: STRUCTURE_EXTENSION } })
```
always yields a extension even though `cs2` in this case is a road instead of a extension. I leave it open by now. 
