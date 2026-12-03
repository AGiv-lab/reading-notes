# Reading 39: Redux — Additional Topics

## WHY — Why Use Redux Toolkit?

Traditional Redux requires considerable setup and repetitive code. Redux Toolkit simplifies the process of managing application state.

## WHAT — Redux Toolkit (RTK)

### 1. What concerns are addressed by Redux Toolkit?

- Complicated store configuration.
- The need for multiple additional packages.
- Excessive repetitive code, also called boilerplate.

### 2. What does configureStore() do?

It creates and configures a Redux store, combines reducers when needed, includes default middleware, and enables Redux DevTools support.

### 3. How would I use createSlice()?

createSlice() organizes initial state, reducer functions, and automatically generated action creators into one feature-based structure.

## HOW — Simple Redux Toolkit Example

```javascript
import {
  configureStore,
  createSlice
} from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { count: 0 },
  reducers: {
    increment: (state) => {
      state.count += 1;
    }
  }
});

const store = configureStore({
  reducer: {
    counter: counterSlice.reducer
  }
});

store.dispatch(counterSlice.actions.increment());

console.log(store.getState());
```

Output:

```javascript
{ counter: { count: 1 } }
```

Redux Toolkit uses Immer to produce immutable updates even though the reducer syntax looks like direct mutation.

## MobX

### 1. What is MobX?

MobX is a state-management library that uses observable state and reactive updates.

### 2. How does MobX prevent inconsistent state?

MobX automatically calculates derived values from existing state. This reduces the possibility of duplicated information becoming out of sync.

However, MobX cannot prevent every possible application logic error.

### 3. How would we build a reactive user interface?

We make application state observable and use observer components to automatically respond when the observable values they depend on change.

## Tutorial Takeaways

Redux Toolkit reduces repetitive code by combining state, reducers, and action creators into slices.

It also simplifies store configuration and provides tools for handling asynchronous operations.

## Key Takeaway

Redux Toolkit simplifies Redux development, while MobX offers a different approach based on observable state and automatic reactions.

## Resources

- [Redux Toolkit](https://redux-toolkit.js.org/)
- [MobX](https://mobx.js.org/getting-started.html)
- [Redux Toolkit Tutorials](https://redux-toolkit.js.org/tutorials/overview)
- [HookState](https://hookstate.js.org/)