# @townhall/shared

Shared utilities library for Townhall applications.

## Installation

For local development:
```bash
npm install file:../shared-library
```

For production (when published to npm):
```bash
npm install @townhall/shared
```

## Usage

### userId utilities

```javascript
import { getUserId } from '@townhall/shared/utils/userId';
// or
import { getUserId } from '@townhall/shared';

const userId = getUserId();
```

### dateFormat utilities

```javascript
import { formatRelativeTime, formatDateTime } from '@townhall/shared/utils/dateFormat';
// or
import { formatRelativeTime, formatDateTime } from '@townhall/shared';

const relative = formatRelativeTime(timestamp); // "2 hours ago"
const datetime = formatDateTime(timestamp); // "Dec 10, 2024 at 3:45 PM"
```

## Exports

- `./utils/userId` - User ID utilities
- `./utils/dateFormat` - Date formatting utilities
