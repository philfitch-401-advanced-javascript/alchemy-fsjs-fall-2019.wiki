**Object spread operator** 

Object spread operator is similar to the array spread operator. It lets you make a copy of state with altered values. It avoids the need for Object.assign().

**Data Flow**

1. You call store.dispatch(action).

1. The Redux store calls the reducer function you gave it.

1. The root reducer may combine the output of multiple reducers into a single state tree.

1. The Redux store saves the complete state tree returned by the root reducer.

**combineReducers(reducers)**

The combineReducers helper function turns an object whose values are different reducing functions into a single reducing function you can pass to createStore. The state produced by combineReducers() namespaces the states of each reducer under their keys as passed to combineReducers() (returns an object with key: values of reducer: {state}).

Any reducer passed to combineReducers must satisfy these rules:

For any action that is not recognized, it must return the state given to it as the first argument.

It must never return undefined. It is too easy to do this by mistake via an early return statement, so combineReducers throws if you do that instead of letting the error manifest itself somewhere else.

If the state given to it is undefined, it must return the initial state for this specific reducer. According to the previous rule, the initial state must not be undefined either. It is handy to specify it with ES6 optional arguments syntax, but you can also explicitly check the first argument for being undefined.

You may call combineReducers at any level of the reducer hierarchy. It doesn't have to happen at the top. In fact you may use it again to split the child reducers that get too complicated into independent grandchildren, and so on.