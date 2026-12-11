---
name: onboard-staff
description: Give new people access to run a club on SportyPlus - administrators and coaches, invited by email, with the school groups coaches train. Use when a club admin wants to add a colleague, a coach or a front-desk person, or review who has admin access.
---

1. `list_club_admins` to see who already has access.
2. For each new person, settle the role: administrator (`add_club_admin`) or coach (`add_club_coach` with their groups from `list_school_groups`).
3. Show the list - name, email, role, groups - and get the user's agreement. Admin access lets the person change everything in the club, so say that.
4. Add them. People without an account are invited by email; report who was invited and who was added directly.

To take access away, use `remove_club_admin` only after the user confirms by name.
