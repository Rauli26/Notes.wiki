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

- Conditional rendering 
use the conditional ? operator. Unlike if, it works inside JSX:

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