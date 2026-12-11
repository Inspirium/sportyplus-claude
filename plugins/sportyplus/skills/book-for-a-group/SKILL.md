---
name: book-for-a-group
description: Book courts on SportyPlus as the club's staff - for a member, a school group or a named hold, once or weekly - checking for free slots and conflicts first. Use when a club admin wants to reserve court time, set up a group's weekly training slot or block courts.
---

1. `list_courts` and `list_reservation_categories`; `list_school_groups` or `search_members` for who it is for.
2. `find_free_slots` (and `get_court_schedule` when the user names a court and time) to check the slot is free for every week asked.
3. Present the plan: court, day and time, length, weeks, who is booked, and the price from `get_court_prices`. Point out any week that clashes.
4. After the user agrees, `book_court` (with a weekly repeat if asked), or `block_courts` to close several courts.

Players are notified and asked to pay as at the desk, so confirm first. Times without an offset are the club's local time.
