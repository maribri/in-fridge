# Modal

Location: `src/components/Modal.jsx`

Simple modal using `react-portal` to render children into a portal. Includes a close button that calls `handleClose`.

## Props
- `handleClose: () => void` — required
- `children: React.ReactNode` — content to display

## Usage
```jsx
import Modal from '@/src/components/Modal';

<Modal handleClose={() => setOpen(false)}>
  <div>Your content</div>
</Modal>
```
