## useEffect Hooks
- Call useEffect at the top level of your component to declare an Effect.
- Mostly used for Api call
- useEffect Hook is a function that will be called whenever the page re-renders(page-reload). 
- For ex you want to do something when page open. For ex you want to show some message on page load. 
```JSX
useEffect(() => {
console.log("Hello");
})
``` 
### useEffect syntax
useEffect(setup, dependencies?)-> always specify which state you want useEffect to depend on.
```JSX
useEffect(() => {
console.log("state has changed, useEffect run");
}, [state])
```
### Data types
primitive data types - string, number, boolean, If you compare primitive data type it will always come true.
Non primitive data type - object, array, RegExp, These data types are **not actually defined by the programming language but are created by the programmer. They are also called “reference variables” or “object references” ** since they reference a memory location which stores the data. 
for ex
```JSX
const x = {name: "Rauli"}
const y = {name: "Rauli"}
x === y //false, because even they looks same they refer to different points in the memory. So they are 2 different object with same content.
const z = x; z === x //true,         So if I refer to the same point these 2 object will be same

```
You can think like 2 shopping cart, they look same have same product inside but their locations are different.