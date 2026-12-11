---
name: set-up-a-school
description: Set up a club's school (academy) on SportyPlus from scratch or extend it - locations, programmes and monthly fees, school groups, coaches and academy settings. Use when a club admin wants to start a school, add a programme or group, or bring coaches onto groups.
---

Set the school up in this order; each step needs the ids from the one before.

1. `list_locations`; `create_location` only for places that are missing.
2. `list_programmes`; `save_programme` for each course students are billed for monthly, at a location. Show the user the fee and billing before saving.
3. `list_school_groups`; `create_school_group` with its `programme_id` (or `link_school_group` for an existing group).
4. `add_club_coach` by email with the groups they train. Someone without an account gets an invitation - say so.
5. `get_academy_settings`, then `update_academy_settings` for discounts, payment days, reminders and season end.

Gather what is missing in one round of questions rather than one at a time. Confirm before changing a programme's price or the academy settings. Finish with a summary: what was created, what was changed, who was invited.
