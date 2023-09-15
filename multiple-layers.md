Tapel classes are global letting you create new things using just the class's name
```js
const { Class } = require('tapel');


// creates a new class named Main
new Class("Main", class {
    constructor() {
        this.data = [1, 2, 3];
    }
});


// creates a new subclass named Layer
new Main.Class("Layer", class {
    constructor() {
        this.data = [4, 5, 6];
    }
});


// creates a new layer property named mainData
new Layer.Property("mainData", function() {
    return this.parent.data;
});


// creates a new layer subclass named Sub
new Layer.Class("Sub", class {
    constructor() {
        this.data = [7, 8, 9];
    }
});


// creates a new sub property named layerData
new Sub.Property("layerData", function() {
    return this.parent.data;
});


// creates a new sub property named mainData
new Sub.Property("mainData", function() {
    return this.parent.parent.data;
});


// creates a new instance of the main class
let main = new Main();

console.log(main.data); // [1, 2, 3]

// creates a new layer
let layer = new main.Layer();

console.log(layer.data); // [4, 5, 6]
console.log(layer.mainData); // [1, 2, 3]

// creates a new sub
let sub = new layer.Sub();

console.log(sub.data); // [7, 8, 9]
console.log(sub.layerData); // [4, 5, 6]
console.log(sub.mainData); // [1, 2, 3]
```