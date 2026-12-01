# Evolution broadcasts (non-official)

Route: **Broadcasts** → `/disparos`  
Prerequisite: Evolution instance **connected** at `/gerenciador-conexoes`.

## Step 1 — Template (Templates tab)
1. `/disparos` → **Templates** tab
2. **Create Template**
3. Name, type (text, image, video, audio, file, location, contact, sequence)
4. Variables: `$firstName`, `$lastName`, `$fullName`, `$formattedPhone`, `$originalPhone`
5. **Save Template**

## Step 2 — Broadcast (Broadcasts tab)
1. **Broadcasts** tab → **Create Broadcast**
2. Basics: name, Evolution instance, template
3. Contacts: `name;number` list, CSV, or Chat kanban columns → validate
4. Settings: speed (Normal ~30s recommended), mirror in CRM, etc.
5. Review and start

## Start limits
Max 1,000 contacts/month (renews on subscription date).

## Never
Answer "non-official broadcast" with `/documentacao` REST unless they ask for code/external integration.
