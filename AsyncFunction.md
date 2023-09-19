AsyncFunction is used to create new functions for your class
```js
const { Class } = require('aepl');


// creates a new class named Example
new Class("Example", class {
    constructor() {
        this.data = [1, 2, 3];
    }

    sleep(time) { 
        return new Promise(resolve => setTimeout(resolve, time*1000));
    }
});


// creates a new async function for the Example class
new Example.AsyncFunction("add", async function(number) {
    console.log(this.data); // [1, 2, 3]

    await this.sleep(3); // waits for 3 seconds

    this.data.push(number);
    console.log(this.data); // [1, 2, 3, 4]
});


// creates a new instance of the class
let example = new Example();

(async () => {
    await example.add(4);
})();
```

<br>


> ## Class.AsyncFunction
> description: creates a new function <br>
> calls:
> - AsyncFunction/asyncFunction
> - AsyncFunc/asyncFunc
> - AFunction/aFunction
> - AFunc/aFunc
>
> parameters:
> - name `String`: name of the async function
> - value `Any`: what the async function does (usually an async function but can be a normal value)
>
> <br>
> 
> note: too lazy to add any example for this you get it