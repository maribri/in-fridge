# Planner Slice

Location: `src/features/planner/plannerSlice.js`

## State Shape
```ts
// A meal plan entry for a specific day and set (e.g., breakfast)
interface Plan {
  id: string;
  timeCreate: number; // ms since epoch
  date: number;       // ms since epoch for the day (00:00)
  set: 'breakfast' | 'lunch' | 'dinner' | 'snack';
  meals: string[];    // array of meal ids
}

interface PlannerState { value: Plan[] }
```

## Actions
- `add(plan: Plan)`
- `edit(plan: Plan)`
- `remove(id: string)`

Handles `CLEAR` by resetting to `initialState`.

## Selectors
Use `useSelector((state) => state.plans.value)`.

## Examples
Add a plan entry:
```js
import { add } from '@/src/features/planner/plannerSlice';

dispatch(add({
  id: 'pl1',
  timeCreate: Date.now(),
  date: new Date(2025, 0, 1).setHours(0,0,0,0),
  set: 'breakfast',
  meals: ['m1','m2'],
}));
```

Edit a plan entry:
```js
import { edit } from '@/src/features/planner/plannerSlice';

dispatch(edit({ ...plan, meals: [...plan.meals, 'm3'] }));
```

Remove a plan entry:
```js
import { remove } from '@/src/features/planner/plannerSlice';

dispatch(remove('pl1'));
```
