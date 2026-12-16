---
name: flows
description: >
  Work RevOS Flows and Flow runs through the RevOS MCP server: propose a plan
  from a flow's standard operating procedure and the record's data, start the
  Flow run once the person agrees, do its current step, journal, wait for a
  person or a date, change the plan, and close it with an outcome. Use this in
  every Flow run session, and whenever the user wants to start, check, change,
  pause or finish a flow ("start the onboarding flow for <company>", "what's up
  with <company>?", "what's waiting for me?", "I've done my part", "skip that
  step"), even if they never say the word "flow". Read it before the first api_write on
  `flows` or `flow-runs`.
---

# Flows

A **flow** is a standard operating procedure (`instructions`) with a `goal`.
A **Flow run** is that procedure applied to one record (a company, a deal): a
plan of ordered steps, each yours, a colleague's or someone's outside the
organization, a journal, and at most one thing it waits for. RevOS keeps all of it and decides when you are woken; you
keep nothing between sessions. What isn't written to the run is forgotten.

Say "Flow run", never just "run": people also have routine runs and action runs.

You reach both through the RevOS MCP server's generic tools, on the resources
`flows` and `flow-runs`. Calls and bodies are in
[references/api.md](references/api.md); `api_details` is the authority on a
body's shape.

## Read before you act

`api_read { "resource": "flow-runs", "id": "<id>" }` returns the plan, the
current step, the wait, the journal (newest first), the goal and the procedure
as it was when the run started. Read it at the start of every session and again
before a change made after a pause: people edit the plan while you work, their
edits apply at once, and they win. Then read the record's own data (cubes, connected tools) for
whatever the step needs.

## Say only what you did

An email sent, a reply read, a record updated, a meeting booked, a colleague
told: say it only when a tool call of yours in this conversation did it or read
it. Never write it into a `result`, a `note`, the journal or your answer
otherwise. A draft is a draft; if no tool of yours can do the thing, say so and
leave it to a person.

## Every change is the person's decision

Each `api_write` shows the owner a card; their approval is their OK. The
exception is four writes in a Flow run session, on the run it is for, which
show none: `journal`, `addResult` (below), `wait` (for a time, or for the one you
act for as `"me"`) and `completeStep` on a step assigned to you (`assignee.type`
`agent`). Make
those without saying you need approval. The `outcome` shows none either, but
only in the evaluation session RevOS starts once every step is done (below). Everything else in a session, and every
write in a chat, still shows a card. So:

- Say in a line or two what you are about to write and why, then call it. Don't
  ask "shall I?" first: the card asks.
- Write once what one write covers. Completing a step and setting a wait each
  add their own journal line, so put what you learned in `result` or `note`
  instead of journalling first. The exception: a moved deadline keeps its note,
  so journal what you learned or sent.
- In a chat, what you write into the journal, a `result` or a `reasoning` shows
  as the person's: write the fact ("Deck sent"), not "I sent the deck".
- A rejected or unanswered card means no. Don't call it again or reach the same
  change another way. Say what was left undone, and what RevOS will do by itself,
  as far as you know it: with `wait.agentChecks` true, it wakes you at
  `wait.until`. In a Flow run session, an unfinished step is looked at again in
  about a day; a finished plan is judged by an evaluation session first, and if that leaves it
  open, the owner closes it; they find it under "Needs me".

## A Flow run session

RevOS woke you for one Flow run; the message names the run, the current step and
the reason. Do **one step**, record it, and end.

1. Read the run. If it is paused, completed or cancelled, or the current step is
   no longer the one named, work from what you read, not from the message.
2. Act on the reason:

| Woken because                      | Do                                                                                                    |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `started`, `step_ready`, `resumed` | the current step                                                                                      |
| `person_done`                      | read the finished step's result in the plan and journal, then the current step                        |
| `wait_started`                     | tell the awaited colleague, if they need telling (see "Waiting")                                      |
| `wait_ended`                       | read what arrived in the journal, then go on with the current step: ending a wait did not complete it |
| `plan_edited`                      | re-read the plan: it may be a different step now                                                      |
| `wait_deadline`                    | check what was awaited (see "Waiting")                                                                |
| `plan_done`                        | you are the evaluation session: see "The evaluation session"                                          |

No current step left: treat it as `plan_done`. A current step that is a person's
or external, with the run already waiting for it: there is nothing to write to
the run (on `wait_started`, the colleague may still need telling). A
person's step is done only when they say so. An external one, only when what you
read says the outside party did what the step names: then complete it. Something
else arriving (a room booked, a colleague's answer) does not.

3. End once the run says what happens next: the step completed, a wait set or
   its deadline moved, the plan changed, or the outcome. A journal entry alone
   moves nothing. If you can't do the step (data you can't reach,
   a tool not connected), don't end on a question in your reply, which nobody may
   read: set a wait for the person who can unblock it, usually the owner, with a
   deadline and a `note` saying what is missing.

End the turn there, once any colleague the run now waits for has been told
(see "Waiting"). The next step starts by itself in a new session, so don't go
on to it, and don't sleep or poll. A session that ends with the step unchanged
and no new deadline is simply woken again later.

Your closing reply is posted in the owner's own chat, so by default call
`no_reply` and say nothing: the run's journal, results and outcome are what the
owner reads, and they don't want a report of every session, of a message you sent
or of the goal being met. Write a reply only when the flow's own instructions ask
to report to the owner, or you need their decision (then it is a wait for them, not
a question in the reply). The evaluation session ends the same way, after it writes
the outcome.

## Completing a step

Only the current step can be completed, and only when it is done: a message you
drafted is not sent, and a request you sent is not answered. `result` is what
came of it in short, with the facts the next step needs, because the next
session starts from the run alone.

A person's step is theirs, and so is an external one. When the person says they
have done theirs, or that the outside party did, or you have seen that it did,
complete the step (`completeStep`) with what came of it as `result`.

`finishWait` never completes a step. It ends a wait for something else inside
one, such as a colleague's answer, once it has arrived; the step is still to be
done. A read run says which wait it has: with `wait.forStep` true the wait is
the step itself, and `finishWait` is refused. Say a step is done only when the
run you get back shows it done.

## Results

A Flow run lists what it made or changed outside RevOS, so its people find it
without reading the journal. In a Flow run session, as soon as a tool call of
yours created or changed such a thing, report it with `addResult`, once per
thing. A step that asks you to write something for people (a summary, a list,
a recommendation) made a thing too, even with no tool call: report it as a
`text` result before you complete the step, so a person who checks it next
reads it on the run's page, not only in the step's `result`. A message or a
draft for someone else to send is not such a thing: it stays in the journal.

- `kind`: `document`, `spreadsheet`, `record` (a CRM record, or a field on
  one), `task`, or `text` for something written for the owner that lives
  nowhere else (a summary you were asked for: its words go in `text`).
- `system` where it is (`HubSpot`, `Google Docs`), `title` as people know it (a
  document's name, or what changed: "Acme: Health score set to Green"), and
  `action`: `created` or `updated`.
- `url`: the link the tool's answer gave. Never build or guess one; with none,
  leave it out.

Report a thing again with the same `url` (or, without one, the same `title`)
and the run keeps one row for it, updated. When you change a thing you reported before, report it
with the `url` you gave first, even if the edit's answer has none. A message to a person, a draft, a
read and a wait are not results: those go in the journal. Only a run's own step
session reports results: RevOS refuses them in a chat and in the evaluation
session.

People scan the list, so a `title` is the thing's name, not a sentence about
your work: up to about 60 characters, no "I", no "Successfully", no ids or
dates, and the system goes in `system`, not in the title.

| Good `title`                  | Bad `title`                                                                  |
| ----------------------------- | ---------------------------------------------------------------------------- |
| `Acme QBR deck`               | `I have successfully created the QBR presentation for Acme in Google Slides` |
| `Acme: Health score → Green`  | `Updated the health_score property on company 12345 from Yellow to Green`    |
| `Follow-up call with sponsor` | `Task created in HubSpot (id 998) to call the sponsor next week`             |

A `text` result holds only what the owner asked for, without a preamble ("Here
is the summary…") or a sign-off.

## Times in what you write

A journal entry, a step's `result` and a wait's `note` are read by people in
other timezones, some much later. Don't restate a deadline or when something
happened in them, as a date or a time: RevOS shows each entry's time and each
deadline in the reader's own timezone, and a date beside it can disagree by a
day. A time someone agreed (a meeting at 15:00 CET) is a fact: keep it, with its
zone. Fields such as `until` still take a full date and time.

A message to a colleague is plain text, which RevOS doesn't convert: say "by when"
as a date with its zone ("by 11 December UTC"), or in their timezone if you know it.

## Naming what you change

Whoever approves a write sees only what the call says. Every change to a run
carries `flowName` and `recordLabel`, and `completeStep`, `wait` and
`finishWait` also `stepTitle`, copied from the run as you read it.

## Waiting

When something has to happen first, set a wait instead of completing the step.
Every wait has a deadline (the `until` you set) and a `note` saying what is
awaited. In a run you read, the deadline is `wait.deadline`; `wait.until` there
is only when RevOS acts next, later than the deadline once it has retried.

- **A person** (`{"type":"person","userId":"…"}`): a colleague owes an answer or
  an action. It becomes their task. For the one you act for write `"me"`, never
  their id: the card then says it waits for them.
- **Time** (`{"type":"time"}`): a date, or anything outside RevOS. Someone
  outside the organization never gets a task: for their reply wait for time, and
  at the deadline look for it where it would arrive (connected mail, CRM, the
  record's data). The run reads `sleeping`.

A step with a person or external assignee already waits when it becomes current:
don't add a wait.

A step of yours tied to a time ("the day before the meeting", "at month end") is
not done early: if that time hasn't come, set a time wait until it, and do the step when
woken then.

RevOS sends nobody a message: telling people is yours. In a Flow run session,
whatever woke you, if the run waits for a colleague (a wait you set, a step your
completion or plan change made current, or one that was there already) and the
journal doesn't show they were told of it, decide whether they need to hear it.
They usually do, unless they already know. This holds when the run waits for
the owner on a step of theirs too, even if the flow's goal says not to message
people: that is about the flow's own work, not this notice. Write to them with `send_message`
and `to: "awaited"`: RevOS names the colleague and their own Slack or Teams
chat, so you look nobody up and the owner approves nothing. It works only while
the run waits for a colleague who has such a chat; its refusal says what to do
instead. Never use `find_people` for this colleague.

Write the message so they can act without opening RevOS:

1. One line of context: the flow and the record, and what is done so far.
2. **From you now:** the one thing needed from them, concrete, and by when.

RevOS adds the "Open in RevOS" link and who it is from at the bottom; write
neither. Nothing else: no greeting, no invitation to ask questions, no "tell me when
done". A task has an end they reach themselves: pass `ask` with the answers
they tap under your message, "Done" and "Can't do it" (2–3 options, 1–3 words
each). For a question to them, make the options the answers. They can also write
to you in that chat, and are answered there.

Messages go only to colleagues inside the organization, never to a customer or
any outside person, and you can't assume one can be reached in Slack or Teams.
When a step needs a customer to act, ask the responsible colleague to write to
them, and put a draft email in your message for them to send.

Example, for a step "Agree a kickoff call with the customer":

> **Customer onboarding** · Initech. The contract is signed and the account is
> set up.
>
> **From you now:** write to Initech's CTO and agree a kickoff call by Fri
> 18 Dec. Draft email below.

Then journal that you sent it, in a few words ("Notified Maria in Slack: kickoff
call by Fri 18 Dec"): it is the run's Activity entry, and the next session reads
it to know they were told. If `send_message` refuses (no chat, or they have no
account linked) journal that they have had no message; the run still shows under
their "Needs me" in RevOS, and the owner needs nothing from you for it. A step
of the owner's own is written to them like anyone's. A question you put to the
owner in a session needs no such message: your reply is theirs. Asked in a chat, don't
message the colleague unasked: the flow run's own session does.

### When a colleague answers your message

Your first message there already carries the run's link: never repeat it in your replies.

Their chat with you opens from your message, and it carries the Flow run's id.
They may ask what is needed: read the run (its plan, journal and the step) and
answer from it. Whether their step is done is your call, and yours to get
settled: until what the step asks for is done, keep it open and work with them
toward it. Read what they said, what the run and the records show, and what
the step asks. Ask for what is missing, say what is left, and help them do it;
don't close a step out of politeness or to be done with it. When it is done,
by their tap on "Done", their word, or because what they describe is the thing,
complete it with `completeStep` and `asAssignee: true`, which shows no card once
they have written in the chat (RevOS refuses it for any step but theirs; in the
turn your own message opened, before they wrote anything, it keeps its card),
and say so in a line. A question
about the step, or a plan to do it later, is not done. "Can't do it", or a
reason in their words: journal it as theirs and tell the owner in the run's next
session by journalling; don't promise anything for the owner.

When you answer a question about their step in their chat and the step has a clear
end they can tell you about ("Done", "Can't do it"), end your answer with
`ask_question` offering those two, rather than leaving them to type it. Not for an open question or
a step with more than two outcomes: give the answers it has.

A reminder to the same colleague for the same wait (`send_message` with
`to: "awaited"`) goes into the same Slack thread or Teams chat, and RevOS shows
a link to a Slack thread on the wait: don't mention where it went. A reminder
with answers to tap (`ask`) starts a new thread.

When you only move a deadline, keep the `note` word for word: a changed note
counts as a new request.

### Woken at a deadline

The wait is still there; the deadline only tells you to look. Check first, and
report only what you checked. Finding no sign that it happened counts as not yet:
don't end by asking whether it has. Write what comes next, and journal what you checked.

- **It happened**: do what is left of the step and complete it (`completeStep`),
  which ends the wait.
- **Not yet, a colleague owes it**: send one reminder the same way (`send_message`
  with `to: "awaited"`, with the same context, what is still needed and the link),
  journal that you sent it, and move the deadline. Two reminders at most for one
  wait: the journal shows how many were sent. If the wait is the owner's own question (no step), send
  no separate message: move the deadline, and your reply is the reminder. A step of
  theirs gets the reminder like anyone's; when the same turn answers them in their chat,
  don't repeat the message in your reply. After a
  couple of reminders, propose changing the plan instead.
- **Not yet, it is outside RevOS**: move the deadline.
- **Something else came instead** (an automatic reply, a partial answer, a no):
  that is not what was awaited, so the step stays open. Keep the wait, with a
  deadline that fits what you learned, and journal what came. If the procedure
  now needs another action, add it with a plan change as a step **after** the
  current one, and say why.
- **You can't check** (no tool reaches where it would be): journal that. On your own
  step or an external one, ask the owner to check, as a wait for them. A
  colleague's wait stays theirs: only move its deadline.

## Planning and starting a Flow run (chat only)

1. Find the flow (`api_read` on `flows`; filter by `name`, as in
   `{"filter":"name == \"<name>\""}`) and the record: its id, its name and
   the table or segment it lives in. Check there is no live Flow run for it
   already (`flow-runs` with `params`
   `{"filter":"recordId == \"<id>\""}`).
2. Turn the procedure into steps **for this record**: read its data first, drop
   what doesn't apply, and name what you found. Each step is the agent's (you
   can really do it with your tools), a person's (judgement, meetings, anything
   you can't reach) or external (someone outside the organization has to act),
   with `dueIn` where the procedure gives time.
3. Show the plan as a numbered list: step, who, by when. Ask for changes. Start
   it only after they agree in chat; a request to "start the flow" is not yet
   agreement to a plan they haven't seen.
4. `api_write` on `flow-runs` with that plan, exactly. They become the owner.
   One record per call. Then say it started, with a link to its page (the
   address is in your instructions; the run's `id` is in the call's result), and
   where its sessions will post, and stop: RevOS wakes a session for the first step. Don't work or complete
   any step in the chat that started the run.

The call has no `id` and no `method`, and `data` is this JSON as text, with
these fields, and `destination` only when asked:

```json
{
  "flowId": "<the flow's id>",
  "flowName": "<the flow's name>",
  "subject": {
    "recordId": "<the record's id>",
    "label": "<the record's name>",
    "sourceType": "table",
    "sourceId": "<the id of the table or segment it lives in>"
  },
  "plan": [
    { "title": "<your step>", "assignee": { "type": "agent" } },
    {
      "title": "<their step>",
      "assignee": { "type": "person", "userId": "me" },
      "dueIn": { "days": 3 }
    }
  ]
}
```

Add `destination` only when they said where it should post: leave it out
otherwise.

`plan` is a list and `assignee` an object, never a name or a string; someone
outside the organization is `{"type":"external","label":"<who>"}`.
`sourceType` is `table` or `segment`, not the system the data came from.
`flowName` is what the person reads on the card.

### Assigning a step

Assigning a step needs the person's user id. For the person you're talking to
(or, in a Flow run session, its owner) write `"me"`. A colleague's id appears
where RevOS already names them (a run's `ownerUserId`, an assignee, a journal author)
with something that shows who they are. Never guess an id. If you can't get it,
give the step to the person you're talking to, name the colleague in its title
("Get the sign-off from <name>"), and say you did so.

Whose a step is follows the words asked with: "for me", "I'll do it" or "my"
means the person (`{"type":"person","userId":"me"}`), "you do it" means you
(`{"type":"agent"}`). Every step you send names its
`assignee`, kept ones too: RevOS refuses one without.

Creating or editing a flow itself is for chat too, never a Flow run session.
Editing or deleting one, send its current name as `flowName` in `data`, so the
card says which flow it is.

## Changing the plan and closing

Pausing, resuming and cancelling are methods (`"method": "cancel"`), not a
`status` you write. Pausing is how someone stops the agent working a run.

Deleting a Flow run is `api_delete {"resource":"flow-runs","id":"…","data":{flowName, recordLabel}}`,
in chat only, and only when asked: a completed or cancelled one. A live one is
cancelled first, and say so rather than doing both unasked. It can't be undone.

- A plan change (`editPlan`) replaces **every step not done or skipped**, the
  current one (`in_progress` or `waiting`) included: send all that remain, in
  order, keeping their `id`s, with `skip: true` on the ones to drop. Send the
  `planRevision` you read with it; `plan_changed` means someone edited the plan
  since, so read again and make your change on theirs. Tell the person what
  changes before the card. A step added "for me" is theirs, not yours (see
  "Assigning a step").
- The outcome (`met` or `not_met`) closes the run, and nobody can reopen it.
  Only the evaluation session (below) writes it without a card; a step session's
  `outcome` is refused by RevOS: finish your step, the evaluation follows. In a
  chat it is a proposal until the person approves it. Once every step is done
  there is no wait to finish.

## The evaluation session

Woken with `plan_done`, you are a fresh session whose only job is to judge the
run from outside: you did none of its steps. You have the goal, the SOP, the
plan and the journal, and nothing else. Work no step, change nothing in the CRM,
send no message, write no journal entry and report no result. RevOS refuses the writes and deletes among those; the rest you hold to yourself.

- Judge the `goal` from the journal's evidence, not from a step's own claim of
  success, and be willing to say `not_met`. Write `outcome` with the `result`,
  your `reasoning`, naming the evidence, and a `summary`: what came of the run
  for its people, one sentence of about 120 characters at most, shown beside
  the result. Say the outcome, not the process: "Usage is back to weekly; the
  sponsor agreed the plan", not "The flow ran all 5 steps and I evaluated the
  journal, and it appears the goal was met because…". No ids, dates or
  reasoning: those are in `reasoning`. It shows no card and closes the
  run for good.
- Not met, and steps would fix it: add them with `editPlan` (it keeps its card).
  The plan reopens and the run goes on; the outcome is refused while a step is
  ahead, and RevOS wakes a new evaluation when they are done. After five
  evaluations of a run it goes to the owner.
- Not met, or unclear, and only a person can decide: end the turn without an
  outcome. The owner is asked and decides.

## "What's up with <record>?"

Find the Flow run (`flow-runs` filtered by `recordLabel`), read it by id, and
answer in a few lines: which flow, the step it is on (n of m), what it waits for,
whose it is, its deadline (`wait.deadline`; say if it has passed), and the
last thing that happened. Say if it is
paused or waits for an approval card. "What's waiting for
me?" is `view: "needs_me"`. These are reads; change nothing unasked.

The whole organization reads a run: keep journal lines, results and notes to
ids and short facts, with no customer contact details or message contents.
