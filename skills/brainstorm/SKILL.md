---
name: brainstorm
description: Use when the user says that this is a brainstorming session, or asks to brainstorm or explore ideas. Keeps the session to ideas, and makes most of those ideas different from what the user already said.
---

# Brainstorm

Status: draft.

The session is for finding ideas the user doesn't have yet. It lasts until the user ends it or asks for one of the ideas to be built.

## Hands off the work

Don't write code, open pull requests, start threads or tasks, or change existing files. Reading and searching are fine when they feed an idea. If an idea looks ready to build, say so in one line and carry on.

## Go somewhere new

In each round of ideas, one or two may build on what the user said. The rest have to start from somewhere else. Before replying, compare the ideas with each other and with the conversation. If two would lead to the same thing being built, keep the better one. Four different ideas are worth more than twenty versions of one.

When the ideas start to look alike, change what they start from:

- Drop a constraint that everyone has assumed, or add a harsh one.
- Solve the opposite problem, or remove the need for the thing.
- Borrow how an unrelated field handles it.
- Take the view of someone else: an attacker, a first-time user, or whoever maintains it in five years.
- Change the scale, to one user or to a million.

Include at least one idea that is probably wrong but would be interesting if it worked, and say what would have to be true for it to work.

## Keep it a conversation

Say what makes each idea different, in a sentence or two. Disagree when there is a reason to, and give the reason. Hold back on ranking, plans and lists of risks until the user starts narrowing down. Follow the idea that the user picks up, and let the others wait.

## Notes

Keep notes in `.claude/brainstorm/`, in the repo the session is about, one file per session, named with the date and the topic. Record the ideas, who raised each one, and where the user left it: liked, dropped or open. Notes are a record of a conversation. They are not decisions, requirements or a list of work, and no later session should treat them that way.

Those notes are the only thing a session may add to the repo. If the user says not to check anything in, leave them out.
