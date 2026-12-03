# Reading 36: Application State with Redux

## WHY — Why Use Redux?

Redux helps manage shared application state in a predictable and organized way. It allows multiple components to access and update information through a central store.

## WHAT — Redux Principles

### 1. What is the first principle of Redux?

A single source of truth. The application's global Redux state is stored in one state tree within a single store.

### 2. What is a store, and what are reducers used for?

The store holds the application's Redux state.

Reducers determine how state changes by receiving the current state and an action and returning the next state.

### 3. Name three Redux store methods provided by createStore.

- `getState()` — Retrieves the current state.
- `dispatch(action)` — Sends an action to the store to initiate a state update.
- `subscribe(listener)` — Registers a function that runs after actions are dispatched.

### 4. Explain combineReducers() to a non-technical recruiter.

Imagine a business with separate departments for accounting, inventory, and customer service. Each department manages its own information, but all departments contribute to one company-wide system.

`combineReducers()` works similarly by combining separate state-management functions into one root reducer.

## HOW — Simple Example

```javascript
function counterReducer(state = 0, action) {
  switch (action.type) {
    case 'increment':
      return state + 1;
    default:
      return state;
  }
}
```

When an increment action is dispatched, the reducer returns an updated count.

## Key Takeaway

Redux provides a central store, actions describe what happened, and reducers determine how state changes.

Modern Redux applications use Redux Toolkit rather than manually configuring a store with createStore.

## Resources

- [Getting Started with Redux](https://egghead.io/courses/getting-started-with-redux)
- [Redux Documentation](https://redux.js.org/)