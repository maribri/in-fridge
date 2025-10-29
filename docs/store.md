# Store and Persistence

Location: `src/app/store/index.js`

## Overview
- Uses Redux Toolkit `configureStore`.
- Combines reducers: `counter`, `products`, `meals`, `plans`.
- Persists state via `redux-persist` with `storage` and `key: 'products'`.
- Exports the configured store as `index`.

## Reducers
- `counter`: demo counter slice
- `products`: product inventory
- `meals`: meals composed of products
- `plans`: meal planner entries

## Persistence
- Configured with:
  - `key: 'products'`
  - `storage`: localStorage via `redux-persist/lib/storage`
- Middleware ignores redux-persist internal action serializability checks.

## CLEAR Action
Location: `src/app/store/actions.js`

- Constant: `CLEAR = 'store/clear'`
- Each domain slice handles `CLEAR` in `extraReducers` by resetting to its `initialState`.

### Usage
```js
import { useDispatch } from 'react-redux';
import { CLEAR } from '@/src/app/store/actions';

const dispatch = useDispatch();
dispatch({ type: CLEAR });
```

## Provider Setup
```jsx
import { Provider } from 'react-redux';
import { PersistGate } from 'redux-persist/integration/react';
import { persistStore } from 'redux-persist';
import { index as store } from '@/src/app/store';

const persistor = persistStore(store);

<Provider store={store}>
  <PersistGate persistor={persistor}>
    {/* your app */}
  </PersistGate>
</Provider>
```
