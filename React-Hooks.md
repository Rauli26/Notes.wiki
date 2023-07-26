## useEffect Hooks
- Call useEffect at the top level of your component to declare an Effect.
- Mostly used for Api call
- useEffect Hook is a function that will be called whenever the page re-renders(page-reload). 
- For ex you want to do something when page open. For ex you want to show some message on page load. 
- refer https://www.youtube.com/watch?v=QQYeipc_cik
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
- primitive data types - string, number, boolean, null, undefined, If you compare primitive data type it will always come true.
- Non primitive data type - object, array, RegExp, These data types are **not actually defined by the programming language but are created by the programmer. They are also called “reference variables” or “object references” ** since they reference a memory location which stores the data. 
for ex
```JSX
const x = {name: "Rauli"}
const y = {name: "Rauli"}
x === y //false, because even they looks same they refer to different points in the memory. So they are 2 different object with same content.
const z = x; z === x //true,         So if I refer to the same point these 2 object will be same

```
You can think like 2 shopping cart, they look same have same product inside but their locations are different.
**Computers compare values of variables when they hold primitive data type(string, number, boolean, null, undefined) but for non primitive(object, array, regExp, heap, stack) compare their references.**

- you can write every primitive value in dependencies section of useEffect if want to depend only on that.

```JSX
useEffect(() => {
console.log("state has changed, useEffect run");
}, [state.name, state.selected])
```

### Mistakes in useEffects
1. Not providing dependencies properly as mentioned above
2. Incorrectly update the states in useEffect 
```JSX
useEffect(() => {
    console.log("effect");
    setInterval(() => {setNum(num + 1)}, 1000)
}, [num]);
//output -> there is infinite loop, this is because every second the number (num) is changing
//To solve this problem instead of updating states using state variable itself, use an updating function.

 useEffect(() => {
    console.log("effect");
    setInterval(() => {setNum(prev => prev + 1)}, 1000)
}, []);
// It almost solve the problem but create another common problem. useEffect cleanup functions.
// this is because in every render we actually create another interval without cleaning previous one. and this where React strict mode is so important.
```
- To solve this problem, use a cleanup function.
```JSX

```




