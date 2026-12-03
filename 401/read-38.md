# Reading 38: Redux — Asynchronous Actions

## WHY — Why Use Redux Middleware?

Redux reducers are synchronous and should not perform side effects such as API requests.

Middleware allows applications to handle asynchronous operations, logging, and other side effects outside of reducers.

## WHAT — Asynchronous Data Flow

### 1. Describe the Redux asynchronous data flow.

A user interacts with the application, causing an action or thunk to be dispatched. Middleware handles the asynchronous operation, such as requesting information from an API.

When the request finishes, another action is dispatched containing the result or error. The reducer updates the store, and the UI responds to the updated state.

### 2. How do we accommodate asynchronous operations in Redux?

We use middleware such as Redux Thunk to perform asynchronous operations before dispatching ordinary actions to update state.

## HOW — Redux Thunk

### 1. Why would you need redux-thunk middleware?

Redux Thunk allows us to perform asynchronous operations and conditional logic while interacting with the Redux store.

### 2. Fill in the blank.

Redux Thunk middleware allows you to write action creators that return a **function** instead of an action.

### 3. How is the return value of a thunk made available?

The return value of the thunk function becomes the return value of dispatching that thunk. If the thunk returns a Promise, the calling code can await it.

## Simple Example

```javascript
const fetchWeather = () => async (dispatch) => {
  dispatch({ type: 'weather/loading' });

  try {
    const response = await fetch('/api/weather');

    if (!response.ok) {
      throw new Error('Request failed');
    }

    const data = await response.json();

    dispatch({
      type: 'weather/success',
      payload: data
    });
  } catch (error) {
    dispatch({
      type: 'weather/error',
      payload: error.message
    });
  }
};
```

This example demonstrates loading, successful responses, and error handling.

## Key Takeaway

Middleware allows Redux applications to handle asynchronous operations while keeping reducers predictable and synchronous.

Redux Toolkit includes thunk middleware by default and also provides RTK Query for data fetching and caching.

## Resources

- [Redux Async Logic and Data Fetching](https://redux.js.org/tutorials/fundamentals/part-6-async-logic)
- [Redux Thunk](https://github.com/reduxjs/redux-thunk)