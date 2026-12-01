# OnlyFlow

Skill guide for the OnlyFlow web app (business automation with Official WhatsApp Cloud API, Instagram, ManyFlow and CRM).

## What it does

This Claude directory plugin is **skill only**. It explains how to use the OnlyFlow web app:

- Connect **Official WhatsApp Cloud** via Meta Embedded Signup
- Connect Instagram via Meta OAuth
- Build **ManyFlow** workflows (especially interactive buttons/lists on Official WhatsApp)
- Draft **Meta message templates** for the user to create in the UI
- Navigate CRM, FormFlow and related menus

It does **not** include an MCP connector, does **not** send WhatsApp messages, and does **not** prepare or run bulk recipient campaigns. Those actions stay in the OnlyFlow web app under your account.

## Out of scope for this directory plugin

- Unofficial WhatsApp / paired-device (Evolution) setup or sending
- Building caller-supplied phone/email lists for mass campaigns
- Calling the OnlyFlow API

## How to use

1. Install from the Claude directory, or in Claude Code:
   `/plugin install onlyflow@guipratiko/anthropic`
2. Ask things like "how do I connect Official WhatsApp in OnlyFlow?" or "explain the ManyFlow Condition node for interactive buttons".
3. Apply the steps yourself at `https://app.onlyflow.com.br` while logged in.

## Data

The skill does not collect, store, or send personal data. It only uses the files in this plugin.

Privacy policy: https://onlyflow.com.br/politica-privacidade  
Terms: https://onlyflow.com.br/termos  
Support: https://wa.me/556293557070  

License: MIT
