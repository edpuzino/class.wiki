## Hooks

***

#### Hooks are a new feature proposal that interact with function-based components, giving them access to lifecycle hooks, local state and others features that were only available on class-based components up to this point. Making the so called 'stateless components' not that stateless anymore.

#### One of the built-in hooks React provide is useState. We can use it to provide local state to function-based components. Basically, React brought the state object and the setState function to components without the need to create a class extending React.Component

#### The Effect Hook, useEffect, adds the ability to perform side effects from a function component. It serves the same purpose as componentDidMount, componentDidUpdate, and componentWillUnmount in React classes, but unified into a single API.
 
### Hooks are JavaScript functions, but they impose two additional rules:
 * Only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions.
 * Only call Hooks from React function components. Don’t call Hooks from regular JavaScript functions.

***
> > 