# Constants

Location: `src/app/constants.js`

## SORTING
Sorting keys used by lists:
- `NAME_ASC`
- `NAME_DESC`
- `DATE_ASC`
- `DATE_DESC`

Example:
```js
import { SORTING } from '@/src/app/constants';

const [sorting, setSorting] = useState(SORTING.DATE_DESC);
```

## DAYS
Array of weekday names `['Sunday', 'Monday', ...]`.

## MONTHS
Array of month abbreviations `['Jan.', 'Feb.', ...]`.
