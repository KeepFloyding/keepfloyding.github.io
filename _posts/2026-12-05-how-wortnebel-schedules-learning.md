---
layout: post
title: "How Wortnebel Schedules German Vocabulary Practice"
date: 2026-12-05 18:45:00 +0100
categories: [Programming]
tags: [Programming, German, Learning]
---

> **AI-generated technical article:** This post was written by AI from the Wortnebel source code, not as a first-person account. It describes the implementation observed on 5 December 2026; behavior may change as the code evolves.

Knowing that *Entscheidung* means “decision” is useful, but it is not the same as recalling *die Entscheidung*, its plural *die Entscheidungen*, or the right preposition for a verb such as *sich freuen auf*. Wortnebel models these as separate exercises. This post explains when they appear, how their review dates are calculated, how the learning plan chooses between collections, and how the normal sequence can be changed.

## One vocabulary entry can create several exercises

A word is stored once, with its vocabulary and collection information. From that entry Wortnebel can create several exercise cards:

- **Meaning:** recall the German meaning of the word.
- **Article:** recall *der*, *die* or *das* for a noun.
- **Plural:** recall one or more confirmed plural forms.
- **Preposition:** recall a verified verb-preposition combination and its case.

Only exercises with enough information are created. A noun needs an article before it can have an article exercise. A plural exercise is available only when its plural form has been confirmed. A preposition exercise needs a valid, verified relationship; it is not generated just because a preposition happens to appear in an example sentence.

Each card has its own schedule. Forgetting the article does not reset the meaning card, and reviewing the meaning does not change the plural card's schedule.

## When does a new exercise appear?

Adding or importing a word creates the eligible cards, but it does not immediately mark them as learned or consume a daily allowance. An unanswered card can remain available if a learning session is abandoned.

In the normal **Lernen** queue, Wortnebel first gathers exercises that are already due. New exercises are considered after those reviews. The default daily goal is 30 distinct cards, and the default limit for new exercises is 10 per learning day. Both values can be changed in **Einstellungen**.

The limits play different roles:

- The **daily goal** is a recommended total workload. It includes due reviews and new cards.
- The **new-exercise limit** caps how many previously unintroduced cards are started automatically that day.

For example, with a goal of 30, 12 due cards and a new-card limit of 10, the normal queue can contain those 12 reviews and up to 10 new exercises. It does not automatically add eight more new exercises just to fill the goal.

If there are 45 due reviews and the goal is 30, the normal queue prioritises up to 30 due cards and introduces no new ones. The remaining reviews are still available through **Weiterlernen**.

![Diagram showing how Wortnebel turns vocabulary into exercise cards, prioritises due reviews, and selects new cards within the daily goal and new-card limit.](/images/wortnebel-learning-queue.svg)

*The normal queue puts due reviews first. Collection weights only influence the remaining space available for new introductions.*

A card uses a new-card allowance when you submit a rating for it, not when a queue is generated. Any submitted rating starts its schedule, including **Nochmal**. For cards with detailed review history, **Nochmal** is not a successful prerequisite for unlocking later exercise types; the compatibility fallback for older schedule data is described below.

Wortnebel counts distinct cards for the daily goal, so rating the same card more than once does not make it consume several goal slots. The learning day follows the local reset time configured in Einstellungen; by default, it changes at 04:00 rather than midnight.

There is one practical requirement for automatic new-card selection: a word must belong to a collection so the Lernplan can place it in a collection pool. Words without a collection can still be stored and practised manually, but are not currently selected as new cards by the normal collection-weighted queue. Assign them to a collection to include them in that queue.

## Meaning first, then the details

When **Alle Übungstypen** is selected, new exercises follow a progression intended to build from the basic meaning toward more specific grammatical knowledge.

### Nouns

1. **Meaning**
2. **Article**
3. **Plural**

### Verbs

1. **Meaning**
2. **Verified preposition exercises**, if there are any

The normal progression check looks for an earlier successful rating before making the next type eligible. In this context, a successful rating is **Schwer**, **Gut** or **Einfach**; **Nochmal** schedules another attempt and is excluded from that success check.

For nouns, the plural step also follows the article step when Artikel is enabled in the Lernplan. This keeps the default path ordered: first learn what the word means, then its grammatical gender, then its plural.

These are eligibility rules, not a promise that every eligible exercise appears immediately. Eligible cards still compete for the day's new-card capacity and collection weighting.

