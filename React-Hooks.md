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
}, [state])
```