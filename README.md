# MasterMind v2

**Product requirements | Non-production web MVP | Approved interaction design**

MasterMind helps an employee get an answer from another team without first having to know whom to ask.
If a readable document answers the question, the employee gets an answer with a citation in chat.
If the documentation is genuinely missing, the employee can send a question to the team that owns the topic and read its reply in the same chat.

**Answering this employee and documenting the answer for everyone else are separate actions.**
A responder can answer the employee today without turning a private Jira exchange into company knowledge.
The next employee gets a cited answer only after someone updates a document that employee can read.

This README specifies what to build, not what is deployed.
The reviewed HTML wireframe simulates the interactions with fictional people and documents; it does not sign into Confluence, SharePoint, or Jira.

## People and scope

| Person or system | Responsibility |
| --- | --- |
| Employee, e.g. Priya in Support | Signs in with email, asks questions in private chats, approves a team handoff, and follows her own requests. |
| Designated responder, e.g. Marco in Equipment | Works in the owning team's Jira queue, marks a reply safe for the requester, and updates documentation manually. |
| Later asker, e.g. Sam | Can benefit from the document update, but cannot see Priya's request or Marco's private reply to her. |
| MasterMind | Checks source access, retrieves evidence, suggests an owner and a documentation destination, tracks the request privately, and notifies the requester in the app. |

Each demo account has one preset team; there is no team picker at sign-in.
Anyone can ask a question, but only designated responders handle their team's requests.
Team membership determines responsibility, not permission to read a page or file.
Start with one named Confluence Cloud space **and** one named SharePoint library; show both near the chat composer and label fictional data as sample data.
Employees do not configure connectors in the chat UI.

## One question, end to end

1. **Ask.** Priya selects **New chat** and sends “Where and when can I return a loaner?”
   The first nonblank send creates one conversation in history; opening a new composer, typing, or sending whitespace creates none.
   The answer cites the readable return instructions, and Priya can open the source.
2. **Follow up.** Priya asks “What about Saturday?” in the loaner chat.
   The assistant knows what “Saturday” refers to from *this chat*, but checks the sources again before making a factual claim.
   If the same question is ambiguous in another chat, it asks for clarification instead of borrowing context or opening a ticket.
3. **Offer a handoff.** The sources were checked successfully, but the loaner instructions do not cover Saturdays.
   Show **No answer in the sources we checked** and an unsent **Proposed Jira ticket** with a concrete standalone question, its topic, and the owning team.
   Priya can edit “Where can employees return loaners on Saturdays?”, change the topic, and inspect the destination before confirming.
4. **Route.** The topic maps to Equipment, not to Priya's team.
   Changing the topic updates the proposed destination and preview.
   Only Priya's approved **question and topic** go to the named team; do not include her identity, chat history, or source excerpts.
   MasterMind privately associates her chat and request with the Jira issue so she can receive the answer.
5. **Answer in Jira.** Marco sees the question in Equipment's queue, not in a second MasterMind inbox.
   MasterMind suggests a documentation destination, such as the Loaner Returns page; Marco can choose a different one.
   He writes a requester-safe answer and explicitly marks it **Answer ready**.
   An ordinary Jira comment or a transition to **Done** does not deliver an answer.
6. **Read now.** Priya sees **New reply** in **My Requests** and opens the request in its original chat.
   She can read the **Private team reply** without opening Jira or waiting for Marco to write documentation.
   Do not present that reply as a cited document answer or expose the rest of the Jira discussion.
7. **Reuse later.** Marco manually edits the selected Confluence page or SharePoint document.
   Only after the update is indexed can Sam get a cited Saturday answer, and only if Sam can currently read that document.
   MasterMind does not publish the edit or use the ticket itself as a retrieval source.

## What counts as a documentation gap?

An empty search result is not sufficient to offer Jira.
The decision depends on whether we understood the question, could check the agreed sources, and found evidence the requester may use.

| Situation | What the employee sees | Jira behavior |
| --- | --- | --- |
| Readable evidence answers the question | Answer with a link to the supporting page or file | No ticket |
| Follow-up is ambiguous | A clarifying question in the current chat | No ticket |
| Access, source availability, or completeness cannot be verified | “I couldn't verify an answer,” with retry when useful; no hints about hidden items | No ticket |
| Sources checked successfully; evidence missing; owner known | An editable proposal with topic, question, and destination | Create only after explicit confirmation |
| Verified gap but no known owner for the chosen topic | Explain that the app cannot route the request; allow a different supported topic | Sending is unavailable; never guess a Jira project |

## Wireframes: screens and transitions

