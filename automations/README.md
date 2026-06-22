# Automations

Recipes for wiring AI into automated workflows: something happens, AI processes it, a result lands somewhere useful, without you in the loop for every step. The point is to take the work you already do by hand - triaging, enriching, summarising - and let a trigger fire it off automatically.

There are two ways to build these, and you should pick by how much you want to own:

- **No-code** (Zapier, Make, n8n): you wire steps together in a visual builder. A trigger step, an AI step, an action step. Fast to stand up, easy to change, no deployment. Best when the logic is linear and you want it running today. (n8n is self-hostable if you want to keep data in-house.)
- **Code** (a script plus the model's API): you call the API yourself from a script, a function, or a cron job. More work to build, but you get full control over logic, error handling, and where the data goes. Best when the no-code path gets cramped or the data is sensitive.

Each recipe below is a step list. The AI step is shown with the actual prompt so you can lift it straight in. Fill in the `[brackets]`.

---

## Recipe 1: incoming email -> AI triage -> labeled draft

Trigger: a new email arrives in [inbox / label].

Steps:
1. **Trigger** - new email in [inbox]. Capture sender, subject, and body.
2. **AI step - classify and draft.** Prompt:
   ```
   You triage incoming email for [me / role].
   Email: {{sender}} / {{subject}} / {{body}}

   Return JSON:
   {
     "category": one of [sales, support, personal, noise],
     "priority": one of [now, today, whenever],
     "draft_reply": a short reply in a [direct / warm] voice, or "" if no reply is needed
   }
   ```
3. **Action - apply label** using `category` and `priority`.
4. **Action - save draft** (not send) using `draft_reply` if it is non-empty.

Human checkpoint: drafts are saved, never auto-sent. You read and send. The AI sorts and writes; a person approves anything that leaves your outbox.

Build it in: Zapier/Make (Gmail trigger -> AI step -> Gmail label + create draft), or a script on a mailbox poll.

---

## Recipe 2: new row in a sheet -> AI enrichment

Trigger: a new row is added to [spreadsheet / tab].

Steps:
1. **Trigger** - new row in [sheet]. Read the row's [company / name / URL].
2. **AI step - enrich.** Prompt:
   ```
   You enrich a CRM-style row.
   Input: {{company_name}} / {{website}}

   Return JSON:
   {
     "one_line": one sentence on what they do,
     "segment": best-fit segment from [list your segments],
     "fit_score": 1 to 5 for fit with [your ICP],
     "confidence": low | medium | high
   }
   Use only what you can support. If you cannot tell, set the field to "unknown".
   ```
3. **Action - write back** each field into its column on the same row.
4. **Optional - flag for review** any row where `confidence` is low.

Human checkpoint: low-confidence enrichments get flagged, not trusted silently. Treat AI-filled fields as a first pass a person spot-checks, especially anything that drives outreach.

Build it in: Make/n8n (Sheets trigger -> AI step -> Sheets update), or a script triggered on sheet change.

---

## Recipe 3: webhook -> AI summary -> Slack

Trigger: a webhook fires from [tool, e.g. a form, a CI run, a new signup].

Steps:
1. **Trigger** - webhook received with [payload].
2. **AI step - summarise.** Prompt:
   ```
   You summarise an event for a busy [team / channel].
   Event payload: {{payload}}

   Return:
   - One line: what happened.
   - Why it matters: one line, or "routine" if it does not.
   - Suggested action: one line, or "none".
   Keep it under 40 words total. No filler.
   ```
3. **Action - post to Slack** in [#channel], formatted as the three lines above.
4. **Optional - route by urgency**: if the summary flags action, @mention [owner].

Human checkpoint: the summary informs, it does not act. Anything beyond posting a message - closing a ticket, paying an invoice, replying to a customer - stays with a person who reads the Slack post first.

Build it in: any of the three no-code tools (Webhook trigger -> AI step -> Slack), or a small web endpoint.

---

## On the human checkpoint

The pattern in all three recipes is the same: let AI do the reading, sorting, and drafting; keep a human on the step where something irreversible or external happens. Sending an email, writing to a customer record, moving money, closing a ticket - those want a person until the automation has earned trust on a long run of real cases.

Premature full autonomy is the common failure. It looks like a time-save right up until the one bad output goes out unsupervised. Start with a human approving the final step, watch it for a few weeks, and only remove yourself from steps the automation has proven it handles well.
