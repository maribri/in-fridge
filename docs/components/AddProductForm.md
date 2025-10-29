# AddProductForm

Location: `src/components/AddProductForm.jsx`

Form to create a new product entry.

## Props
None.

## Behavior
- Controlled inputs for `name`, `amount`, `unit`.
- On submit dispatches `products.add({ id, timeCreate, name, amount, unit })`.

## Usage
Standalone:
```jsx
import AddProductForm from '@/src/components/AddProductForm';

<AddProductForm />
```

In a modal (as used by `ProductsList`):
```jsx
import Modal from '@/src/components/Modal';
import AddProductForm from '@/src/components/AddProductForm';

<Modal handleClose={onClose}>
  <AddProductForm />
</Modal>
```
