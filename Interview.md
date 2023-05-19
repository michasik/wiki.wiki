# JavaScript

## Basics

0. How to define variable in JS?

_using a keyword var, let, const_
> what is the diff between all of them

_only var is hoisted_

_let can be reassigned_

_cont cannot be reassigned_

1. What does it mean that JS is dynamically typed?

_That the type is checked in runtime. _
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

5. Lexical environment + closures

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

> closure
_a closure gives you access to an outer function's scope from an inner function_

***

## Async JS
1. event loop
2. promises / try-catch / async/await

```
(async () => {
  const start = new Date().getTime()
  console.log('start -> 0')

  function timeout(ms: number) {
    return new Promise(resolve => setTimeout(resolve, ms))
  }
  
  const getUser = async(id: 1 | 2 | 3): Promise<string> => {
    const users = {
      1: "John",
      2: "Tom",
      3: "Mike",
    }

    await Promise.resolve(timeout(1000)) // simulates API call delay

    return users[id]
  }

  const john = await getUser(1)
  console.log(john)

  const end = new Date().getTime()
  console.log('end ', end - start)
})();
```

> replace middle awaits with this - what will happen, what the delay will be?:
```
  const john = await getUser(1)
  const tom = await getUser(2)
  console.log(john)
  console.log(tom)
```

> how to fix that? 
```
  const john = getUser(1)
  const tom = getUser(2)
  const mike = getUser(3)
  await Promise.all([john, tom, mike]).then(console.log)
```

***

# TypeScript
1. What is the main goal of TS?

_to enable STATIC typing_

2. what are the types of typing?

_explicit: let name: string;_

_implicit: let name = 'John';_

> what if I don't want typing

_type any should be used_

> can object be implicit typed?

_yes, but better to use interfaces or types_

> what are those? what's the diff?

_declares structure and types of the object_

_syntax is diff; types cannot be changed after declared_

> can interfaces be inherited?

_can be extended_

3. If there are datatypes in pure JS are there any other types added by TS?

_any, unknown, never, void_

4. How to make optional property?

_by adding question mark:_
```
interface Obj {
  id: number
  name?: string
}
```

5. what are union types?
```
function fn(id: string | number) {
  console.log(id.toUpperCase())
}
```

***

# VUE + NUXT

1. how Vue works under the hood (in general)?

_virtual DOM_

HTML:
```
<div>Hello</div>
```

_vue takes HTML and run render function on it to create Virtual DOM Node_

_VNode (plain JS object):_
```
{
  tag: "div",
  children: [
    {
      text: "Hello"
    }
  ]
}
```

_changes in the app creates a new VNode that is compared with the old one to update the actual DOM in the most efficient way_

2. What are vue directives?

_let us manipulate the DOM (v-if, v-model, v-show etc.)_

> v-model

_two-way data binding_

```
<input v-model="data" />

const data = ref("Hi")
```

> v-model is short for what?

_v-bind + emit_
```
<component v-model="value" />
// same as:
<component
  :modelValue="value"
  @update:modelValue="value = $event"
/>
```

> diff between v-if and v-show

3. Composition API: Lifecycle Hooks

* beforeCreate
* created
* beforeMount
* mounted
* beforeUpdate
* updated
* beforeUnmount
* unmounted

> SSR
#more: https://vuejs.org/guide/scaling-up/ssr.html#what-is-ssr
_returns HTML that is hydrated on the client_

4. Nuxt js
#more: https://nuxt.com/docs

# Design Patterns:

- Singleton (Creational)
    Object that can only be instantiated once.
    Use case: Settings

- Prototype (Creational)
    Fancy word for "clone".
    Create clone object instead of extending object.

- Builder (Creational)
    Create object with methods instead of constructor.
    Examples: 
        JQuery.

- Factory (Creational)
    Instead of using a new keyword to instantiate and object you use a function or method to do it for you.
    Use case: Cross platform app - Conditional checking to determine which button to show.

- Facade (Structural)
     A simplified API to hide low level details in your code base.
    Use case: Create facade class that contain the low level systems as dependencies which then simplifies their operation.
    Examples: 
        JQuery.

- Proxy (Structural)
    Fancy word for "substitue".
    Replace target object with a proxy.
    Examples: 
        Vue's reactivity system.

- Iterator (Behavioral)
    Traverse through a collection of objects. for loop.

- Observer (Behavioral)
    Many objects subscribe to events that are broadcast from another object.
    one-to-many relationship.
    Loop that unfolds over the dimension of time.

- Mediator (Behavioral)
    Is like a middle man or broker.
    Examples: 
        1. Air traffic controller that sits between the runways & airplains to provide coordination & communication .
        2. Middleware

- State (Behavioral)

    Object behaves differently based on a finite amount of states.
    Examples:
        Finite State Machines


