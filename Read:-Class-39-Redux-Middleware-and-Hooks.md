**Middleware**

It provides a third-party extension point between dispatching an action, and the moment it reaches the reducer.

Here's how to apply it to a Redux store:
```
import { createStore, combineReducers, applyMiddleware } from 'redux'

const myApp = combineReducers(reducers)
const store = createStore(
  myApp,
  applyMiddleware(middleware1, middleware2)
)
```

**Hooks**

React Redux now offers a set of hook APIs as an alternative to the existing connect() Higher Order Component. These APIs allow you to subscribe to the Redux store and dispatch actions, without having to wrap your components in connect().

As with connect(), you should start by wrapping your entire application in a `<Provider>` component to make the store available throughout the component tree:
```
const store = createStore(rootReducer)

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
)
```

useSelector() - Allows you to extract data from the Redux store state, using a selector function. The selector is approximately equivalent to the mapStateToProps argument to connect conceptually.

useDispatch() - This hook returns a reference to the dispatch function from the Redux store. You may use it to dispatch actions as needed.

useStore() - This hook returns a reference to the same Redux store that was passed in to the `<Provider>` component.

