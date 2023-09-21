```js
const Class = require('aepl');

new Class("Main", class {
    constructor() {
        this.events = {};
    }
});

Main.new("func", "on", function(name, func) {
    this.events[name].listen(func);
});


Main.new("subclass", "Event", class {
    constructor(name) {
        this.name = name;
        this.listeners = [];
        this.parent.events[name] = this;
    }
});

Event.new("func", "listen", function(func) {
    this.listeners.push(func);
});

Event.new("func", "fire", function() {
    this.listeners.forEach( (f) => {
        f(...Array.from(arguments));
    });
});


let main = new Main();
let event = new main.Event("test");


main.on("test", function(a, b) {
    console.log(a, b);
});


event.fire("a", "b"); // a b
```