NOTE: this example uses [stews](https://npmjs.com/package/stews).


<br>


```js
const Class = require('aepl');
const { Soup } = require('stews');


new Class("Main", class {
	constructor() {
		this.data = [1, 2, 3];
	}
});


Main.new("subclass", "Event", class {
	constructor(name) {
		if (!this.parent.events) this.parent.events = new Soup(Object);
		let events = this.parent.events;
		this.listeners = new Soup();
		this.name = name;

		events.push(name, this);

		return this;
	}

	fire(/**/) {
		this.listeners.forEach( (l) => { l( ...Array.from(arguments) )});
	}

	listen(func) {
		this.listeners.push(func);
	}
});


Event.new("prop", "list", function() {
	return this.parent.events;
});


Main.new("function", "on", function(name, func) {
	this.events[name].listen(func);
})


let main = new Main();
let event = new main.Event("a");

main.on("a", (a, b) => {
	console.log(a, b); // arg1 arg2
});

event.fire("arg1", "arg2");
```