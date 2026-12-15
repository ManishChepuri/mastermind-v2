# MasterMind v2

**Product requirements and design handoff | Non-production web MVP**

MasterMind helps an employee get an answer from another team without first having to know whom to ask.
If a readable document answers the question, the employee gets an answer with a citation in chat.
If the documentation is genuinely missing, the employee can send a question to the team that owns the topic and read its reply in the same chat.

**Answering this employee and documenting the answer for everyone else are separate actions.**
A responder can answer the employee today without turning a private Jira exchange into company knowledge.
The next employee gets a cited answer only after someone updates a document that employee can read.

This README specifies what to build, not what is deployed.
The reviewed HTML wireframe simulates the interactions with fictional people and documents; it does not sign into Confluence, SharePoint, or Jira.

## Design handoff: the first five minutes

Design a working web demo that a visitor can try without their own account, an organization setup wizard, or a colleague online to help.
Success is not reaching a dashboard: it is choosing an employee, asking a job-relevant question, and understanding either where the answer came from or who will answer next.
The reviewed wireframe covers the question-to-answer loop; it starts *after* login and does not yet depict the entry and admin screens specified here.
**Delivery handoff:** Claude Design supplies the frontend design as a ZIP; the frontend implementation then turns that design into the web app.
The project team implements the backend logic and integrations from separately reviewed GitHub issues.
The frontend and backend meet at the operations and states below: starting a demo session, asking a question, previewing and sending a request, reading a private reply, and changing permitted team membership.
The visual style is open.
Items marked **design default** give Claude Design something concrete to draw without treating an undecided product choice as approved.

### Demo login and seeded cast

Offer exactly **three preset MasterMind logins**, one for each role: `team_member`, `team_admin`, and `org_admin`.
These are three playable employees, not the only people in the fictional organization.
The login page shows each person's name, job title, team, role in plain language, and one action that makes their job tangible.
There is no public signup, personal email prerequisite, team picker, or Atlassian/Microsoft login on this page.
Display **Demo · Fictional data** and keep the active employee visible after entry.

| Sample login card | Job context | First useful action |
| --- | --- | --- |
| **Priya · Utility · Team member** | Field technician finishing a weekend shift | Ask “Where and when can I return a loaner?” and follow up about Saturday. |
| **Daniel · Delivery · Team admin** | Delivery lead onboarding a dispatcher | Add an existing fictional employee to Delivery, or ask about a delivery handoff. |
| **Alex · Operations · Org admin** | Coordinator working across teams | Choose a team, inspect its roster, and add a seeded employee to it. |

The roster and job titles above are **design defaults**, not finalized assignments.
Job context suggests relevant questions; it does not stop Priya from asking a Delivery question.
The topic determines the owning team, and current source access determines what the answer may quote.

### A visitor is not a persona

Usually **one visitor** will use the demo at a time; that is a planning assumption, not a limit.
If two visitors both enter as Priya, they get the same fictional title, role, and starter examples but **separate conversations**.
Visitor B cannot see A's sidebar history, inherit A's follow-up context, or open A's private chat by copying its URL.
My Requests and reply notifications must lead back to the originating visitor's conversation, not broadcast to everyone playing Priya.
This does not require three organizations or a separate Jira site for every visitor.

### Roles and authority

| Action | Team member | Team admin | Org admin |
| --- | --- | --- | --- |
| Ask, follow up, approve a handoff, read own requests | Yes | Yes | Yes |
| Add an existing demo employee to a team | No | Own team (design default) | Choose a team in the demo organization (design default) |
| See another visitor's private chat | No | No | No |
| Read a restricted source solely because of the app role | No | No | No |

An admin must be able to demonstrate **adding a user to a team**; a regular member uses the question-and-request experience without management controls.
The precise split between the two admin roles is still under review; the table is intentionally narrow.
Do not invent billing, role promotion, account deletion, or access overrides.
A designated responder, such as Marco in Equipment, works in the owning team's Jira queue.
Responding is a team responsibility, not a fourth playable login or an automatic privilege of every admin.

