# A daily angle puzzle fixture

Use this checklist to review a date-seeded drawing game. The example product is [Angledle](https://angledle.org/), whose Daily uses a UTC calendar while Unlimited and Archive have their own play sessions. The fixtures below are synthetic and do not reveal current puzzles.

## Isolate the date from the device clock

| Input instant | UTC puzzle key |
| --- | --- |
| `2026-04-01T23:59:59.999Z` | `2026-04-01` |
| `2026-04-02T00:00:00.000Z` | `2026-04-02` |
| `2026-04-01T17:00:00.000-07:00` | `2026-04-02` |
| `2026-04-02T08:00:00.000+08:00` | `2026-04-02` |

```js
import assert from 'node:assert/strict';

const puzzleKey = (instant) => new Date(instant).toISOString().slice(0, 10);

assert.equal(puzzleKey('2026-04-01T23:59:59.999Z'), '2026-04-01');
assert.equal(puzzleKey('2026-04-02T00:00:00.000Z'), '2026-04-02');
assert.equal(puzzleKey('2026-04-01T17:00:00.000-07:00'), '2026-04-02');
assert.equal(puzzleKey('2026-04-02T08:00:00.000+08:00'), '2026-04-02');
```

## Check the browser behavior

1. On the same UTC date, open Daily in two language settings. The labels can change, while the sizes and orientations of the marked angles should match.
2. Start a Daily, navigate to the matching date in Archive, and complete a drawing there. Return to Daily and verify that its earlier answers were preserved.
3. Record the Daily answers immediately before a UTC midnight boundary. Reload after the boundary. Verify that the new date opens a new Daily and that the previous date remains available through Archive.

Log the UTC date, mode, locale, and first incorrect behavior when reporting a failure. Those details help distinguish a generation bug from a state-storage bug.
