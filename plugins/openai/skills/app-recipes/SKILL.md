---
name: "app-recipes"
description: "Complete small Apps to start from, built and tested: a website for a place, a timer or other tool for one device, a shared list that many people change, and a live vote. Use when a request is open, or close to one of them."
---

# Start from an App that works

Use this when a request is close to one of these Apps, or so open that you need an idea
of what fits. Each one was built, tested and tried on a phone. A test keeps them building.

## Choose one

| Recipe                        | Shows how to                                                                     | Uses                    | Good for                                                     |
| ----------------------------- | -------------------------------------------------------------------------------- | ----------------------- | ------------------------------------------------------------ |
| `references/place-website.md` | Answer the visitor's first question at once, by the place's own clock            | nothing                 | cafés, clubs, workshops, events, surgeries                   |
| `references/tea-timer.md`     | Do one job well on one device: keep time, remember choices, ring, stay awake     | nothing                 | timers, counters, calculators, practice and measuring tools  |
| `references/bring-list.md`    | Let many people change one list, where only one of them can get each thing       | a database (`d1`)       | sign-up sheets, bookings, shared shopping, swaps, chores     |
| `references/live-vote.md`     | Show everyone the same thing at the same moment, and come back after a lost line | a room (Durable Object) | quizzes, auctions, scoreboards, waiting rooms, group choices |

None of them signs people in, costs credits or uses AI. `cloudflare-platform-native` names
the skill for each of those.

## Steps

1. Read the one recipe that is closest in **how it works**, not in its subject. Read no
   others.
2. Call `initialize_app` with your App's `title` and `description`, the `icon` you drew,
   and the recipe's `src/styles.css` as `styles`. Leave out `component`.
3. Write the recipe's other files, changed for your App. `src/theme.css` replaces the one
   that is there. Your `firecloud.json` already holds what you gave `initialize_app`: add
   only what the recipe needs besides.
4. Replace the look: name, words, lettering, colours and the one drawn idea belong to the
   recipe's subject. `app-design` says how to find your own.
5. Write all visible words in the language of the person you build for.
6. Change the tests with the App, then follow "Check that it works" in `apps-and-websites`.

## Finished when

- Nothing in the App still speaks of the recipe's subject, in words or in looks.
- What you did not need is gone.
- The recipe's tests, changed for your App, pass.
