# SportyPlus for Claude

SportyPlus is the platform sports clubs run on. This plugin connects Claude Code to your club on SportyPlus and adds skills for the work club staff do every week:

- **set-up-a-school**: locations, programmes and monthly fees, school groups, coaches and academy settings.
- **weekly-court-report**: how full the courts were and what they earned, compared with the period before.
- **review-join-requests**: go through the people asking to join, and approve or reject them.
- **book-for-a-group**: book courts for a member, a school group or a named hold, once or weekly.
- **onboard-staff**: invite administrators and coaches, with the groups coaches train.

Claude acts as you, in one club, and asks before changing anything that affects other people. It never charges a card or moves money. It can record a bank transfer against an order, as you can in the admin.

Documentation: https://docs.sporty.plus/en/interface/settings/ai-agents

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
