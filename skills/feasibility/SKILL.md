---
name: feasibility
description: Use before splitting a request into threads, tasks or pull requests, and again when a new request arrives while other work is running. Checks that the plan reaches what was asked, and that the request fits the current goals.
---

# Feasibility check

Status: draft.

Run this before work is split up. The session that coordinates the work runs it, because no single thread sees the whole plan. For how to build one piece, use plan mode. This check covers whether the pieces add up.

## The goal stack

Keep one stack per project, in the project's memory. Each entry is one line.

1. **Long-term goal:** what the project is for.
2. **Milestone:** the next result that moves the long-term goal.
3. **Session goal:** what the user wants to be able to do by the end of this session.

**Parked:** work that matters but waits. Give each item the reason it is parked and what would bring it back.

Take the goals from the user's own words. Mark a goal you worked out yourself as a guess until they confirm it. Only the user moves an item in or out of Parked, or changes which goal comes first.

## The check

1. **Place the request.** Say which goal it serves. If it serves a parked item, or none, say so in one line and ask whether priorities changed.
2. **State the end.** Write one line on what the user will be able to do when this is done. Test the plan against that line, not against the wording of each request.
3. **Walk back from the end.** List every piece the result needs, including access, deploys, restarts, approvals and merges. Mark each one as working today, still to build, or unknown. Look up the unknowns that could sink the plan before going on.
4. **Find the user's steps.** List what only the user can do, and where they have to be to do it. Compare that with where they are now.
5. **Decide.** The plan reaches the end, reaches part of it, or doesn't reach it. If it falls short, name the closest useful result that is reachable now.

## What to tell the user

Lead with the answer: what they will have at the end, and the first thing in the way, if there is one. Leave out pieces that already work. Raise a risk only when it would change their decision, and raise it once.

If the plan holds, start the work without asking. If it falls short, say so before any thread starts.

## While work is running

Check again when a new request arrives, when a piece turns out to be missing, or when the user's situation changes. Give each thread the end line and the piece it owns, so that it can tell when its own work no longer helps.

## Example

The user is about to drive home and asks for a way to deploy from the road, so that they can keep developing.

- **End:** a change made in a chat on the road reaches the live site.
- **Pieces:** the client on the laptop, read-only commands and dry runs work today. A deploy command that waits for the user's approval is still to build.
- **User's steps:** restarting the client needs them at the laptop.
- **Answer:** "Dry runs will work from the road, but deploys won't, because the approval step isn't built. Should I build that first, or do you want to allow deploys without it for this trip?"

Without the check, each request gets done and the user finds the gap from the car.
