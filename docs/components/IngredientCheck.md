# IngredientCheck

Location: `src/components/IngredientCheck.jsx`

Presentational component for an ingredient row with checkbox-like behavior and quantity input.

## Props
- `product: { id, name, unit }` (required)
- `checked: boolean` — visually indicates selection and styles the input.
- `amountValue: number | string` — current quantity value.
- `errors?: string` — error message displayed next to the input.
- `onAmountChange: (amount: number) => void` — called when the quantity changes.
- `onToogleCheck: () => void` — called when row is toggled/focused.

## Usage
```jsx
<IngredientCheck
  product={{ id: 'p1', name: 'Tomato', unit: 'g.' }}
  checked={true}
  amountValue={400}
  errors={undefined}
  onAmountChange={(amt) => setAmount(amt)}
  onToogleCheck={() => setChecked((v) => !v)}
/>
```
