# AddMealForm

Location: `src/components/AddMealForm.jsx`

Form to create or edit a meal by selecting products and specifying required amounts.

## Props
- `edit?: boolean` — when true, behaves as an editor.
- `meal?: { id, timeCreate, name, products: { id, requiredAmount }[] }` — required when `edit` is true.

## Behavior
- Reads available products from `state.products.value`.
- Maintains local `name` and `productsValue` (list of `{id, requiredAmount, checked}`) derived from available products and optional `meal`.
- Validates that all checked items have a non-negative `requiredAmount`.
- On submit:
  - `edit=false`: dispatches `meals.add({...})` with a new id and current time.
  - `edit=true`: dispatches `meals.edit({...})` preserving `id` and `timeCreate`.

## Usage
Add new meal:
```jsx
<AddMealForm />
```

Edit meal in a modal:
```jsx
<Modal handleClose={onClose}>
  <AddMealForm edit meal={meal} />
</Modal>
```
