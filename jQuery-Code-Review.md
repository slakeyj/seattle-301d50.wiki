* Another way to pass data to constructor function
```
const doggo = {
  name = 'Ginger',
  weight = 35,
  cute = true
}
// preferred way of doing it
function DogWithWholeObj(wholeDogObj) {
  this.name = wholeDogObj.name;
  this.weight = wholeDogObj.weight;
  this.cute = wholeDogObj.cute;
}

new DogWithWholeObj(doggo);

// can also do

new DogAllProps(doggo.name, doggo.weight, doggo.cute);
```

* Document ready - put at end of JS file
``` 
$(() => Horn.readJson());
```



