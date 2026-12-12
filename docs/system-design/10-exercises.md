# 10 · System design exercises

Practice questions for the later phases of the Lab and for Week 9 onward, for pair discussions and for preparing
to work in production. There is no single right answer. A good answer states
assumptions, estimates numbers, draws the flow, and names the trade-offs.

## How to answer

1. **Clarify:** who uses it, how often, what must never go wrong?
2. **Estimate:** users, requests per second, data size per day
3. **Sketch:** components and the data flow for the main action
4. **Data model:** tables, keys, indexes
5. **Trade-offs:** what you chose, what it costs, when you would change it
6. **Failure:** what happens when each part is slow or down?

Useful numbers: 100,000 daily learners × 50 events each = 5 million events a
day ≈ 58 per second on average, maybe 10× at peak (evening in Bangladesh).

---

## Warm-up (after Phase 2)

1. **Readable ids.** Why do vocabulary words have ids like `v1_001` while study events use random ids? What breaks if a content editor renames `v1` to `vocab-1`?
2. **Seed safety.** The seed runs on every deploy. A word is removed from the JSON. What should happen to that word's `WordProgress` rows? Design the seed's behaviour.
3. **Stale sessions.** A learner signs out on their laptop. Their phone still has a cookie. Walk through what happens on the phone's next request, layer by layer.

## Core (after Phase 3)

4. **Distributed rate limiting.** Production adds a second app server. Redesign the rate limiter with Redis. Which Redis operations, which key, what expiry? What happens if Redis is down: fail open or fail closed, and for which endpoints?
5. **Offline flashcards.** Learners on trains lose signal mid-session. Design offline support: where do events queue, how are they sent later, and how do you avoid counting an answer twice? (Hint: a client-generated event id plus a unique constraint.)
6. **Event volume.** At 5 million `StudyEvent` rows a day, what happens to the table in a year? Discuss indexes, partitioning by month, archiving, and which queries really need old events.
7. **Duplicate taps.** A learner double-taps "Know it". Two requests arrive within 50 ms. Show how your design avoids double-counting progress and XP.

## Advanced (Week 9+)

8. **Leaderboards.** Design a weekly XP leaderboard among friends, updated within a minute. Compare computing on read, a materialised summary, and a Redis sorted set.
9. **Notifications at scale.** A lead sends an announcement to 100,000 learners. Design delivery so the request returns quickly and the database is not overwhelmed (fan-out on write vs on read, background jobs).
10. **AI speaking feedback.** A learner records a 2-minute answer. Design upload, transcription, feedback and display. Where are the costs? How do you enforce a daily quota and stay within budget? What does the learner see while waiting?
11. **Adaptive review.** Replace the fixed intervals with an algorithm that adapts per word (SM-2 or FSRS). What new columns do you need? How do you migrate existing learners without resetting their progress?
12. **Mock test integrity.** Design a full listening mock test where the answer key never reaches the browser, the timer cannot be cheated by changing the device clock, and progress survives a refresh.
13. **Multi-exam platform.** Doshomik expands to TOEFL and GRE. What in the data model is IELTS-specific? Sketch the changes so a vocabulary set, a lesson and a mock test can belong to an exam.

## Debugging scenarios

14. Streaks reset for some learners every morning around 6 am. What is the likely cause, and what test would have caught it?
15. The dashboard takes 4 seconds for learners with many sets but 200 ms for new learners. What do you measure first, and what are the likely fixes?
16. After a deploy, sign-in works locally but fails in production with a redirect error. List what you check, in order.
17. A learner reports their mastered words became "weak" after one wrong answer. Is that a bug or a rule? Where is the rule, and how would you change it safely?

## Review checklist for your own designs

- [ ] Every write is authenticated and checks ownership
- [ ] Every rule lives in one place and has tests
- [ ] Retries and double submits cannot double-count
- [ ] Time and randomness are injected
- [ ] Indexes exist for the main queries
- [ ] Nothing secret reaches the browser
- [ ] It works on a low-end phone with a slow connection
- [ ] You know what happens when each dependency is down
