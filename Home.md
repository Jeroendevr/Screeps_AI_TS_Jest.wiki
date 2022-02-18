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
