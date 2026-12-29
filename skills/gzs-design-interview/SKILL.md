---
name: gzs-design-interview
description: Use when the user asks to be interviewed, questioned or grilled about a plan, product or design, or when a PRD, work package or other document needs an interview with its owner first. Also use to resume such an interview. Not for a single clarifying question, or for a feature design that an active workflow already owns.
metadata:
  govzero-version: "0.1.0"
  govzero-portability: "portable"
  govzero-origin: "gzkit"
---

# GovZero Design Interview

Reach a shared, written understanding of a subject with the person who decides,
before anyone builds it or writes the document it feeds.

The interview ends with a record. It approves nothing, files nothing and writes
no PRD, ADR or plan.

## Open the record first

Before the first question, create the record from the
[template](references/record-template.md). Put it where the project keeps such
records. If the project names no place, use `docs/interviews/<subject>.md` and
say so. Quote the user's own words for what they want.

Write each entry when it happens. Never compose the record at the end.

There are two kinds of entry:

- **source**: something you read, with a link, the date and the exact words that
  matter.
- **decision**: what was settled and why, with the question, the options and the
  user's exact words.

An earlier conversation or draft is a source. What it concluded is not decided
until the user decides it here.

## Read before you ask

- Finding facts is your job. Making decisions is the user's. Never ask for
  something you can look up, or something the project has already settled.
- Search the project's own designs, reviews, decisions and issues first, then
  anything the user has pointed to. Read what bears on the subject in full.
- Nothing drawn from a source counts as decided until you have read that source.
  Until then, mark it unread.
- If a question needs a fact, find the fact before you ask the question.

## Lay out the decisions

List the open decisions, and which of them wait on another. The ones that wait
on nothing are ready to ask. Start with the heart of the subject. Leave names,
file locations and milestones until the thing itself is settled.

Keep a separate list of matters you can see coming but cannot yet put as a clear
question. Work the list out again after every answer.

## Ask one question at a time

1. Choose a decision that is ready to ask.
2. Ask it as an open question. Underneath, give what you read, the real options
   with their tradeoffs, and your recommendation with its reason.
3. Wait. Never answer for the user.
4. Say back what you understood. Let the user confirm or correct it, then write
   the entry and move on.

If talking cannot settle a question, say so and propose a small throwaway trial.
If the user has taken your recommendation every time, say so, and ask whether
these are the right questions.

## Finish

The interview is finished when no decision is open, no fact is left to look up
and the list of unclear matters is empty. Then:

1. State the subject again, as it is now understood.
2. Give the user one short, readable account of what was decided.
3. Ask whether it is right. Act on it only after they say yes, and only as far
   as they have authorized.

If the user stops early, list what is still open and call the interview
unfinished. Never close a question just to reach the end.

To resume, read the record, check it against the project as it is now and work
out the open decisions again. An old list of open items is only a starting point.

## Discovery and fallback

If the project has its own command or file for lessons or for agreed terms, use
it and link to the record. If not, write them in the record. Without any project
convention, the template and `docs/interviews/` are enough. Install nothing.

An active project workflow keeps its own interview, records and approvals.
