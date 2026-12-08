# AI Fundamentals - Module 01

Discovery Piscine, 42 Amman. This module is about checking what an AI claims, then using it to handle everyday work: an email thread and a meeting transcript.

The scenario, companies, laws and benefits are all fictional.

## Structure

```
module01/
├── ex00/
│   ├── benefits.txt
│   └── errors.txt
├── ex01/
│   ├── actions.txt
│   └── replies.txt
└── ex02/
    └── minutes.txt
```

## Exercise 00: The Trap

**Goal:** find 3 mistakes in an AI answer about moving benefits, and list the benefits the household can really claim.

**Approach:** compare each claim with the official portal, which is the only authoritative source.

| Mistake | Reality |
|---------|---------|
| Young Traveller Grant for all private employees under 35 | Only for people under 30 in an apprenticeship or training |
| Large Family Bonus from 2 children | Needs at least 3 children, the youngest under 2 (or expected) |
| "Family Mobility" tax credit | Does not exist |

The AI answer also missed the Towel Grant.

## Exercise 01: The Inbox

**Goal:** turn a 20-email thread into an action table and write 3 replies.

**Approach:** read the thread from oldest to newest and keep only the latest decision on each topic. Relative dates ("in 5 days") are converted from the day each email was sent, taking today as 8 December 7419.

- The copper finish was cancelled and replaced by matt brass.
- The search for a backup glass supplier was cancelled.
- 2,000 units are impossible. The option is 1,500 at launch and 300 one week later.

## Exercise 02: The Meeting

**Goal:** write minutes from a raw automatic transcript.

**Approach:** identify the speakers from context, fix recognition errors ("ob" = AUBE, "beetle juice bazaar" = Bazar Betelgeuse), and keep only the final decisions.

| Topic | First said | Final |
|-------|-----------|-------|
| Bedside lamp price | €89 | €79 |
| Photo shoot | in 11 days | in 14 days |
| Ad budget | €15,000 | €12,000 (pending finance approval) |

The influencer question is still open.

## Use of AI

The work in this module was prepared with the help of an AI assistant (Claude).

## What I learned

- An AI can be wrong with great confidence, so check the official source.
- In long threads and meetings, decisions change.
- Give the AI the documents, but never sensitive data.
