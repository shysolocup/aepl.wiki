Function is used to create new functions for your class
```js
const { Class } = require('tapel');


// creates a new class named Example
new Class("Example", class {
    constructor() {
        this.data = [1, 2, 3];
    }
});


// creates a new function for the Example class
new Example.Function("add", function(number) {
    return this.data.push(number);
});


// creates a new instance of the class
let example = new Example();

console.log(example.data); // [1, 2, 3]

example.add(4);

console.log(example.data); // [1, 2, 3, 4]
```

<br>


> ## Class.Function
> description: creates a new function <br>
> calls:
> - Function/function
> - Func/func
>
> parameters:
> - name `String`: name of the function
> - function `Function`: what the function does
> ```js
> new Class("Example", class { /* class info */ });
>
> new Example.Function("name", function() { /* function info */ });
>
> let example = new Example();
>
> example.name();
> ```