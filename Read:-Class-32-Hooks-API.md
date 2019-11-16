_"Hooks are a new addition in React 16.8. They let you use state and other React features without writing a class."_ - Using hooks you can make all your components functional instead of using class components.

The useState hook creates a piece of state that is preserved locally. It takes initial state for an argument, and returns the current state and a function to update it with.

useEffect performs side effects in the same was as componentDidMount, componentDidUpdate, and componentWillUnmount do in classes.

_Only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions._
_Only call Hooks from React function components. Don’t call Hooks from regular JavaScript functions._

You can write custom hooks to use stateful logic in other ways.