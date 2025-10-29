# Counter Slice (Demo)

Location: `src/features/counter/counterSlice.js`

## State Shape
```ts
interface CounterState {
  value: number;
  status: 'idle' | 'loading';
}
```

## Actions
- `increment()`
- `decrement()`
- `incrementByAmount(amount: number)`
- `incrementAsync(amount: number)` - thunk using `createAsyncThunk`
- `incrementIfOdd(amount: number)` - conditional thunk

## Selectors
- `selectCount(state) => number`

## Examples
```js
import { useSelector, useDispatch } from 'react-redux';
import { increment, decrement, incrementByAmount, incrementAsync, selectCount } from '@/src/features/counter/counterSlice';

const dispatch = useDispatch();
const count = useSelector(selectCount);

dispatch(increment());
dispatch(incrementByAmount(5));
dispatch(incrementAsync(10));
```
