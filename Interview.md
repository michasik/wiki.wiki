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

_prototypes_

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

> call stack; inside browser console run below, what would be the result?
```
function foo() {
  throw new Error("error...")
}

function bar() {
  foo()
}

function baz() {
  bar()
}

baz()
```
_stack trace_

> given the code below - show the order of clgs:

```
console.log('first')
setTimeout(function() {
  console.log('second')
}, 1000);
console.log('third')
```

_first, third, second_

> what about when timeout is set to 0?

```
console.log('first')
setTimeout(function() {
  console.log('second')
}, 0);
console.log('third')
```

_first, third, second_

> why? if js is single threaded how come it magically console `third` and then `second`?

 * the script is run, let's say `main()` so it's pushed to the call stack
 * `console.log(first)` is pushed to `call stack` and completes (sync code)
 * `setTimeout` is pushed to the `call stack` and moved to `webapis thread` where actual timer is run
 * because it was set to `zero` it we be pushed to the `task queue` immediately
 * event loop is constantly observing `call stack` and `task queue`. When `call stack` is empty the `callback` from `task queue` is pushed there
 * `console.log(third)` is pushed to the `call stack` and completes
 * here we come to the end of the script, so `main()` frees up the `call stack`
 * `console.log(second)` is pushed to the `call stack` and completes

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
---

3. Incrementation

```
var i = 145

console.log(i++) // return then increment
console.log(i)

i = 145

console.log(--i) // decrement then return
console.log(i)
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

4. SSR
#more: https://vuejs.org/guide/scaling-up/ssr.html#what-is-ssr

_returns HTML that is hydrated on the client_

> why SSR? advantages and disadvantages?

PLUS:
 * faster time-to-content - fully rendered page is sent and some data fetching might happen on the server (usually faster connection to the DB)
 * better SEO

DRAWBACKS:
 * more load on the server
 * complex build and deployment setup - ssr needs node server

> SSR vs SSG (static site generation)

 * SSG has the same performance characteristics
 * BUT as name suggests it's for STATIC pages, when data is known at build and won't change - if data changes then new build + deploy is needed

> component lifecycle hooks for SSR

 * beforeCreate
 * created

> SSR errors / hydration mismatch - what are the reasons?

 * invalid HTML like `<p><div>hi</div></p>`
 * data used for rendering contains randomly generated values - same app runs twice, so it will have two diff outcomes
 * server and client are in a different timezone

4. Nuxt js

> what is it?
 * **File-based routing**: define routes based on the structure of your pages/directory. This can make it easier to organize your application and avoid the need for manual route configuration.
 * **Code splitting**: Nuxt automatically splits your code into smaller chunks, which can help reduce the initial load time of your application.
 * **Server-side rendering out of the box**: Nuxt comes with built-in SSR capabilities, so you don't have to set up a separate server yourself.
 * **Auto-imports**: write Vue composables and components in their respective directories and use them without having to import them with the benefits of tree-shaking and optimised JS bundles.
 * **Data-fetching utilities**: Nuxt provides composables to handle SSR-compatible data fetching as well as different strategies.
 * **Zero-config TypeScript support**: write type-safe code without having to learn TypeScript with our auto-generated types and tsconfig.json
 * **Configured build tools**: we use [Vite](https://vitejs.dev/) by default to support hot module replacement (HMR) in development and bundling your code for production with best-practices baked-in.

# Testing

## e2e testing

1. What is E2E testing?

_E2E testing is a way to test your app just like the end-user is going to use it. With E2E tests, we can ensure that the flow of the application and user interface (UI) behave as expected. By simulating real-life scenarios, we can cover the critical paths. This has two main benefits:_
 * We get quick feedback about whether we broke something when developing a new feature or fixing a bug.
 * We save some time for the testers to test the same basic path again.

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


---
# INTERVIEW TEMPLATE

## tech stack
1. CMS
> desired: Storyblok

_answer:_ 

2. eCommerce platform

> desired: Commercetools

_answer:_ 

3. testing
3.1. e2e

> desired: playwright or cypress

_answer:_ 

3.2. unit

> desired: vitest

_answer:_ 

3.3. other

_answer:_ 

4. caching frontend

> desired: redis + cloudflare

_answer:_ 

## Vue

1. how does Vue update a template

> desired: virtual DOM; vnodes; comparison of vDom and actual DOM and update just the new part;

_answer:_ 

2. state management in Vue

> desired: props (parent -> child); events (child -> parents); provide/inject (grandparent -> child); composables with shared state (ref/reactive above the export); Pinia; Event Bus;

_answer:_ 

3. directives
3.1. what is it?

> desired: special HTML attributes with the prefix v- that give the HTML tag extra functionality

_answer:_

3.2. examples:

_answer:_

3.3. v-model - how does it work?

> desired: v-bind + v-on

_answer:_

3.4. defineModel() 

> desired:
// Child.vue
const model = defineModel()
// some action on the model, ie. model.value = newVal

// Parent.vue
<Child v-model="count" />

_answer:_

4. Lifecycle hooks
> desired:
setup
onBeforeCreate -> server in Nuxt
onCreated -> server in Nuxt
onBeforeMount
onMounted
onBeforeUpdate
onUpdated
onBeforeUnmount
onUnmounted

_answer:_

5. <keep-alive>

> desired:
it's a built in component with additional hooks - "onActivated" (called on initial mount and every time it is re-inserted from the cache) and "onDeactivated"

_answer:_

6. Nuxt advantages and disadvantages
> desired: SEO; faster loading time; more heavy on server side; easier to find out about memory leaks;

7. SSR / CSR / SSG
> desired: SSG requires build to update content

8. Memory leaks:
> desired: when the app doesn't automatically free the memory thus app consume it more and more up to the point of app crash; might happen when event listeners are not removed OR when an external package is not unmounted; can be found through periodically monitoring the app; with SSR can be found on server monitoring;

9. diff between useFetch, useAsyncData, $fetch
> desired: ...

## code samples
1. event loop
```
console.log(1)
setTimeout(() => {
  console.log(2)
}, 0);
console.log(3)
```
> desired: call stack; web apis; callback queue;

2. composables shares state
```
export composable = () => {
  const counter = ref(1)
  return { counter }
}

// componentA.vue
{{ counter }}
const { counter } = useComoposable()


// componentB.vue
{{ counter }}
// {{ counter++ }}
const { counter } = useComoposable()
```

3. implement refetch on 401 with fresh token
```
try {
      const response = await $fetch(url, {
        method,
        body: payload,
        headers,
        retry: 1,
        retryStatusCodes: [ 401 ],
        async onRequest({ options }) {
          options.headers = {
            Authorization: `Bearer ${await getToken()}`
          }
        },
        async onResponseError({ response }) {
          if (response.status === 401) {
            await getToken({ forceFresh: true })
          }
        },
      })
      return [ response, undefined ]
    } catch (error: unknown) {
      const err = JSON.parse(JSON.stringify(error.data))
      console.log('useApi() err: ', err)
      return [ undefined, err ]
    }
```