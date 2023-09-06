## npx sb init
- To initialize storybook, Need to do after you create your application 
## npx create-react-app my-app
- To create React app
## npm run storybook or yarn storybook
- To run storybook
## Stories folder
- It will get created with sample story
## Component_name.stories.js
- To create the story in storybook
- export a default object inside comp_name.stories.js and object is going to be actual story
- give title and component
```JSX
import Button from '../Components/Button';
export default{
title: "Button"
component: Button
}
```
## Give story a name
- To give story a name export a function that is going to return our component.
```JSX
export const Red = () => <Button />  //Now we have a story called Red inside Button
```

