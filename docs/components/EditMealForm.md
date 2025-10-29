# EditMealForm (legacy)

Location: `src/components/EditMealForm.jsx`

An older edit form for meals. The current UI uses `AddMealForm` with the `edit` prop for editing. This component remains exported but is not wired by default.

## Props
- `meal: { id, timeCreate, name, products }` (required)

## Behavior
- Initializes local state from `meal` and allows changing name and quantities.
- On submit dispatches `meals.edit(...)`.

## Usage
```jsx
import EditMealForm from '@/src/components/EditMealForm';

<EditMealForm meal={meal} />
```
