# OnlyFlow

Guide for the OnlyFlow web app, with the OnlyFlow server declared by this plugin so each user can sign in to their account.

## What it does

This Claude directory plugin explains how to use the OnlyFlow web app and declares the OnlyFlow server named `onlyflow`.

- Connect **Official WhatsApp Cloud** via Meta Embedded Signup
- Connect Instagram via Meta OAuth
- Build **ManyFlow** workflows (especially interactive buttons/lists on Official WhatsApp)
- Draft **Meta message templates** for the user to create in the UI
- Navigate CRM, FormFlow and related menus
- After the user signs in, read account data through the declared server

When the plugin is enabled, Claude asks to connect the declared server. The user signs in on the OnlyFlow login page and authorizes access. The plugin does not ask for a password or token.

Sending a message or starting a campaign through the declared server requires explicit confirmation from the user. Building campaigns from recipient lists stays in the OnlyFlow web app.

## How to use

1. Install from the Claude directory, or in Claude Code:
   `/plugin install onlyflow@guipratiko/anthropic`
2. When Claude asks to connect the declared OnlyFlow server, sign in to the OnlyFlow account and authorize access.
3. Ask things like "how do I connect Official WhatsApp in OnlyFlow?" or "explain the ManyFlow Condition node for interactive buttons".
4. Apply UI steps in the OnlyFlow web app while logged in.

## Data

The skill files do not collect personal data by themselves. After sign-in, the declared server reads account data that the user authorized. The plugin does not store the account password.

Privacy policy and terms are listed on the plugin listing. Support is available from the OnlyFlow account.

License: MIT