### Seeded content

Begin with one named Confluence Cloud space **and** one named SharePoint library; label both near the composer.
Use **Operations Handbook** and **Field Procedures** as sample names.
Seed a cited weekday loaner policy, an intentional Saturday gap, Equipment as its known owner, and a different topic such as delivery handoffs to demonstrate chat isolation.
Provide an existing fictional employee who is not on Daniel's team so the membership action works on a first visit.
All demo people, initial teams, memberships, documents, and example prompts are supplied; the visitor configures none of them.

## One question, end to end

1. **Ask.** The visitor chooses Priya from Utility, selects **New chat**, and sends “Where and when can I return a loaner?”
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

Demo login -> choose employee -> workspace
    +-- Admin only: team membership -> add seeded employee
    +-- New chat -> first send -> saved chat

Inside a chat:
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

## Screen specifications for Claude Design

Design a responsive web app, not separate mobile and desktop products.
The primary loop lives in the conversation; employee identity, My Requests, and role-appropriate navigation should be reachable without interrupting it.

| Screen or state | Content and hierarchy | Interaction and result |
| --- | --- | --- |
| 01 · Demo login | **Choose a demo employee**, three employee cards, fictional-data notice. Lead with people, not a generic email field. | Design default: **Continue as Priya** opens her workspace. If supplied credentials are chosen later, identify which fictional login to use; never ask for a personal email. |
| 02 · New chat | Active identity, chat history, **New chat**, **My Requests**, composer, named sources, and a job-relevant starter prompt. Only admins see membership navigation. | Opening or typing in a blank composer creates no history row. A first nonblank send creates one chat; indicate progress without displaying a completed answer prematurely. |
| 03 · Supported answer | Show the question, a concise answer, and citations labeled with provider and document title. Keep follow-up entry nearby. | Open a readable source or continue this chat. If source access cannot be verified, do not show a cached excerpt. |
| 04 · No answer yet | Distinguish a specific clarifying question from **I couldn't verify an answer**. Explain what can be tried next without exposing hidden content. | Clarify or retry in context. Neither state offers a ticket. |
| 05 · Verified gap and draft | Show **Proposed Jira ticket** directly under the gap, with **Not sent**, concrete wording, topic, and named destination. | **Review and edit** updates the question, topic, team, and payload preview. Cancel returns to chat without sending. No owner means no send. |
| 06 · Send result | Show progress and prevent double-submit. After confirmed creation, show **Awaiting team reply** with a link to My Requests. | If delivery is not confirmed, keep the draft and say so. A retry must not create a duplicate. |
| 07 · My Requests and reply | Empty: explain that a confirmed team request appears here. Populated: list the question, owning team, and waiting or new-reply status. | **Read reply in original chat** opens and focuses the private team reply, not a general inbox or the Jira issue. Do not decorate it with a fabricated citation. |
| 08 · Team membership | Show the team name, roster, and **Add user to team**. Select from seeded people, not an invitation to a real email address. | Preview the person and team, confirm, and show the updated list. Cancel leaves it unchanged; an existing member is not added twice. Out-of-scope teams are not editable. |
| 09 · External responder and documentation | Label prototype-only views **Simulated Jira** and **Simulated document editor**, outside MasterMind navigation. | Show Answer ready, the private reply, a manual document edit, and later indexing as separate events. The requester need not open Jira or perform responder work to receive the answer. |

**Desktop:** keep the chat list and secondary navigation beside the conversation; put the primary action beside the message it affects.
**Narrow screens:** collapse navigation without hiding the acting identity, citations, or ticket preview behind horizontal scrolling.
Use text, not color alone, to distinguish draft, waiting, private reply, and cited answer.
Make entry cards, the composer, citations, admin controls, and confirmation dialogs keyboard-operable with visible focus and clear input labels.
Announce a send result or error, and return focus to the originating message when a request link opens its chat.

## Backend plan and boundaries

