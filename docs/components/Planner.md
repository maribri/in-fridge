# Planner

Location: `src/components/Planner.jsx`

Displays a weekly planner grid with days, sets (breakfast/lunch/dinner/snack), and meals scheduled for each day/set.

## Props
None.

## Behavior
- Reads plans from `state.plans.value` and meals from `state.meals.value`.
- Local `weekStart` state controls the visible week. Prev/Next buttons shift by 1 week.
- For each day, lists plan entries for that date and renders their `set` and associated meal names.
- Add opens `AddPlanForm` in a modal.

## Usage
```jsx
import Planner from '@/src/components/Planner';
import { Route } from 'react-router-dom';

<Route path="/planner" element={<Planner />} />
```
