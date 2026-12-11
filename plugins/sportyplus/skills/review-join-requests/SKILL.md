---
name: review-join-requests
description: Go through the people asking to join a club on SportyPlus and approve or reject them. Use when a club admin asks about pending members, join requests or who is waiting to be let in.
---

1. `list_join_requests` for the club.
2. For each person, show name, email and when they asked; use `search_members` or `get_member` if the user wants to check someone.
3. Ask the user for a decision on all of them in one list (approve / reject / skip).
4. Apply with `approve_join_request` and `reject_join_request` - only the ones the user decided.

Each person is notified of the decision, so never approve or reject without the user's explicit answer. End with who was approved, rejected and left waiting.
