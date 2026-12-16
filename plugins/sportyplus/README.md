# SportyPlus for Claude

SportyPlus is the platform sports clubs run on. This plugin connects Claude Code to your club on SportyPlus and adds skills for the work club staff do every week:

- **set-up-a-school**: locations, programmes and monthly fees, school groups, coaches and academy settings.
- **weekly-court-report**: how full the courts were and what they earned, compared with the period before.
- **review-join-requests**: go through the people asking to join, and approve or reject them.
- **book-for-a-group**: book courts for a member, a school group or a named hold, once or weekly.
- **onboard-staff**: invite administrators and coaches, with the groups coaches train.

Claude acts as you, in one club, and is told to confirm bookings, emails, notices, publishing, prices and access changes before making them; attendance, arrivals and ticket check-ins are recorded directly. It never charges a card or takes a payment. Some actions move money as the admin does: cancelling a booking refunds its players to their club wallets, importing members can give them opening wallet credit, and a bank transfer can be recorded as paying an order.

Documentation: https://docs.sporty.plus/en/interface/settings/ai-agents

## What the SportyPlus tools can do

The plugin connects to the SportyPlus server at `https://api.sporty.plus/mcp`. Its tools read and change one club's records, with the same rights as the administrator whose token it uses, and everything they change is recorded in the club's change log under that administrator's name. Claude is told to confirm the actions below before taking them. In plain words, the tools can:

- **Send messages to people.** Email campaigns to members (`send_club_email`, `send_club_email_test`); school notices to students and their parents or guardians, in the member app with a push notification and by email (`send_notice`); permission slips and reminders to sign them (`send_permission_request`, `remind_permission_request`); payment reminders, orders and invoices by email (`send_order_reminder`, `remind_subscription_payment`, `resend_order_email`, `resend_invoice`); invitations to administer or coach, and to events (`add_club_admin`, `add_club_coach`, `resend_invitation`, `invite_to_event`). Booking changes and decisions on join, enrolment and competition requests notify the people they concern.
- **Publish.** Posts to the club's connected social media accounts (`create_social_post`); news posts, website pages, FAQ entries and homepage sections on the club's website; events, tickets, shop products, coach pages and competitions in the member app (`set_news_post_status`, `set_website_page_status`, `set_event_status`, `set_coach_page_status`, `update_shop_product` and others).
- **Delete or cancel.** Cancel and move bookings (`cancel_reservation`, `move_reservation`, `clear_league_schedule`); delete an empty school group (`delete_school_group`); remove court hours, competition stages, FAQ entries and mailing-list subscribers; end or cancel memberships and subscriptions (`end_membership`, `cancel_subscription`); withdraw students from groups; archive pages, posts and products.
- **Money.** Set prices and fees; issue a month's school orders (`issue_academy_orders`); record a bank transfer as paying an order (`match_bank_payment`, `confirm_bank_proposals`); pause, resume and cancel billing. Cancelling a booking (`cancel_reservation`) refunds its players to their club wallets, as a cancellation at the desk does, and importing members (`import_members`) can give them opening wallet credit. The tools **never charge a card, take a payment or refund to a card**; members pay the club as they always do.
- **Change access.** Add and remove club administrators and coaches (`add_club_admin`, `remove_club_admin`, `add_club_coach`, `revoke_invitation`); let people join or remove them (`approve_join_request`, `reject_join_request`, `remove_member`); give, change and end memberships and their booking rules; change club-wide booking rules (`update_booking_rules`).

The tools cannot delete a member's account, read card details, or reach a club the connected administrator does not run.

## Children's data

Many clubs on SportyPlus run schools for children. Through the plugin, the club's staff can read and change the school's own records about the children it teaches: their names and dates of birth, the groups they train in, attendance, enrolment, orders and billing, certificates, whether a permission slip is signed, and their parents' or guardians' names and contact details. The tools do not return medical documents or the answers on permission slips, which can hold health information; those are read in the SportyPlus admin only. An enrolment request (`get_enrolment_request`) does include the parent's answers to the club's own form questions, so it can hold health details if the club asked for them.

How this data is used:

- The club is the controller of its members' and students' data, and SportyPlus processes it for the club as its processor (see the privacy policy below). The club decides who on its staff has access, and informs families through its own privacy notice.
- The data is used only to answer the request of the staff member who connected and to make the changes they confirm, such as marking attendance, placing a student in a group, or sending a notice to the families. Only club administrators can connect.
- What a tool returns goes into the staff member's Claude conversation. Staff should share only what the task needs, and follow the club's own rules about children's data.

## Cameras, recordings and attendance

Some tools concern other people being recorded or tracked:

- **Court cameras.** `list_cameras` lists the club's cameras; `update_camera` can put a camera on a court, which makes it record that court's bookings, take it off, switch it on or off, or make it private (visible to the club's administrators only). Claude confirms the camera and the court with the administrator before it does. The tools never show or download video. Players are told: the member app marks every court with a camera with a video icon when they book, every player in the booking gets its recording in the app, and using a recording for AI analysis is the players' own choice. The club, as controller, must also tell people at the venue that courts are filmed.
- **Attendance and arrivals.** `mark_attendance` and `get_session_attendance` record and read whether a student came to a school session, and `mark_arrival` checks a booking in at the desk. These are the same records staff keep in the admin; students and their parents see the attendance in the member app, on the group's page.

## Before you install

You need to be an administrator of a club on SportyPlus. Create a token for your club:

1. In the SportyPlus admin, open **Club Admin → Settings → AI agents**.
2. Under your club, choose **Create token**, give it a name such as *Claude Code*, and confirm with your password.
3. Copy the token. It is shown only once.

Treat the token like a password. It works for one club and expires (90 days by default); revoke it on the same page at any time.

## Install

In Claude Code:

```
/plugin marketplace add Inspirium/sportyplus-claude
/plugin install sportyplus@sportyplus
```

Claude Code asks for the token when you install and keeps it in its credential store. To change it later, for a new token or another club, run `/plugin configure sportyplus@sportyplus`.

The plugin needs Claude Code. In claude.ai and Claude Desktop, connect SportyPlus as a custom connector instead, as the documentation describes.

Support: https://www.sporty.plus/contact · Privacy: https://www.sporty.plus/privacy · Terms: https://www.sporty.plus/terms
