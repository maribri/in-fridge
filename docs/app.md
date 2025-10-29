# App and Bootstrapping

## App (`src/App.jsx`)
- Renders the top navigation and routes.
- Exposes a "Clear storage" button that dispatches the `CLEAR` action to reset persisted state.
- Routes:
  - `/` → `ProductsList`
  - `/meals` → `MealsList`
  - `/planner` → `Planner`
  - `/shopping-list` → `ShoppingList`

### Example
```jsx
import React from 'react';
import { Provider } from 'react-redux';
import { PersistGate } from 'redux-persist/integration/react';
import App from './src/App';
import { index as store } from './src/app/store';
import { persistStore } from 'redux-persist';

const persistor = persistStore(store);

export default function Root() {
  return (
    <Provider store={store}>
      <PersistGate persistor={persistor}>
        <App />
      </PersistGate>
    </Provider>
  );
}
```

## Main (`src/main.jsx`)
- Bootstraps React, Redux `Provider`, and `PersistGate`.
- Uses the configured store exported as `index` and creates a `persistor`.

### Notes
- The `CLEAR` action (see `docs/store.md`) is used by the clear button to reset all slices to their initial state.