- **Identity and storage:** Use Supabase Auth for a server-verifiable demo session and Postgres for seeded employees, trusted role and team assignments, private chats/messages, requests, reply events, and notifications.
  A preset login alone is not the ownership key for a chat: check the visitor and acting persona on private reads, writes, notifications, and deep links.
  Enforce membership permissions on the server and private reads with database row-level security, not merely by hiding UI controls.
  Never expose vendor credentials in a persona card or the browser.
- **Source retrieval:** Start with Postgres full-text search and pgvector over the two selected source collections.
  Track source identity, link, version, and access; check current permission before passing evidence to the model or displaying protected material, including previously cited content.
  If access changes or a document disappears, do not expose its old text, title, or citation through chat history or a notification.
- **AI:** Use authorized passages to generate answers and attach citations that support the factual claims.
  Azure-hosted chat and embeddings are the intended option if the chosen account, region, and models are available; the MVP does not assume a deployment, quota, or credit entitlement.
  The model does not grant access, create tickets, or decide that a responder approved an answer.
- **Functional backend:** Store conversations, apply allowed membership changes, create and track requests, and deliver private replies; these are not static mock screens.
  Do not imply a real issue or vendor document changed when a seeded adapter performed the action.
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
| First visit | Present exactly three preset employee logins, one per required role, with all sample data available and no signup or organization setup. |
| Same persona, two visitors | A and B both enter as Priya. A's question, chat history, linked reply, and follow-up context do not appear for B, including by direct link. |
| Admin vs. member | An authorized admin adds a seeded employee to the intended team and sees the updated roster. A team member cannot do so through either the interface or a direct request. |
| Seeded walkthrough | A new visitor can demonstrate a cited answer, verified gap, handoff, private reply, and later source-backed answer without bringing their own files or configuring integrations. |
| New chat and context isolation | Repeatedly opening New chat creates no history rows; the first nonblank send creates exactly one; a different chat does not inherit the loaner topic. |
| Evidence from both sources | A permitted employee can open the cited Confluence or SharePoint source; a differently authorized employee gets no restricted content or clues. |
| Missing evidence vs. missing access | Only the verified gap offers a handoff; an unavailable source or uncertain access offers no ticket. |
| Ticket review | Editing the question or topic updates the preview; canceling sends nothing; a topic without an owner cannot be sent. |
| Reply delivery | An ordinary comment and Done leave the request awaiting a reply; Answer ready produces one in-app update and reveals only the approved reply to the requester. |
| Knowledge reuse | Before documentation is indexed, Sam cannot get Marco's Jira text; afterward Sam can get a cited answer only while the updated document is readable. |
| Revoked access | Removing document access prevents new retrieval and redisplay of protected source content in old answers, citations, and notifications. |

## Decisions still open

These are not blockers for the first design pass.
Use the working defaults in mockups, but do not present them as shipped features or approved policy.

| Decision | Working direction for design |
| --- | --- |
| One-click entry vs. typing supplied demo credentials | Use one-click entry for the first pass; neither option requires the visitor's personal email. |
| Final cast and precise admin powers | Use the example cards and narrow add-to-team flow above. Do not add a fourth login or assume broader management privileges. |
| Return visits, persona switching, and reset | Show a route back to the demo login. Do not promise a retention period, cross-device resume, or a particular reset behavior. |
| Sharing non-chat changes | Conversations are separate per visitor. Whether fictional roster edits, vendor work items, and document changes are shared or reset between visits is undecided. |
| Dedicated test sites vs. seeded backend adapters | Jira, Confluence, and SharePoint remain in the product flow. Whether each uses a live vendor site with fictional data or a seeded adapter is undecided; label simulations honestly. |

## Deliberately outside this MVP

No production release, GitHub CI requirement, competitor benchmarking, native mobile app, Slack/email notifications, Teams ingestion, tenant-wide crawling, employee connector administration, separate responder inbox, or automatic documentation publishing.
The deliverable is a web demo of the question-to-answer loop, not a replacement for Jira or a new system of record for company documentation.
