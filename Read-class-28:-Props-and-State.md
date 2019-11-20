When a component's state changes, so does the UI.

Once state is set up in the (class) component setState() updates values.

React reconciles old state with new and updates only the part of the DOM that is changed.

You can pass functions as well as objects to setState.

setState can only be used in class components. In functional components pass state as props or use the useState hook.

Lifecycle hooks: 
class components - objectDidMount, objectDidUpdate, objectWillUnmount
functional components - useEffect hook

