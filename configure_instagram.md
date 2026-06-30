# Configure an Instagram Creator Account with Chatwoot

This guide walks through connecting a creator's Instagram account to Chatwoot so
that **comments on the creator's Stories** flow into Chatwoot as conversations,
and so you can **automate sending DMs to the people who comment**.

## What you get at the end

- Story replies/comments land in Chatwoot as incoming messages.
- Each commenter becomes a Chatwoot contact with an open conversation.
- An automation rule (or bot) automatically sends a DM back to each commenter.

---

## Prerequisites

Before starting, make sure you have:

- A **Chatwoot account** with admin access (Cloud or self-hosted).
- The creator's Instagram account converted to a **Professional account**
  (Business or Creator). Personal accounts cannot use the messaging API.
  - In the Instagram app: **Settings → Account type and tools → Switch to
    professional account**.
- A **Facebook Page** linked to the Instagram professional account.
  - Instagram app: **Settings → Business tools and controls → Connect a Facebook
    page**.
- The creator must enable **"Allow access to messages"** in Instagram:
  - Instagram app: **Settings → Messages and story replies → Connected tools →
    Allow access to messages** (toggle ON).
- A **Meta / Facebook account** that is an admin of that Facebook Page.

> Self-hosted only: you must create your own Meta app and set the
> `IG_VERIFY_TOKEN`, Facebook App ID/Secret, and the Instagram OAuth env vars
> (see the Chatwoot self-hosted Instagram channel docs). Chatwoot Cloud already
> ships a configured Meta app, so you can skip app creation.

---

## Step 1 — Add the Instagram inbox in Chatwoot

1. In Chatwoot, go to **Settings → Inboxes → Add Inbox**.
2. Choose **Instagram** as the channel.
3. Click **Continue with Instagram** (or **Sign in with Instagram**).
4. In the Meta/Instagram popup, log in with the account that manages the
   creator's Instagram and **grant all requested permissions** (messaging,
   comments, content access).
5. Select the creator's Instagram professional account from the list.
6. Give the inbox a name (e.g. `Creator IG`) and finish creating it.

At this point Chatwoot receives **Direct Messages** for that account.

---

## Step 2 — Enable Story/comment ingestion

Direct messages work out of the box. To pull in **Story comments and replies**:

1. Confirm the **"Allow access to messages"** toggle is ON in the Instagram app
   (see prerequisites). Story replies are delivered through the messaging
   webhook, so this toggle is required.
2. In the Meta webhook subscription (Cloud handles this automatically; on
   self-hosted verify it), ensure these Instagram webhook fields are subscribed:
   - `messages`
   - `messaging_postbacks`
   - `message_reactions`
   - `comments` / `live_comments` (for feed and Story comments)
   - `mentions`
3. Re-authorize the inbox if you changed permissions:
   **Settings → Inboxes → [your IG inbox] → Configuration → Reauthorize**.

> Note: Instagram only forwards Story interactions while the Story is live
> (24 hours). Replies to an expired Story will not generate webhooks.

### Verify ingestion

1. From a **second** Instagram account, post a Story comment / reply to the
   creator's active Story.
2. Within a few seconds a new conversation should appear in the Chatwoot IG
   inbox, with the commenter as the contact and the comment text as the first
   message.

If nothing appears, see **Troubleshooting** below.

---

## Step 3 — Automate DMs back to commenters

You can auto-reply in three ways. Pick the one that fits.

### Option A — Automation Rule (simplest)

1. Go to **Settings → Automation → Add Automation Rule**.
2. **Name**: `Auto-DM Story commenters`.
3. **Event**: `Conversation Created`.
4. **Conditions**:
   - `Inbox` `is` `Creator IG` (your Instagram inbox).
   - (Optional) `Message` `contains` a keyword to only respond to specific
     comments — e.g. only DM people who comment `LINK`.
5. **Actions**:
   - `Send Message` → write the DM body (e.g. "Thanks for commenting! Here's the
     link you asked for: https://…").
   - (Optional) `Add Label` → `story-lead` so you can track these contacts.
6. Save. New Story-comment conversations now get an automatic DM reply.

### Option B — Canned response + agent bot

Use an **Agent Bot** (Settings → Integrations → Agent Bots, or a Dialogflow/
Captain bot) assigned to the IG inbox when you need branching logic, keyword
detection, or to collect a reply before handing off to a human.

### Option C — API / webhook

For full control, register an outbound webhook or use the Chatwoot Application
API: listen for `conversation_created` on the IG inbox and POST a reply message
to `/api/v1/accounts/{id}/conversations/{id}/messages`. Use this when the DM
content is dynamic (personalized link, generated code, etc.).

> Instagram messaging policy: you can freely message a user **within 24 hours**
> of their last interaction (their comment counts). Outside that window you need
> an approved message tag or the user must message again. Auto-DMs triggered by
> a fresh Story comment are inside the window, so they are allowed.

---

## Step 4 — End-to-end test

1. Post a Story from the creator account.
2. Comment/reply to it from a test account.
3. Confirm in Chatwoot:
   - A conversation is created in the IG inbox.
   - The automation fires and a `Send Message` is logged.
4. Check the **test account's Instagram DMs** — the automated reply should
   arrive there.

---

## Troubleshooting

| Symptom | Likely cause / fix |
| --- | --- |
| No conversations appear at all | "Allow access to messages" is OFF, or the inbox needs **Reauthorize**. |
| DMs work but Story comments don't | `comments`/`live_comments` webhook field not subscribed; or the Story already expired (24h). |
| Auto-DM not sent | Automation conditions too narrow (check inbox + keyword), or you're outside the 24h messaging window. |
| Reauthorize loop / token errors | Facebook Page is no longer linked to the IG account, or the Meta user lost Page admin rights. |
| Self-hosted: webhook not verified | `IG_VERIFY_TOKEN` mismatch between Chatwoot env and the Meta app webhook config. |

---

## Notes & limits

- Instagram requires a **professional account + linked Facebook Page**; personal
  accounts are not supported by the messaging API.
- Story interactions are only delivered while the Story is live (24 hours).
- Respect Instagram's automation and messaging policies — aggressive auto-DMing
  can get the account rate-limited or flagged.
- Permissions and the Meta consent screen change periodically; if the connect
  flow looks different, grant **all** messaging/comment scopes it asks for.
