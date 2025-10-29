# EditProductForm

Location: `src/components/EditProductForm.jsx`

Form to edit an existing product.

## Props
- `product: { id, timeCreate, name, amount, unit }` (required)

## Behavior
- Initializes local state from `props.product`.
- On submit dispatches `products.edit(product)` with the updated fields.

## Usage
```jsx
import Modal from '@/src/components/Modal';
import EditProductForm from '@/src/components/EditProductForm';

<Modal handleClose={onClose}>
  <EditProductForm product={product} />
</Modal>
```
