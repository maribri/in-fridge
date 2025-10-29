# ProductsList

Location: `src/components/ProductsList.jsx`

Renders the list of products with sorting, and provides Add/Edit/Delete controls. Uses Redux `products` slice and opens modal forms for add/edit.

## Props
None.

## Behavior
- Reads products from `state.products.value`.
- Sorting by `SORTING`: `DATE_DESC`, `DATE_ASC`, `NAME_DESC`, `NAME_ASC`.
- Delete dispatches `products.remove(id)`.
- Add opens `AddProductForm` in a modal; Edit opens `EditProductForm` with the selected `product`.

## Usage
```jsx
import ProductsList from '@/src/components/ProductsList';
import { Route, Routes } from 'react-router-dom';

<Routes>
  <Route path="/" element={<ProductsList />} />
</Routes>
```
