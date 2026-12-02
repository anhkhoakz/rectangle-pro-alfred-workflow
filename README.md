# Alfred Rectangle Pro

An Alfred workflow for quickly finding and executing [Rectangle Pro](https://github.com/rxhanson/RectanglePro-Community) actions.

The workflow uses a single entry point, one shared action list, and one URL execution step. This avoids maintaining multiple Keywords and List Filters with duplicated structures.

## Workflow structure

```text
Keyword: rp
    │
    ▼
List Filter
    │
    ▼
Open URL
    │
    ▼
Rectangle Pro
```

| Component      | Responsibility                               |
| -------------- | -------------------------------------------- |
| `rp` — Keyword | The workflow's single entry point            |
| List Filter    | Searches the list containing 108 actions     |
| Open URL       | Opens the URL scheme for the selected action |

## Usage

1. Open Alfred and type `rp`.
2. Enter an action name, action identifier, or category keyword to filter the results.
3. Select the action you want to run.
4. Alfred passes the selected URL scheme to Rectangle Pro.

Each action title includes its category, so you can search by category:

| Query     | Results           |
| --------- | ----------------- |
| `window`  | Window Management |
| `layout`  | Layout & Position |
| `display` | Display & Spaces  |
| `stash`   | Stash & Pin       |
| `control` | Window Control    |

You can also search directly by action name or identifier, for example `left-half`, `maximize`, or `stash-left`.

## Action categories

| Category          | Actions |
| ----------------- | ------: |
| Window Management |      35 |
| Layout & Position |      47 |
| Display & Spaces  |       8 |
| Stash & Pin       |      11 |
| Window Control    |       7 |
| **Total**         | **108** |

## References

- [Rectangle Pro Community](https://github.com/rxhanson/RectanglePro-Community)
