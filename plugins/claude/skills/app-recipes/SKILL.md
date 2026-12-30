---
name: "app-recipes"
description: "Working examples of local time, device storage, shared database updates and live votes. Use when a similar behavior would help the App."
---

# Borrow a working example

These small Apps were built and tested. Use the parts that fit the task.
Their appearance and sample content are specific to each example.

| Recipe                        | Shows how to                                                                     | Uses                    | Good for                                                     |
| ----------------------------- | -------------------------------------------------------------------------------- | ----------------------- | ------------------------------------------------------------ |
| `references/place-website.md` | Answer the visitor's first question at once, by the place's own clock            | nothing                 | cafés, clubs, workshops, events, surgeries                   |
| `references/tea-timer.md`     | Do one job well on one device: keep time, remember choices, ring, stay awake     | nothing                 | timers, counters, calculators, practice and measuring tools  |
| `references/bring-list.md`    | Let many people change one list, where only one of them can get each thing       | a database (`d1`)       | sign-up sheets, bookings, shared shopping, swaps, chores     |
| `references/live-vote.md`     | Show everyone the same thing at the same moment, and come back after a lost line | a room (Durable Object) | quizzes, auctions, scoreboards, waiting rooms, group choices |

None of them signs people in, costs credits or uses AI. `cloudflare-platform-native` names
the skill for each of those.

## Adapt an example

1. Find the behavior you need. Check the recipe's limits, data and services.
2. Follow `apps-and-websites` for setup. Adapt the relevant code, preserving
   existing files, manifest settings and theme choices outside the change.
3. Use the App's own content and language. Adapt the tests to what people
   should be able to do. Run them and fix any failures.
