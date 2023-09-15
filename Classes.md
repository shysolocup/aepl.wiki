Class is the main export from tapel and it's used to make new tapel classes<br>
When new classes are created it automatically defines it for you
```js
const { Class } = require('tapel');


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
> description: creates a new class<br>
> parameters:
> - name `String`: name of the class
> - class `Class`: class to create using
> ```js
> new Class("Example", class { /* class info */ });
>
> let example = new Example();
> ```
