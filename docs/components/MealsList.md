# MealsList

Location: `src/components/MealsList.jsx`

Renders the list of meals with sorting, and provides Add/Edit/Delete controls. Uses Redux `meals` slice and opens `AddMealForm` in a modal for both add and edit flows.

## Props
None.

## Behavior
- Reads meals from `state.meals.value` and products from `state.products.value` (to display ingredient names/units).
- Sorting by `SORTING`.
- Delete dispatches `meals.remove(id)`.
- Add opens `AddMealForm` empty; Edit opens `AddMealForm` with `edit` and `meal` props.

## Usage
```jsx
import MealsList from '@/src/components/MealsList';
import { Route } from 'react-router-dom';

<Route path="/meals" element={<MealsList />} />
```
