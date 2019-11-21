Your app’s _state_ is described as a plain object. To change something in the state, you need to dispatch an _action_. To tie state and actions together, we write a function called a _reducer_.

Actions are payloads of information that send data from your application to your store using store.dispatch(). Actions must have a type property that indicates the type of action being performed. Types should typically be defined as string constants. It may also have a payload of some kind.

Action creators are functions that create actions. To initiate a dispatch, pass the result of an action creator to the dispatch() function, or bind them to automatically dispatch.

Reducers specify how the application's state changes in response to actions sent to the store. The reducer is a pure function that takes the previous state and an action, and returns the next state. It's very important that the reducer stays pure. Return previous state by default in case of unknown action type. We never write directly to state or its fields, instead we return new objects. 'Reducer composition' is refactoring verbose reducers into a number of smaller functions.