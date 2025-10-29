# Products Slice

Location: `src/features/products/productsSlice.js`

## State Shape
```ts
interface Product {
  id: string;
  timeCreate: number; // ms since epoch
  name: string;
  amount: number; // quantity in selected unit
  unit: 'g.' | 'ml.' | 'pc.' | 'uncountable';
}

interface ProductsState { value: Product[] }
```

## Actions
- `add(product: Product)`
- `edit(product: Product)`
- `remove(id: string)`

All reducers return a new `value` array. The slice also handles the global `CLEAR` action by resetting to `initialState`.

## Selectors
Use `useSelector((state) => state.products.value)` to get the list.

## Examples
Add a product:
```js
import { useDispatch } from 'react-redux';
import { add } from '@/src/features/products/productsSlice';

const dispatch = useDispatch();
dispatch(add({ id: 'p1', timeCreate: Date.now(), name: 'Milk', amount: 1.5, unit: 'ml.' }));
```

Edit a product:
```js
import { edit } from '@/src/features/products/productsSlice';

dispatch(edit({ id: 'p1', timeCreate: prev.timeCreate, name: 'Whole Milk', amount: 2, unit: 'ml.' }));
```

Remove a product:
```js
import { remove } from '@/src/features/products/productsSlice';

dispatch(remove('p1'));
```
