**The Component Lifecycle**

Component lifecycle stages include mounting, updating and unmounting.

Mounting: 

constructor phase - initialize state

getDerivedStateFromProps - ??

render - returns JSX and mounts to DOM

componentDidMount - async calls to dbs or DOM manipulation

Updating:

getDerivedStateFromProps - ??

shouldComponentUpdate - reconciles old and new state/props and determines if re-rendering is necessary.

shouldComponentUpdate - ??

componentDidUpdate - async calls to dbs or DOM manipulation

Unmounting:

componentWillUnmount - clean up open connections

**Higher-Order Components**

a function that takes a component and returns another component

used to wrap components and share props among child components