Class is the main export from aepl and it's used to make new aepl classes<br>
When new classes are created it automatically defines it for you
```js
const { Class } = require('aepl');


// creates a new class named Main
new Class("Main", class {
    constructor() {
        this.data = [ 1, 2, 3 ];
    }
});


// creates a new instance of the Main class
let main = new Main();


console.log(main.data); // [ 1, 2, 3 ]
```

<br>

> ## Class
> description: creates a new aepl class<br>
> parameters:
> - name `String`: name of the class
> - class `Class`: class to create using
> ```js
> new Class("Example", class { /* class info */ });
>
> let example = new Example();
> ```
