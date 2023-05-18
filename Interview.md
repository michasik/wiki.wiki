# JavaScript
## Basics

0. How to define variable in JS?
_using a keyword var, let, const_
> what is the diff between all of them
_only var is hoisted_
_let can be reassigned_
_cont cannot be reassigned_

1. What does it mean that JS is dynamically typed?

_That the type is checked in runtime_
_We can overwrite variable with diff type value, ie:_
```
let id = 123; // here it's a number
id = '234'; // here it's a string
```
> diff between dynamically typed and static typed / what is static typed lang?
_example -> typescript_
_We cannot overwrite variable with any other type_

2. What are the data types in JS?

* _string_
* _number_
* _boolean_
* _undefined_
* _null_
* _symbol_
* _bigint_
* _object_

> Primitive vs non-primitive

_primitives are all except object_

> What about arrays?

_all of the non-primitive inherit from object_

3. Inheritance

> What is it?

> Given the code below, will we see log or error in the console:
```
function Animal() {}

const cat = new Animal();

Animal.prototype.sleep = function () {
  console.log('sleep');
};

cat.sleep();
```
_console log will show up_
_definning sleep method after defining cat doesn't matter_

> change the code that way I can set a name to the cat and by using sleep I want to log `'sleep' + 'catName'`

_answer:_
```
function Animal(name) {
  this.name = name
}

const cat = new Animal('Harold');

Animal.prototype.sleep = function () {
  console.log('sleep ' + this.name);
};

cat.sleep();
```

4. `this` keyword
> what is it?
> what is it in the browser?

5. Lexical environment

_global scope_

_local scope_

_block scope_

example:
```
let nb = 1
var str = 'hi'
function fn() {
  let nb = 2
  if (true) {
    let nb = 3
    var str = 'hello'
    console.log('foo: ', nb, str)
  }
  console.log('bar: ', nb, str)
}
fn()
console.log('baz: ', nb, str)
```