![Diagram of the usual noun and verb exercise progressions, with a note that the learning plan or a focused exercise filter can override the default sequence.](/images/wortnebel-exercise-progression.svg)

*Typical progression with all exercise types enabled. Overrides are deliberate controls, not additional FSRS card types.*

The implementation also has a compatibility fallback for cards with older schedule data: when detailed review history is not sufficient, an earlier schedule with review repetitions can be treated as evidence that the earlier exercise was completed. That helps retain progress from older data formats, but it means the success check is not equally strict for every migrated card.

### One word, one new step at a time

In normal learning, Wortnebel is designed to introduce no more than one new exercise for a vocabulary entry in a learning day. If the meaning is introduced today, the next exercise normally waits until a later learning day, even if it becomes eligible after the meaning is rated.

There is a narrow implementation edge case worth knowing about: a verb can have several separate preposition cards. If more than one of those cards is eligible and still new when a queue is assembled, the current selector can include multiple preposition cards for that verb in the same batch. The daily guard is based on cards introduced before queue generation, so it does not always catch siblings added to that queue together. This does not duplicate cards or their schedules, but it means the one-per-word rule is not absolute for that case.

## How does a review date change?

Wortnebel uses a local implementation of **FSRS-5**. Each exercise card keeps its own review history and schedule, including how many times it has been rated, its difficulty and stability estimates, its previous review time, and its next due time.

After you reveal an answer, you choose one of four ratings:

- **Nochmal** — you could not recall it and need another attempt.
- **Schwer** — you recalled it, but with difficulty.
- **Gut** — you recalled it successfully.
- **Einfach** — it came to mind easily.

For a new card, the first rating establishes its initial stability and difficulty estimates. With the default 90% target, the starting intervals for **Schwer**, **Gut** and **Einfach** are roughly one, three and sixteen days respectively. **Nochmal** instead uses its short relearning step. These are starting points, not fixed schedules.

For a card with review history, the scheduler also considers how much time has passed and its previous schedule. It then estimates a new interval using the target retention setting and the maximum interval. The calculated interval is rounded to a whole day, has a one-day minimum for ordinary ratings, and cannot exceed the configured maximum.

The configured target retention is a scheduling preference, not a guarantee of how well you will remember a word. A higher target generally produces shorter review intervals; a lower target generally allows more time between reviews. The maximum interval places an upper bound on the calculated wait. You can see estimated intervals for each rating before submitting your choice.

**Nochmal** is a special case: it schedules a short relearning step 10 minutes later and records a lapse. The card still has a separate review record. Because a card already rated today is excluded from the normal same-day queue, it will generally return to ordinary learning on a later learning day rather than repeatedly taking up today's review slots.

