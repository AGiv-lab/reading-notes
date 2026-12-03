# Reading 37: Redux — Combined Reducers

## WHY — Why Create Multiple Reducers?

As an application grows, one reducer can become difficult to maintain. Multiple reducers allow developers to separate state-management logic by feature.

This improves organization, testing, and maintainability.

## WHAT — Combined Reducers

### 1. How would you combine multiple reducers?

Use `combineReducers()` to combine individual reducers into one root reducer.

### 2. How will you manage state as an immutable object, and why?

Avoid directly modifying existing state. Instead, create updated copies using methods such as the spread operator, map, and filter.

```javascript
return {
  ...state,
  count: state.count + 1
};
```

Immutability makes state changes easier to detect, test, and debug.

### 3. Fill in the blank.

combineReducers is a utility function to simplify the most common use case when writing **Redux reducers**.

### 4. How does combineReducers assemble the new state tree?

It calls each slice reducer with its current portion of state and the dispatched action. It then collects their returned values into a single state object.

### 5. How would you define initial state?

Each reducer defines its own initial state using a default parameter.

### 6. Why split reducing functions as an application becomes more complex?

Smaller reducers allow each feature to manage its own logic, making the application easier to understand, maintain, and test.

### 7. What is a popular naming convention?

Name reducers according to the state feature they manage, such as `usersReducer`, `productsReducer`, or `cartReducer`.

## HOW — Simple Example

```javascript
import { combineReducers } from 'redux';

function usersReducer(state = [], action) {
  return state;
}

function cartReducer(state = [], action) {
  return state;
}

const rootReducer = combineReducers({
  users: usersReducer,
  cart: cartReducer
});
```

Initial state:

```javascript
{
  users: [],
  cart: []
}
```

## Key Takeaway

Combined reducers separate state-management responsibilities while maintaining one central Redux store.

## Resources

- [Multiple Reducers Example](https://www.youtube.com/watch?v=gBER4Or86hE)
- [Redux combineReducers Documentation](https://redux.js.org/api/combinereducers/)