# Meals Slice

Location: `src/features/meals/mealsSlice.js`

## State Shape
```ts
interface MealIngredient {
  id: string;         // product id
  requiredAmount: number;
}

interface Meal {
  id: string;
  timeCreate: number; // ms since epoch
  name: string;
  products: MealIngredient[]; // ingredients
}

interface MealsState { value: Meal[] }
```

## Actions
- `add(meal: Meal)`
- `edit(meal: Meal)`
- `remove(id: string)`

The reducer uses `findAndReplace` to update items immutably. The slice handles `CLEAR` by resetting to `initialState`.

## Selectors
Use `useSelector((state) => state.meals.value)`.

## Examples
Add a meal:
```js
import { add } from '@/src/features/meals/mealsSlice';

dispatch(add({
  id: 'm1',
  timeCreate: Date.now(),
  name: 'Salad',
  products: [
    { id: 'pTomato', requiredAmount: 400 },
    { id: 'pCucumber', requiredAmount: 300 },
  ],
}));
```

Edit a meal:
```js
import { edit } from '@/src/features/meals/mealsSlice';

dispatch(edit({ ...meal, name: 'Greek Salad' }));
```

Remove a meal:
```js
import { remove } from '@/src/features/meals/mealsSlice';

dispatch(remove('m1'));
```
