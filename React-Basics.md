- React components are JavaScript functions that return markup:

```JSX
function MyButton() {
  return (
    <button>I'm a button</button>
  );
}
```
- React component names must always start with a capital letter, while HTML tags must be lowercase.

- The export default keywords specify the main component in the file.

- JSX is stricter than HTML. You have to close tags like <br />. Your component also can’t return multiple JSX tags. 
You have to wrap them into a shared parent, like a <div>...</div> or an empty <>...</> wrapper:

- *** HTML to JSX *** , you can use an online converter(https://transform.tools/html-to-jsx).

- Displaying data -> JSX lets you put markup into JavaScript.

```JSX
return (
  <h1>
    {user.name}
  </h1>
);
```

- You can also “escape into JavaScript” from JSX attributes, but you have to use curly braces instead of quotes. 

```JSX
return (
  <img
    className="avatar"
    src={user.imageUrl}
  />
);
```

## Conditional rendering 
- use the conditional ? operator. Unlike if, it works inside JSX:

```JSX
<div>
  {isLoggedIn ? (
    <AdminPanel />
  ) : (
    <LoginForm />
  )}
</div>
```

- When you don’t need the else branch, you can also use a shorter logical && syntax:

```JSX
<div>
  {isLoggedIn && <AdminPanel />}
</div>
```

## Rendering lists 
- rely on JavaScript features like [for loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for) and the [array map() function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)

```JSX
export default function Demo() {
const listItems = Products.map(prod => 
<li key={prod.key}
style={{color: prod.isFruit? 'red' : 'yellow'}}>{prod.title}</li>
);
return ( 
<ul>{listItem}</ul>
)
}
```

## useState

const [count, setCount] = useState(0)
- If you render the same component multiple times, each will get its own state. 
- For ex. if you are calling handleClick function on button click and you are calling Button Component twice both will have their own state. 
- each button “remembers” its own count state and doesn’t affect other buttons.

## Using Hooks 

- Hooks are more restrictive than other functions. You can only call Hooks at the top of your components (or other Hooks). 
- If you want to use useState in a condition or a loop, extract a new component and put it there.

## Lifting state up

- Suppose we have 2 button inside the App function. We want to increment the count on Button click. Have 2 ways to do that.
1 We can defined count state inside the button -> in this case clicking on 1 button will increase count of that button only.
2. We can define count state inside the app -> In this case clicking on 1 button will increase the count for both the button as we are setting state at App level, this is called lifting state up.
***By moving state up, you’ve shared it between components.***

## converter
<></> -> If you have 2 JXS element in one return statement use convert to make it work. 

## JSX
- JSX lets you write HTML-like markup inside a JavaScript file, keeping rendering logic and content in the same place. 

## JavaScript in JSX with Curly Braces

- Where to use curly braces 
You can only use curly braces in two ways inside JSX:

As text directly inside a JSX tag: <h1>{name}'s To Do List</h1> works, but <{tag}>Gregorio Y. Zara's To Do List</{tag}> will not.
As attributes immediately following the = sign: src={avatar} will read the avatar variable, but src="{avatar}" will pass the string "{avatar}".

- Using “double curlies”: CSS and other objects in JSX
to pass a JS object in JSX, you must wrap the object in another pair of curly braces: person={{ name: "Hedy Lamarr", inventions: 5 }}.
when you need an inline style, you pass an object to the style attribute:

```JSX
<ul style={{
      backgroundColor: 'black',
      color: 'pink'
    }}>

## JSX with curly braces Summary  
- JSX attributes inside quotes are passed as strings.
- Curly braces let you bring JavaScript logic and variables into your markup.
- They work inside the JSX tag content or immediately after = in attributes.
- {{ and }} is not special syntax: it’s a JavaScript object tucked inside JSX curly braces.

```

## Keeping components pure
Some JavaScript functions are pure. A pure function:

- Minds its own business. It does not change any objects or variables that existed before it was called.
- Same inputs, same output. Given the same inputs, a pure function should always return the same result.
```JSX
function Cup() {
  // Bad: changing a preexisting variable!       Impure component
  guest = guest + 1;
  return <h2>Tea cup for guest #{guest}</h2>;
```
- you can make above function a pure by passing a prop instead of modifying a preexisting variable.
```JSX
function Cup({guest}) {
return <h2> tea cup for #{guest}</h2>;
}
```
- By strictly only writing your components as pure functions, you can avoid an entire class of baffling bugs and unpredictable behavior as your codebase grows

### Purity: Components as formulas 
- a pure function -> It minds its own business. Same input same output
```JSX
\\ JavaScript pure function for math
function double(number) {
  return 2 * number;
}
```
### React assumes that every component you write is a pure function. 

- This means that React components you write must always return the same JSX given the same inputs: