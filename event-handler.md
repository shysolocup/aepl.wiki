```js
const Class = require('aepl');



// creates the main class
new Class("Main", class {
    constructor() {
        this.events = {};
    }
});


// creates the on function
Main.new("func", "on", function(name, func) {
    this.events[name].listen(func);
});



// creates the event subclass
Main.new("subclass", "Event", class {
    constructor(name) {
        this.name = name;
        this.listeners = [];
        this.parent.events[name] = this;
    }
});


// creates a listen function
Event.new("func", "listen", function(func) {
    this.listeners.push(func);
});


// creates a fire function
Event.new("func", "fire", function() {
    this.listeners.forEach( (f) => {
        f(...Array.from(arguments));
    });
});



// example
let main = new Main();
let event = new main.Event("test");


main.on("test", function(a, b) {
    console.log(a, b);
});


event.fire("a", "b"); // a b
```