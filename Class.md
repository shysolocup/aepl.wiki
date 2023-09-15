you can use new x.Class() to create a new sub class
```js
const { Class } = require('tapel');


// creates a new class named A
new Class("A", class {
    constructor() {
        this.data = [1, 2, 3];
    }
});


// creates a new subclass named B
new A.Class("B", class {
   constructor() {
        this.data = [4, 5, 6];
   }
});


// creates a new instance of A
let a = new A();

console.log(a.data); // [1, 2, 3]

// creates a new instance of B
let b = new B();

console.log(b.data); // [4, 5, 6]

// this gets the data from A because A is the parent class
console.log(b.parent.data); // [1, 2, 3]