![Diagram showing how a rating updates an exercise card's FSRS-5 schedule, with Nochmal taking a ten-minute relearning step and other ratings receiving estimated review intervals.](/images/wortnebel-fsrs-review-cycle.svg)

*Illustrative only: the initial intervals shown are approximate defaults for a new card; later intervals depend on its review history and settings.*

### Worked example: one card becomes less frequent

Consider just the **Meaning** card for *Entscheidung*. Start with a new card on day 0, choose **Gut** at the first rating, and continue choosing **Gut** each time it is due. With the default 90% retention target and 365-day maximum interval, the code calculates gaps of **3, 11, 35, 101, 269 and 365 days**. The resulting review days are **0, 3, 14, 49, 150, 419 and 784**. The last gap reaches the 365-day cap.

That is seven appearances of this one exercise over 784 days, with the time between reviews growing as the card is recalled successfully. The chart uses relative days from the first rating. It is a reproducible example of the current scheduler, not a guarantee: different ratings, elapsed times, retention targets or maximum intervals produce different dates. The Article and Plural cards for the same word keep separate schedules.

![Chart of a sample Wortnebel meaning card rated Gut at every due review: intervals grow from 3 to 365 days, with review days 0, 3, 14, 49, 150, 419, and 784.](/images/wortnebel-fsrs-frequency-example.svg)

*The interval bars show the calculated gap before each next review; the final 365-day gap is the default maximum.*

For comparison, rate that same new card **Schwer** at every due review instead. At the same settings, its first gaps are **1, 2, 3, 4, 5, 6, 8, 9, 11 and 13 days**. It appears on **15 review days in the first 150 days** (including day 0), compared with **5** for repeated **Gut**. The Schwer review days are 0, 1, 3, 6, 10, 15, 21, 29, 38, 49, 62, 77, 94, 113 and 135; its next review is due on day 160. By comparison, the Gut card is reviewed on day 150 and is next due on day 419.

“Schwer every time” means choosing Schwer whenever the card is due, not answering it every calendar day. The scheduler still lengthens the interval as review history builds.

![Comparison of review days during the first 150 days for a new card rated Gut or Schwer at each due review: 5 appearances for Gut and 15 for Schwer.](/images/wortnebel-fsrs-rating-comparison.svg)

*Both tracks include the initial rating on day 0; each marker after that is a scheduled review.*

The important point is that these schedules belong to individual exercise cards. A difficult article can be due while the meaning of the same word is not, and each card can be reviewed independently.

## Due reviews come before new cards

The normal queue puts scheduled reviews ahead of introductions. Within the due cards, older siblings from the same word are spaced apart where possible, so a word's meaning, article and plural are less likely to appear back-to-back. Spacing changes their order in the session; it does not postpone a due review to another day.

Collection weights never delay due reviews. They are used only when choosing among eligible new exercises.

## How the Lernplan chooses new exercises

The **Lernplan** in Einstellungen controls new introductions by collection. For each collection you can:

- include or exclude it from the normal plan;
- choose which supported exercise types it may introduce;
- assign it a relative weight.

New collections are enabled with their applicable exercise types by default. A collection with no eligible new cards has no candidates to select, so its share is redistributed across the collections that do have candidates. A weight of zero excludes it from automatic new-card selection.

The weights are probabilities, not fixed daily quotas. If two eligible collections have equal weights, Wortnebel aims to draw from them at roughly equal rates over time; a collection weighted three times as highly should be selected more often, but the result is not guaranteed for any particular day.

If a word belongs to multiple collections, it still has one shared card and one FSRS schedule. The current selector places that card in one matching collection pool, preferring the matching collection with the higher weight. It does not create a copy of the card for each collection.

The Lernplan affects **new introductions**, not stored schedules. Changing a collection or exercise type does not erase a card's progress. Existing scheduled reviews remain available and continue to be prioritised, even if their collection or exercise type is disabled for new introductions. Re-enabling a type makes its existing cards available for new introductions again where they have not already been introduced.

## Deliberately changing the sequence

The Lernplan is not meant to prevent you from focusing on a skill you already know you need. There are two ways to do that.

### Choose exercise types in the Lernplan

If a collection has only **Artikel** enabled, eligible article cards can be introduced without first completing meaning exercises. If it has only **Pluralformen** enabled, eligible plural cards can likewise be introduced directly. If both Artikel and Pluralformen are enabled but Bedeutung is not, article comes first, followed by plural.

This is useful, for example, when you already know the meanings of a beginner vocabulary list but want to practise its articles and plurals.

### Use the quick exercise filter

On the Start page, **Lernen eingrenzen** lets you select a type such as **Artikel** or **Pluralformen** for a learning session. Deliberately selecting an individual type bypasses the normal meaning-first progression and the one-new-exercise-per-word-per-day guard for that session. The global new-exercise limit and daily goal still apply to normal learning.

### Continue beyond the recommendation

After the recommended queue is complete, **Weiterlernen** offers additional batches. You can choose further due reviews or explicitly request more new exercises. Additional new-card batches are limited in size, but they can go beyond the normal daily new-exercise limit because you asked to continue.

## Lernen and Üben are different

**Lernen** follows due dates, the daily goal, the new-card limit and the Lernplan. Ratings update the card's FSRS schedule and review history.

**Üben** is an unlimited practice mode. You can choose an exercise type, collection and optional “difficult cards” filter. It does not record ratings or change the FSRS schedule. Use it to look over material freely; use Lernen when you want the app to schedule your next review.

## In short

Wortnebel tries to make the default path predictable: due reviews first, then a limited number of new exercises; meaning before grammar; and one independent schedule per exercise. The Lernplan lets you decide which collections and skills matter, while quick filters and **Weiterlernen** provide deliberate ways around the normal recommendations.

The goal is not to force one universal learning strategy. It is to make the default manageable and the controls understandable, so you can choose when to follow the sequence and when to focus on something else.

[**Try Wortnebel → wortnebel.app**](https://wortnebel.app)
