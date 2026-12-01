# OnlyFlow

Guide and API connector for the OnlyFlow platform, a WhatsApp and Instagram automation tool for businesses.

## What it does

The skill explains how to use the OnlyFlow web app step by step: connecting WhatsApp (official and Evolution) and Instagram, building ManyFlow automation workflows, creating message templates, planning dispatches, and working with the CRM.

With the OnlyFlow MCP connector enabled, Claude can also list your instances, workflows, templates, dispatches and labels, and create inactive workflows or templates in your account.

## How to use

1. Enable the OnlyFlow connector and sign in with your OnlyFlow account (OAuth).
2. Ask Claude things like "list my WhatsApp instances" or "explain how to create a WhatsApp official template".
3. Sensitive actions, such as activating workflows, starting dispatches or sending messages, always ask for your confirmation first.

## Data

The connector sends requests to the OnlyFlow API at back.onlyflow.com.br. Returned data can include names and identifiers of instances, workflows, templates, dispatches, CRM labels, and CRM contact and conversation data, including names and phone numbers, only when needed for your request. Access tokens are never returned. The skill itself does not collect or store personal data.

Privacy policy: https://onlyflow.com.br/politica-privacidade
Terms: https://onlyflow.com.br/termos
Support: https://wa.me/556293557070

License: MIT
