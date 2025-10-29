# Utility: findAndReplace

Location: `src/utils/findAndReplace.js`

## replace(array, index, value)
- Returns a new array with the element at `index` replaced by `value`.

```js
import { replace } from '@/src/utils/findAndReplace';

const arr = [1,2,3];
const next = replace(arr, 1, 9); // [1,9,3]
```

## default export: findAndReplace(array, findPredicate, replaceCallbackOrItem)
- Finds an item using `findPredicate` (same signature as `Array.prototype.findIndex`).
- If not found, returns the original array.
- If `replaceCallbackOrItem` is a function, it receives the old value and must return a new value.
- Otherwise, it is used as the replacement value.

```js
import findAndReplace from '@/src/utils/findAndReplace';

const products = [
  { id: 'a', amount: 1 },
  { id: 'b', amount: 2 },
];

// Replace by value
const next1 = findAndReplace(products, (p) => p.id === 'a', { id: 'a', amount: 5 });

// Replace by callback
const next2 = findAndReplace(products, (p) => p.id === 'b', (prev) => ({ ...prev, amount: prev.amount + 3 }));
```