The clickable reference is a standalone, rough HTML prototype called `wireframes.html`.
It starts after sign-in and uses separate controls to simulate Jira, document editing, and indexing.
Those controls are for walking the demo, not features to implement inside MasterMind.
The screen map below captures the design without requiring the prototype.

```text
MASTERMIND / EMPLOYEE WEB APP                  EXTERNAL TOOLS

New chat -> first send -> saved chat
    |
    +-- Cited answer -> open source ---------> Confluence or SharePoint
    +-- Unclear question -> clarify in chat
    +-- Incomplete check -> retry, no ticket
    +-- Verified gap -> Proposed Jira ticket
                           |
                           +-- Unknown owner -> no send
                           +-- Review, edit, confirm ----> Owning team's Jira queue
                                                                  |
My Requests: Awaiting team reply                                  | Answer ready
My Requests: New reply <------------------------------------------+
    |                                                             |
    +-- Open original chat -> Private team reply                  | Manual edit
                                                                  v
Later asker's chat -> new cited answer <--- indexed, readable document
```

| Surface | Design detail to preserve |
| --- | --- |
| Chat list and composer | Multiple ongoing chats, an empty draft outside history, and conversation-specific follow-ups. |
| Answer in chat | Distinguish a cited answer, a clarification, an unverified result, a ticket draft, and a private team reply in words, not just color. |
| Handoff review | Show **What Jira receives** as the topic and standalone question change; show the team separately as the destination. |
| Jira responder view (simulated) | Keep story points and other planning fields with the team; employees are not asked to estimate work. |
| My Requests | List only the signed-in employee's requests, distinguish waiting from a new reply, and return to the relevant message in the original chat. |
| Document editor (simulated) | Show that saving a document and indexing its new version happen separately from approving the private reply. |

## Backend plan and boundaries

- **Identity and storage:** Use Supabase email Auth and Postgres for accounts, trusted team assignments, private chats/messages, requests, reply events, and notifications.
  Enforce ownership on the server and with database row-level security; a verified email alone is not a grant to a source.
- **Source retrieval:** Start with Postgres full-text search and pgvector over the two selected source collections.
  Track source identity, link, version, and access; check current permission before passing evidence to the model or displaying protected material, including previously cited content.
  If access changes or a document disappears, do not expose its old text, title, or citation through chat history or a notification.
- **AI:** Use authorized passages to generate answers and attach citations that support the factual claims.
  Azure-hosted chat and embeddings are the intended option if the chosen account, region, and models are available; the MVP does not assume a deployment, quota, or credit entitlement.
  The model does not grant access, create tickets, or decide that a responder approved an answer.
- **Jira:** Keep topic-to-team routing and credentials server-side.
  Create an issue only for the confirmed request; a retry must not produce another ticket or duplicate a reply alert.
  A live destination's required-field configuration must be satisfied without inventing planning values; if it prevents creation, report that the request was not sent.
- **Updates:** Detect the designated responder's explicit answer-ready action, associate it with the original request, and notify only that requester in the app.
  A source-backed answer, a private team reply, and an internal Jira comment are three different things.

## MVP acceptance checks

Use fictional accounts and documents for local checks.
The four wireframe scenarios exercise the main handoff, incomplete access, unclear follow-up, and unknown ownership; passing the simulation is not proof of live connector behavior.

| Check | Passing result |
| --- | --- |
| New chat and context isolation | Repeatedly opening New chat creates no history rows; the first nonblank send creates exactly one; a different chat does not inherit the loaner topic. |
| Evidence from both sources | A permitted employee can open the cited Confluence or SharePoint source; a differently authorized employee gets no restricted content or clues. |
| Missing evidence vs. missing access | Only the verified gap offers a handoff; an unavailable source or uncertain access offers no ticket. |
| Ticket review | Editing the question or topic updates the preview; canceling sends nothing; a topic without an owner cannot be sent. |
| Reply delivery | An ordinary comment and Done leave the request awaiting a reply; Answer ready produces one in-app update and reveals only the approved reply to the requester. |
| Knowledge reuse | Before documentation is indexed, Sam cannot get Marco's Jira text; afterward Sam can get a cited answer only while the updated document is readable. |
| Revoked access | Removing document access prevents new retrieval and redisplay of protected source content in old answers, citations, and notifications. |

## Deliberately outside this MVP

No production release, GitHub CI requirement, competitor benchmarking, native mobile app, Slack/email notifications, Teams ingestion, tenant-wide crawling, employee connector administration, separate responder inbox, or automatic documentation publishing.
The deliverable is a web demo of the question-to-answer loop, not a replacement for Jira or a new system of record for company documentation.
